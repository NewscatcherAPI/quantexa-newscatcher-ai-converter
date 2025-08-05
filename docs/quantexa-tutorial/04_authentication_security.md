# Quantexa News API v6.1.0: Authentication & Security

## OAuth 2.0 Bearer Token Authentication

Quantexa News API v6.1.0 uses OAuth 2.0 Bearer token authentication with username/password grant type for all API requests.

### Authentication Method

**Type**: OAuth 2.0 Bearer Token Authentication
**Grant Type**: Password (username/password)
**Required Headers**:
- `Authorization: Bearer {access_token}`: Your OAuth access token
- `AppId: {application_id}`: Your unique application identifier

### Authentication Flow

```
1. Obtain username, password, and Application ID from account
2. Request Bearer token from OAuth endpoint using credentials
3. Include Bearer token and App ID in headers for every API request
4. Refresh token when it expires (every hour)
```

### Basic Authentication Request

**Step 1: Get Bearer Token**
```bash
curl -X POST 'https://api.aylien.com/v1/oauth/token' \
  -u 'your_username:your_password' \
  -d 'grant_type=password'
```

**Step 2: API Request with Bearer Token**
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'published_at=[NOW-1DAY TO NOW]' \
  -d 'per_page=10'
```

## Credential Management

### Obtaining API Credentials

1. **Account Access**: Log into your Quantexa News Intelligence account
2. **Developer Section**: Navigate to API settings or developer area
3. **Credential Collection**: Note your username, password, and Application ID
4. **Secure Storage**: Store credentials securely (see security practices below)

### Token Management

**Access Token**: 
- JWT token valid for 1 hour
- Required in Authorization header for all API requests
- Must be refreshed when expired

**Refresh Token**: 
- Valid for 24 hours
- Used to obtain new access tokens without username/password
- Renewed with each token refresh

**Application ID**:
- Identifies your specific application or integration
- Required in AppId header for all API requests
- Used for rate limiting and usage tracking

## Security Best Practices

### Credential Storage

**Environment Variables:**
```bash
export QUANTEXA_USERNAME="your_username"
export QUANTEXA_PASSWORD="your_password"
export QUANTEXA_APP_ID="your_application_id"
```

**Configuration Files** (with restricted permissions):
```json
{
  "quantexa": {
    "username": "your_username",
    "password": "your_password",
    "app_id": "your_application_id"
  }
}
```

**Never:**
- Hard-code credentials in source code
- Store credentials in version control
- Log credentials or tokens in application logs
- Share credentials between environments
- Expose any credentials in client-side JavaScript

### Production Security Patterns

**Secrets Management Systems:**
- AWS Secrets Manager
- Azure Key Vault
- HashiCorp Vault
- Kubernetes Secrets

**Access Controls:**
- Separate credentials for dev/staging/production
- Role-based access to credential stores
- Regular credential rotation
- Audit logging for credential access

### Network Security

**HTTPS Only**: All API communication must use HTTPS
**Certificate Validation**: Verify SSL certificates in production
**VPN/Private Networks**: Route API traffic through secure networks when possible

## Implementation Examples

### Python Implementation
```python
import os
import requests
import time
from datetime import datetime, timedelta
from typing import Dict, Any

