# Quantexa News API v6.1.0: Getting Started Guide

## Prerequisites

Before starting, ensure you have:
- Quantexa News Intelligence account credentials (username, password, Application ID)
- HTTP client (browser, Postman, or programming environment)
- Basic understanding of JSON, REST APIs, and OAuth authentication

## Authentication Setup

### Bearer Token Authentication

Quantexa News API v6.1.0 uses OAuth 2.0 Bearer token authentication with username/password grant type.

**Required Headers for API Requests:**
```http
Authorization: Bearer {access_token}
AppId: {your_application_id}
```

### Obtaining Your API Credentials

1. **Account Access**: Log into your Quantexa News Intelligence account
2. **Developer Section**: Navigate to API settings or developer area
3. **Credential Collection**: Note your username, password, and Application ID
4. **Secure Storage**: Store credentials securely (see security practices below)

### Token Management

**Access Token**: Valid for 1 hour, must be refreshed
**Refresh Token**: Valid for 24 hours, used to obtain new access tokens

## Method 1: Search UI

1. Go to [app.aylien.com](https://app.aylien.com)
2. Login with your username and password
3. Build queries using the interface
4. Use "Developer" tab to generate code
5. Export results as JSON/CSV

**Best for**: Non-technical users, query testing, code generation

## Method 2: Postman

1. Import the OpenAPI specification: `https://raw.githubusercontent.com/AYLIEN/apis/master/aylien/v6/news/api.yaml`
2. Set up Bearer token authentication (see authentication flow below)
3. Configure request headers with Bearer token and AppId
4. Test queries and examine responses

**Best for**: API exploration, testing, prototyping

## Method 3: Direct Code Integration

### Python Implementation
```python
import requests
import time
from datetime import datetime, timedelta

class QuantexaNewsAPI:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.refresh_token = None
        self.token_expires = None
    
    def get_access_token(self):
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
            raise Exception(f"Authentication failed: {response.status_code} - {response.text}")
    
    def refresh_access_token(self):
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
    
    def get_headers(self, method='GET'):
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
    
    def search_stories(self, params, method='GET'):
        """Search for stories with rate limiting and error handling"""
        headers = self.get_headers(method)
        
        if method.upper() == 'GET':
            response = requests.get(
                f'{self.base_url}/stories',
                params=params,
                headers=headers
            )
        else:  # POST method for complex queries
            response = requests.post(
                f'{self.base_url}/stories',
                data=params,
                headers=headers
            )
        
        # Handle rate limiting
        if response.status_code == 429:
            # Check rate limit headers
            reset_time = response.headers.get('x-ratelimit-hit-reset')
            if reset_time:
                wait_time = 60  # Default to 1 minute if parsing fails
            else:
                wait_time = 60
            
            print(f"Rate limited. Waiting {wait_time} seconds...")
            time.sleep(wait_time)
            return self.search_stories(params, method)
        elif response.status_code == 401:
            # Token might be expired, refresh and retry
            self.refresh_access_token()
            return self.search_stories(params, method)
        elif response.status_code == 200:
            return response.json()
        else:
            raise Exception(f"API error: {response.status_code} - {response.text}")

# Usage
api = QuantexaNewsAPI('your_username', 'your_password', 'your_app_id')
results = api.search_stories({
    'published_at': '[NOW-7DAYS TO NOW]',
    'language': 'en',
    'text': 'artificial intelligence',
    'per_page': 10
})
```

### JavaScript Implementation
```javascript
class QuantexaNewsAPI {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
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
    
    async searchStories(params, method = 'GET') {
        const headers = await this.getHeaders(method);
        let response;
        
        if (method.toUpperCase() === 'GET') {
            const url = new URL(`${this.baseURL}/stories`);
            Object.keys(params).forEach(key => 
                url.searchParams.append(key, params[key])
            );
            
            response = await fetch(url, { headers });
        } else {
            const formData = new URLSearchParams(params);
            response = await fetch(`${this.baseURL}/stories`, {
                method: 'POST',
                headers,
                body: formData
            });
        }
        
        if (response.status === 429) {
            const resetTime = response.headers.get('x-ratelimit-hit-reset');
            const waitTime = resetTime ? 60000 : 60000; // Default 1 minute
            console.log(`Rate limited. Waiting ${waitTime/1000} seconds...`);
            await new Promise(resolve => setTimeout(resolve, waitTime));
            return this.searchStories(params, method);
        } else if (response.status === 401) {
            await this.refreshAccessToken();
            return this.searchStories(params, method);
        } else if (response.ok) {
            return response.json();
        } else {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
    }
}

// Usage
const api = new QuantexaNewsAPI('your_username', 'your_password', 'your_app_id');
const results = await api.searchStories({
    'published_at': '[NOW-1DAY TO NOW]',
    'language': 'en',
    'text': 'technology'
});
```

## Making Your First API Call

### Step 1: Get Bearer Token
```bash
curl -X POST 'https://api.aylien.com/v1/oauth/token' \
  -u 'your_username:your_password' \
  -d 'grant_type=password'
```

Response:
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh_token": "def502004e7d1f...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### Step 2: Basic Stories Search (GET)
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'published_at=[NOW-1DAY TO NOW]' \
  -d 'language=en' \
  -d 'text=technology' \
  -d 'per_page=5'
```

### Step 3: Complex Query (POST with AQL)
```bash
curl -X POST 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'aql=title:(artificial AND intelligence) AND sentiment.body.polarity:positive' \
  -d 'published_at=[NOW-7DAYS TO NOW]' \
  -d 'per_page=10'
```

### Key Parameters
- `published_at`: Time range using date math syntax
- `language`: Language codes - e.g., `en`, `de`, or multiple values
- `text`: Full-text search across title and body
- `title` / `body`: Search specific content areas
- `per_page`: Results per page (1-100, default: 10)
- `cursor`: For pagination beyond first page
- `sort_by` / `sort_direction`: Result ordering
- `aql`: AYLIEN Query Language for complex searches

**HTTP Methods**: Both GET and POST are supported. Use POST for complex queries with AQL or many parameters.

## Understanding Responses

### Response Structure
```json
{
  "stories": [
    {
      "id": 12345,
      "title": "Article Title",
      "body": "Article content...",
      "published_at": "2024-01-15T10:30:00Z",
      "source": {
        "name": "Publisher Name",
        "domain": "example.com"
      },
      "entities": [
        {
          "overall_prominence": 0.85,
          "body": {
            "surface_forms": [
              {
                "text": "Apple Inc."
              }
            ]
          },
          "types": ["Organization"]
        }
      ],
      "sentiment": {
        "body": {
          "polarity": "positive",
          "score": 0.72
        }
      },
      "categories": [
        {
          "taxonomy": "aylien",
          "id": "ay.tech",
          "label": "Technology",
          "score": 0.89
        }
      ],
      "license_type": 0
    }
  ],
  "next_page_cursor": "eyJ0aW1lc3RhbXAi..."
}
```

### Key Fields
- **entities**: AI-identified people, organizations, locations with prominence scores
- **sentiment**: Positive/negative/neutral with confidence scores
- **categories**: Topic classifications with taxonomy and confidence scores
- **license_type**: 0 = web content, 1 = licensed content
- **next_page_cursor**: Token for retrieving more results

### Response Formats
The API supports both JSON (default) and XML responses. Add `Accept: text/xml` header for XML format.

## Rate Limiting

The API implements comprehensive rate limiting:

- **60 hits per minute** per Application ID
- **3 hits per second** per Application ID
- **Volume limits** for stories (plan-dependent)

### Rate Limit Headers
```python
def handle_rate_limits(response_headers):
    """Monitor and handle rate limits"""
    hit_remaining = response_headers.get('x-ratelimit-hit-remaining')
    hit_reset = response_headers.get('x-ratelimit-hit-reset')
    volume_remaining = response_headers.get('x-ratelimit-volume-remaining')
    
    if hit_remaining and int(hit_remaining) < 5:
        print(f"Hit limit warning: {hit_remaining} requests remaining")
    
    if volume_remaining and int(volume_remaining) < 1000:
        print(f"Volume warning: {volume_remaining} stories remaining")
```

## Common Issues & Solutions

### Authentication Errors
- **401 Unauthorized**: Token expired - refresh using refresh token
- **403 Forbidden**: Feature not available on plan - check subscription
- **400 Bad Request**: Invalid credentials or malformed request

### Rate Limiting  
- **429 Too Many Requests**: Implement exponential backoff using rate limit headers
- Monitor `x-ratelimit-hit-remaining` to prevent hitting limits
- Use POST method to send complex queries efficiently

### Query Issues
- **Empty results**: Broaden search criteria, check date ranges and language filters
- **Unexpected results**: Verify parameter spelling and values
- **Slow responses**: Reduce `per_page`, optimize query specificity

### Parameter Syntax
- **Language**: Use single values like `en` or arrays
- **Date ranges**: Use date math syntax like `[NOW-7DAYS TO NOW]`
- **Complex queries**: Use AQL parameter for Boolean logic
- **Entities**: Use syntax like `{{surface_forms:("Apple" OR "Tesla") AND overall_prominence:>=0.65}}`

### Credential Security
- **Never expose credentials in client-side code**
- Use environment variables or secure configuration
- Implement proper token refresh cycles
- Monitor API usage for anomalies

## Quick Start Checklist

1. [ ] Obtain username, password, and Application ID from Quantexa account
2. [ ] Implement OAuth token flow for authentication
3. [ ] Make test API call with basic parameters using GET method
4. [ ] Examine response structure and key fields
5. [ ] Implement error handling for 401, 404, 422, 429, 500 responses
6. [ ] Set up secure credential storage and token refresh
7. [ ] Test pagination using cursor parameter
8. [ ] Implement comprehensive rate limiting with header monitoring
9. [ ] Try POST method for complex queries with AQL

## Next Steps

- **Architecture**: Understand API design principles → [Document 3](03-core-concepts-architecture.md)
- **Authentication**: Implement production security → [Document 4](04-authentication-security.md)
- **Stories Endpoint**: Master search capabilities → [Document 5](05-stories-endpoint-guide.md)
- **Advanced Queries**: Learn AQL syntax → [Document 6](06-advanced-query-language.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*