class QuantexaNewsAuth:
    def __init__(self):
        self.username = os.getenv('QUANTEXA_USERNAME')
        self.password = os.getenv('QUANTEXA_PASSWORD')
        self.app_id = os.getenv('QUANTEXA_APP_ID')
        
        if not all([self.username, self.password, self.app_id]):
            raise ValueError("Missing required credentials in environment variables")
        
        self.base_url = 'https://api.aylien.com/v6/news'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.refresh_token = None
        self.token_expires = None
    
    def get_access_token(self) -> str:
        """Get initial access token using username/password"""
        response = requests.post(
            self.auth_url,
            auth=(self.username, self.password),
            data={'grant_type': 'password'}
        )
        
        if response.status_code == 200:
            token_data = response.json()
            self.access_token = token_data['access_token']
            self.refresh_token = token_data['refresh_token']
            self.token_expires = datetime.now() + timedelta(hours=1)
            return self.access_token
        else:
            raise ValueError(f"Authentication failed: {response.status_code} - {response.text}")
    
    def refresh_access_token(self) -> str:
        """Refresh access token using refresh token"""
        if not self.refresh_token:
            return self.get_access_token()
        
        response = requests.post(
            self.auth_url,
            data={
                'grant_type': 'refresh_token',
                'refresh_token': self.refresh_token
            }
        )
        
        if response.status_code == 200:
            token_data = response.json()
            self.access_token = token_data['access_token']
            self.refresh_token = token_data['refresh_token']
            self.token_expires = datetime.now() + timedelta(hours=1)
            return self.access_token
        else:
            # Fallback to username/password if refresh fails
            return self.get_access_token()
    
    def ensure_valid_token(self):
        """Ensure we have a valid access token"""
        if not self.access_token or datetime.now() >= self.token_expires:
            if self.refresh_token:
                self.refresh_access_token()
            else:
                self.get_access_token()
    
    def get_headers(self, method='GET') -> Dict[str, str]:
        """Get authentication headers for API requests"""
        self.ensure_valid_token()
        headers = {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id
        }
        
        # Add Content-Type for POST requests
        if method.upper() == 'POST':
            headers['Content-Type'] = 'application/x-www-form-urlencoded'
            
        return headers
    
    def make_authenticated_request(self, endpoint: str, params: Dict[str, Any] = None, method: str = 'GET') -> Dict:
        """Make authenticated API request with comprehensive error handling"""
        url = f'{self.base_url}/{endpoint}'
        headers = self.get_headers(method)
        
        if method.upper() == 'GET':
            response = requests.get(url, headers=headers, params=params or {})
        else:
            response = requests.post(url, headers=headers, data=params or {})
        
        # Handle authentication and API errors
        if response.status_code == 401:
            # Token expired, refresh and retry
            self.refresh_access_token()
            headers = self.get_headers(method)
            if method.upper() == 'GET':
                response = requests.get(url, headers=headers, params=params or {})
            else:
                response = requests.post(url, headers=headers, data=params or {})
        
        if response.status_code == 400:
            error_data = response.json()
            error_detail = error_data.get('errors', [{}])[0].get('detail', 'Bad request')
            raise ValueError(f"Bad request: {error_detail}")
        elif response.status_code == 401:
            raise ValueError("Authentication failed - check credentials")
        elif response.status_code == 403:
            raise PermissionError("Feature not available on subscription plan")
        elif response.status_code == 404:
            raise ValueError(f"Endpoint not found: {endpoint}")
        elif response.status_code == 405:
            raise ValueError(f"Method {method} not allowed for endpoint {endpoint}")
        elif response.status_code == 414:
            raise ValueError("Request URI too long - use POST method for complex queries")
        elif response.status_code == 422:
            error_data = response.json()
            error_detail = error_data.get('errors', [{}])[0].get('detail', 'Invalid parameters')
            raise ValueError(f"Invalid request parameters: {error_detail}")
        elif response.status_code == 429:
            reset_time = response.headers.get('x-ratelimit-hit-reset', '0')
            raise Exception(f"Rate limit exceeded - retry after {reset_time}")
        elif response.status_code == 500:
            raise Exception("Internal server error - retry request")
        elif response.status_code == 503:
            raise Exception("Service unavailable - temporary interruption")
        elif response.status_code == 504:
            raise Exception("Gateway timeout - retry request")
        elif response.status_code == 200:
            return response.json()
        else:
            raise Exception(f"Unexpected API error: {response.status_code}")

# Usage
auth = QuantexaNewsAuth()
stories = auth.make_authenticated_request('stories', {
    'published_at': '[NOW-1DAY TO NOW]',
    'language': 'en',
    'per_page': 10
})
```

### JavaScript Implementation
```javascript
class QuantexaNewsAuth {
    constructor() {
        this.username = process.env.QUANTEXA_USERNAME;
        this.password = process.env.QUANTEXA_PASSWORD;
        this.appId = process.env.QUANTEXA_APP_ID;
        
        if (!this.username || !this.password || !this.appId) {
            throw new Error('Missing required credentials in environment variables');
        }
        
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.authURL = 'https://api.aylien.com/v1/oauth/token';
        this.accessToken = null;
        this.refreshToken = null;
        this.tokenExpires = null;
    }
    
    async getAccessToken() {
        const credentials = btoa(`${this.username}:${this.password}`);
        
        const response = await fetch(this.authURL, {
            method: 'POST',
            headers: {
                'Authorization': `Basic ${credentials}`,
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            body: 'grant_type=password'
        });
        
        if (response.ok) {
            const tokenData = await response.json();
            this.accessToken = tokenData.access_token;
            this.refreshToken = tokenData.refresh_token;
            this.tokenExpires = Date.now() + (60 * 60 * 1000); // 1 hour
            return this.accessToken;
        } else {
            throw new Error(`Authentication failed: ${response.status}`);
        }
    }
    
    async refreshAccessToken() {
        if (!this.refreshToken) {
            return this.getAccessToken();
        }
        
        const response = await fetch(this.authURL, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            body: `grant_type=refresh_token&refresh_token=${this.refreshToken}`
        });
        
        if (response.ok) {
            const tokenData = await response.json();
            this.accessToken = tokenData.access_token;
            this.refreshToken = tokenData.refresh_token;
            this.tokenExpires = Date.now() + (60 * 60 * 1000);
            return this.accessToken;
        } else {
            return this.getAccessToken();
        }
    }
    
    async ensureValidToken() {
        if (!this.accessToken || Date.now() >= this.tokenExpires) {
            if (this.refreshToken) {
                await this.refreshAccessToken();
            } else {
                await this.getAccessToken();
            }
        }
    }
    
    async getHeaders(method = 'GET') {
        await this.ensureValidToken();
        const headers = {
            'Authorization': `Bearer ${this.accessToken}`,
            'AppId': this.appId
        };
        
        if (method.toUpperCase() === 'POST') {
            headers['Content-Type'] = 'application/x-www-form-urlencoded';
        }
        
        return headers;
    }
    
    async makeAuthenticatedRequest(endpoint, params = {}, method = 'GET') {
        const url = `${this.baseURL}/${endpoint}`;
        const headers = await this.getHeaders(method);
        let response;
        
        if (method.toUpperCase() === 'GET') {
            const queryURL = new URL(url);
            Object.keys(params).forEach(key => 
                queryURL.searchParams.append(key, params[key])
            );
            response = await fetch(queryURL, { headers });
        } else {
            const formData = new URLSearchParams(params);
            response = await fetch(url, {
                method: 'POST',
                headers,
                body: formData
            });
        }
        
        // Handle authentication retry
        if (response.status === 401) {
            await this.refreshAccessToken();
            const newHeaders = await this.getHeaders(method);
            if (method.toUpperCase() === 'GET') {
                const queryURL = new URL(url);
                Object.keys(params).forEach(key => 
                    queryURL.searchParams.append(key, params[key])
                );
                response = await fetch(queryURL, { headers: newHeaders });
            } else {
                const formData = new URLSearchParams(params);
                response = await fetch(url, {
                    method: 'POST',
                    headers: newHeaders,
                    body: formData
                });
            }
        }
        
        // Handle all error responses
        if (response.status === 400) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Bad request';
            throw new Error(`Bad request: ${errorDetail}`);
        } else if (response.status === 401) {
            throw new Error('Authentication failed - check credentials');
        } else if (response.status === 403) {
            throw new Error('Feature not available on subscription plan');
        } else if (response.status === 404) {
            throw new Error(`Endpoint not found: ${endpoint}`);
        } else if (response.status === 405) {
            throw new Error(`Method ${method} not allowed for endpoint ${endpoint}`);
        } else if (response.status === 414) {
            throw new Error('Request URI too long - use POST method');
        } else if (response.status === 422) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Invalid parameters';
            throw new Error(`Invalid request parameters: ${errorDetail}`);
        } else if (response.status === 429) {
            const resetTime = response.headers.get('x-ratelimit-hit-reset');
            throw new Error(`Rate limit exceeded - retry after ${resetTime}`);
        } else if (response.status >= 500) {
            throw new Error(`Server error (${response.status}) - retry request`);
        }
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return response.json();
    }
}

// Usage
const auth = new QuantexaNewsAuth();
const stories = await auth.makeAuthenticatedRequest('stories', {
    'published_at': '[NOW-1DAY TO NOW]',
    'language': 'en',
    'per_page': 10
});
```

## Error Handling

### Common Authentication Errors

| Status Code | Error | Cause | Solution |
|-------------|-------|-------|----------|
| **400** | Bad Request | Malformed request or invalid parameters | Check request syntax and parameter values |
| **401** | Unauthorized | Invalid credentials or expired token | Refresh token or verify credentials |
| **403** | Forbidden | Feature not available on plan | Check subscription or contact support |
| **404** | Not Found | Invalid endpoint | Verify endpoint URL and API version |
| **405** | Method Not Allowed | HTTP method not supported | Use correct method (GET/POST) |
| **414** | Request URI Too Long | URL exceeds 8KB limit | Use POST method for complex queries |
| **422** | Unprocessable Entity | Parameter validation errors | Check parameter syntax and values |
| **429** | Too Many Requests | Rate limit exceeded | Implement exponential backoff |

### Error Response Examples

**Authentication Failure (401):**
```json
{
  "errors": [
    {
      "code": "KB401",
      "detail": "Authentication credentials were missing or the token may have expired",
      "id": "error401_unauthorized",
      "links": {
        "about": "https://docs.aylien.com/newsapi/v6/#authentication",
        "docs": "https://docs.aylien.com/newsapi/v6/"
      },
      "status": 401,
      "title": "Unauthorized"
    }
  ]
}
```

**Parameter Validation Error (422):**
```json
{
  "errors": [
    {
      "code": "KB422",
      "detail": "Invalid date format in published_at parameter",
      "id": "param_invalid_date",
      "links": {
        "about": "https://docs.aylien.com/newsapi/v6/parameters",
        "docs": "https://docs.aylien.com/newsapi/v6/date-math"
      },
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

### Robust Error Handling Implementation

```python
def handle_api_error(response):
    """Handle API errors with appropriate actions"""
    if response.status_code == 400:
        error_data = response.json()
        error_detail = error_data.get('errors', [{}])[0].get('detail', 'Bad request')
        raise ValueError(f"Bad request: {error_detail}")
    elif response.status_code == 401:
        raise ValueError("Authentication failed - refresh token or check credentials")
    elif response.status_code == 403:
        raise PermissionError("Feature not available on subscription plan")
    elif response.status_code == 404:
        raise ValueError("Endpoint not found - verify URL and API version")
    elif response.status_code == 405:
        raise ValueError("HTTP method not allowed - check endpoint documentation")
    elif response.status_code == 414:
        raise ValueError("Request URI too long - use POST method for complex queries")
    elif response.status_code == 422:
        error_data = response.json()
        error_detail = error_data.get('errors', [{}])[0].get('detail', 'Invalid parameters')
        raise ValueError(f"Parameter validation error: {error_detail}")
    elif response.status_code == 429:
        reset_time = response.headers.get('x-ratelimit-hit-reset', '0')
        raise Exception(f"Rate limit exceeded - retry after {reset_time}")
    elif response.status_code >= 500:
        raise Exception(f"Server error ({response.status_code}) - implement exponential backoff retry")
    else:
        raise Exception(f"Unexpected API error: {response.status_code}")
```

## Rate Limiting & Security

### Rate Limit Monitoring

All API responses include comprehensive rate limiting headers:
```python
def check_rate_limits(response_headers):
    """Monitor rate limit usage"""
    hit_remaining = response_headers.get('x-ratelimit-hit-remaining')
    hit_limit = response_headers.get('x-ratelimit-hit-limit')
    hit_reset = response_headers.get('x-ratelimit-hit-reset')
    
    volume_remaining = response_headers.get('x-ratelimit-volume-remaining')
    volume_limit = response_headers.get('x-ratelimit-volume-limit')
    
    if hit_remaining and int(hit_remaining) < 5:
        print(f"Hit rate warning: {hit_remaining}/{hit_limit} requests remaining")
        print(f"Resets at: {hit_reset}")
    
    if volume_remaining and int(volume_remaining) < 1000:
        print(f"Volume warning: {volume_remaining}/{volume_limit} stories remaining")
```

### Security-Focused Rate Limiting

**Application Design**: Build applications within your rate limits (60/minute, 3/second)
**Graceful Degradation**: Handle rate limits without service interruption
**Monitoring & Alerting**: Track rate limit utilization patterns
**Exponential Backoff**: Implement intelligent retry strategies

```python
import time
import random

def exponential_backoff_retry(func, max_retries=3):
    """Implement exponential backoff for rate-limited requests"""
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if "rate limit" in str(e).lower() and attempt < max_retries - 1:
                wait_time = (2 ** attempt) + random.uniform(0, 1)
                print(f"Rate limited, waiting {wait_time:.2f} seconds...")
                time.sleep(wait_time)
            else:
                raise e
    
    raise Exception("Max retries exceeded")
```

## Response Format Support

### JSON Responses (Default)
```python
# Default JSON response
response = auth.make_authenticated_request('stories', params)
stories_data = response['stories']
```

### XML Responses
```python
def make_xml_request(endpoint, params=None):
    """Request XML format response"""
    headers = auth.get_headers()
    headers['Accept'] = 'text/xml'
    
    response = requests.get(
        f'https://api.aylien.com/v6/news/{endpoint}',
        headers=headers,
        params=params or {}
    )
    
    return response.text  # XML string
```

## Credential Security Checklist

### Development Environment
- [ ] Credentials stored in environment variables or secure config
- [ ] No credentials in source code or version control
- [ ] Separate credentials for development and testing
- [ ] Token refresh mechanism implemented and tested
- [ ] Local credential rotation procedures established

### Production Environment
- [ ] Credentials stored in enterprise secrets management system
- [ ] Role-based access controls implemented
- [ ] Automated token refresh with error handling
- [ ] Regular credential rotation scheduled
- [ ] Audit logging enabled for credential access
- [ ] Monitoring for unusual API usage patterns
- [ ] Incident response plan for credential compromise

### Application Security
- [ ] HTTPS enforced for all API communication
- [ ] SSL certificate validation enabled
- [ ] Network-level security controls implemented
- [ ] Application logging configured (without exposing credentials or tokens)
- [ ] Error handling that doesn't leak sensitive information
- [ ] Rate limiting properly implemented with exponential backoff
- [ ] Token storage secured and encrypted

## Troubleshooting Authentication Issues

### Common Scenarios

**Scenario 1: 401 Unauthorized**
- Check if access token has expired (valid for 1 hour)
- Verify username, password, and Application ID are correct
- Ensure Bearer token is properly formatted in Authorization header
- Verify AppId header is included with correct value

**Scenario 2: 403 Forbidden**
- Check account subscription status and feature availability
- Verify API access is enabled for your plan
- Contact support if permissions seem incorrect

**Scenario 3: Token Refresh Issues**
- Verify refresh token hasn't expired (valid for 24 hours)
- Implement fallback to username/password authentication
- Check network connectivity for OAuth endpoint

**Scenario 4: 429 Rate Limit Exceeded**
- Check rate limit headers for reset time
- Implement exponential backoff retry strategy
- Review application request patterns and optimize
- Consider request batching or caching strategies

**Scenario 5: Intermittent Authentication Failures**
- Monitor token expiration times and refresh proactively
- Verify network connectivity and SSL certificate handling
- Check for concurrent request limits
- Review load balancing and connection pooling configuration

## Next Steps

- **Stories Endpoint**: Master primary search functionality → [Document 5](05-stories-endpoint-guide.md)
- **Advanced Queries**: Learn AQL syntax for complex searches → [Document 6](06-advanced-query-language.md)
- **Production Integration**: Enterprise patterns and best practices → [Document 14](14-integration-patterns-best-practices.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*