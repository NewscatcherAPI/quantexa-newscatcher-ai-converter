# Quantexa News API v6.1.0: Stories Endpoint - Complete Guide

## Overview

The Stories endpoint (`/stories`) is the primary interface for searching and retrieving news articles. It supports full-text search, entity filtering, sentiment analysis, and categorical classification.

**Base URL:** `https://api.aylien.com/v6/news/stories`
**Methods:** GET, POST
**Authentication:** Bearer Token + App ID headers required

## Core Parameters

### Time Filtering

**`published_at.start` / `published_at.end`** - Article publication time range
```bash
# Last 24 hours
published_at.start=NOW-1DAY&published_at.end=NOW

# Specific date range
published_at.start=2024-01-01T00:00:00Z&published_at.end=2024-01-31T23:59:59Z

# Last week, excluding today
published_at.start=NOW-7DAYS&published_at.end=NOW-1DAY
```

**`published_at`** - Alternative time range syntax
```bash
# Using AQL parameter for complex date logic
aql=published_at:[NOW-1DAY TO NOW]
```

### Content Filtering

**`text`** - Full-text search across title and body
```bash
# Single term
text=artificial intelligence

# Multiple terms using AQL
aql=text:(artificial AND intelligence)

# Phrase search
text="climate change"
```

**`title`** / **`body`** - Search specific content areas
```bash
# Search only titles
title=breakthrough

# Search only article body
body=innovation
```

**`language`** - Language filtering
```bash
# English only
language=en

# Multiple languages
language=en&language=es&language=fr
```

### Entity Filtering

**`entities`** - Filter by mentioned entities using complex syntax
```bash
# Basic entity search with prominence threshold
entities={{surface_forms:("Apple" OR "Tesla") AND overall_prominence:>=0.65}}

# Entity search with specific types
entities={{surface_forms:("Apple Inc.") AND types:("Organization")}}

# Search for entities in specific content areas
entities={{body.surface_forms:("Microsoft") AND overall_prominence:>=0.5}}
```entities`** - Filter by mentioned entities
```bash
# Basic entity search
entities=Apple Inc.

# Using AQL for complex entity queries
aql=entities.surface_forms.text:"Apple Inc."
```

### Sentiment Filtering

**`sentiment.body.polarity`** - Article sentiment
```bash
# Positive articles only
sentiment.body.polarity=positive

# Multiple sentiment values
sentiment.body.polarity=negative&sentiment.body.polarity=neutral
```

**`sentiment.title.polarity`** - Title sentiment
```bash
# Positive title sentiment
sentiment.title.polarity=positive
```

### Source Filtering

**`source.name`** - Filter by publisher
```bash
# Specific publisher
source.name=Reuters

# Multiple publishers using AQL
aql=source.name:(Reuters OR BBC OR CNN)
```

**`source.domain`** - Filter by domain
```bash
source.domain=bbc.com

# Multiple domains
source.domain=bbc.com&source.domain=cnn.com
```

### Geographic Filtering

**`source.locations.country`** - Publisher country
```bash
# US sources only
source.locations.country=US

# Multiple countries
source.locations.country=US&source.locations.country=GB
```

### Advanced Query Language (AQL)

**`aql`** - Complex queries using AQL syntax
```bash
# Complex Boolean logic
aql=title:(AI OR "artificial intelligence") AND sentiment.body.polarity:positive

# Entity prominence filtering
aql=entities.surface_forms.text:"Tesla" AND published_at:[NOW-7DAYS TO NOW]

# Combine multiple conditions
aql=text:innovation AND source.locations.country:US AND language:en
```

## HTTP Methods

### GET Request
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'published_at=[NOW-1DAY TO NOW]' \
  -d 'language=en' \
  -d 'per_page=10'
```

### POST Request (for complex queries)
```bash
curl -X POST 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'aql=title:(AI OR "artificial intelligence") AND sentiment.body.polarity:positive' \
  -d 'published_at=[NOW-7DAYS TO NOW]' \
  -d 'per_page=50'
```

## Response Structure

### JSON Response (Default)
```json
{
  "stories": [
    {
      "id": 12345678,
      "title": "Article Title Here",
      "body": "Full article text...",
      "published_at": "2024-01-15T10:30:00Z",
      "links": {
        "permalink": "https://example.com/article"
      },
      "source": {
        "name": "Publisher Name",
        "domain": "example.com",
        "locations": [
          {
            "country": "US"
          }
        ],
        "rankings": {
          "alexa": [
            {
              "rank": 1250
            }
          ]
        }
      },
      "entities": [
        {
          "body": {
            "surface_forms": [
              {
                "text": "Apple Inc."
              }
            ]
          },
          "types": ["Organization"],
          "overall_prominence": 0.85,
          "overall_frequency": 3,
          "overall_sentiment": {
            "polarity": "positive"
          }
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
      "keywords": ["technology", "innovation", "artificial intelligence"]
    }
  ],
  "next_page_cursor": "eyJ0aW1lc3RhbXAiOjE2NDI...",
  "published_at.start": "2024-01-14T00:00:00Z",
  "published_at.end": "2024-01-15T23:59:59Z",
  "warnings": []
}
```

### XML Response
Add `Accept: text/xml` header to receive XML format:
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'X-AYLIEN-NewsAPI-Application-ID: your_application_id' \
  -H 'X-AYLIEN-NewsAPI-Application-Key: your_application_key' \
  -H 'Accept: text/xml' \
  -G \
  -d 'published_at.start=NOW-1DAY' \
  -d 'per_page=10'
```

## Pagination

### Cursor-Based Pagination

Stories endpoint uses cursor-based pagination for efficient large dataset traversal.

**Initial Request:**
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'cursor=*' \
  -d 'per_page=100' \
  -d 'published_at=[NOW-7DAYS TO NOW]'
```

**Subsequent Requests:**
```bash
# Use next_page_cursor from previous response
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'cursor=eyJ0aW1lc3RhbXAiOjE2NDI...' \
  -d 'per_page=100' \
  -d 'published_at=[NOW-7DAYS TO NOW]'
```

### Pagination Implementation

```python
def fetch_all_stories(api, params):
    all_stories = []
    params['cursor'] = '*'
    params['per_page'] = 100
    
    while True:
        response = api.get('/v6/news/stories', params=params)
        stories = response['stories']
        
        if not stories:
            break
            
        all_stories.extend(stories)
        
        if 'next_page_cursor' not in response:
            break
            
        params['cursor'] = response['next_page_cursor']
    
    return all_stories
```

## Sorting and Field Selection

### Sorting Options

**`sort_by`** - Result ordering
```bash
# Most recent first (default)
sort_by=published_at

# Custom sort direction
sort_by=published_at&sort_direction=asc
```

### Field Selection

**`return`** - Specify returned fields
```bash
# Request only specific fields
return=id,title,published_at,sentiment

# Available fields
return=id,title,body,summary,source,author,entities,keywords,hashtags,characters_count,words_count,sentences_count,paragraphs_count,categories,industries,media,sentiment,language,published_at,links
```

## Common Query Patterns

### Brand Monitoring
```bash
# Monitor brand mentions with sentiment
text="YourBrand"&sentiment.body.polarity=negative&published_at.start=NOW-1DAY&published_at.end=NOW
```

### Competitor Analysis
```bash
# Track competitor coverage using AQL
aql=entities.surface_forms.text:"Competitor Inc." AND published_at:[NOW-7DAYS TO NOW]
```

### Topic Research
```bash
# Find articles on AI from authoritative sources
text="artificial intelligence"&language=en&published_at.start=NOW-30DAYS
```

### Crisis Detection
```bash
# High-confidence negative coverage
aql=text:"YourCompany" AND sentiment.body.polarity:negative
```

### Geographic Analysis
```bash
# Regional coverage comparison
text="climate change"&source.locations.country=US&published_at.start=NOW-30DAYS&published_at.end=NOW
```

## Performance Optimization

### Query Efficiency

**Specific Time Ranges**: Narrow time windows improve performance
```bash
# Good: Last 24 hours
published_at=[NOW-1DAY TO NOW]

# Avoid: Very broad ranges
published_at=[NOW-365DAYS TO NOW]  # Slow
```

**Use POST for Complex Queries**: Large AQL queries work better with POST
```bash
# POST method for complex AQL
curl -X POST 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'aql=title:(AI OR "machine learning" OR "deep learning") AND sentiment.body.polarity:positive AND source.locations.country:(US OR GB)'
```

**Appropriate Page Sizes**: Balance response time and data transfer
- Small queries: `per_page=10-25`
- Bulk processing: `per_page=100` (maximum)
- Real-time monitoring: `per_page=10`

### Response Optimization

**Field Selection**: Use return parameter to specify needed fields
```bash
# Request only essential fields for performance
return=id,title,published_at,sentiment,source
```

**Caching Strategy**: Cache frequent queries at application level

## Error Handling

### Common Response Codes

| Code | Meaning | Action |
|------|---------|--------|
| **200** | Success | Process results |
| **400** | Bad Request | Check parameter syntax and values |
| **401** | Unauthorized | Refresh Bearer token |
| **403** | Forbidden | Check subscription plan features |
| **404** | Not Found | Verify endpoint URL |
| **405** | Method Not Allowed | Use correct HTTP method |
| **414** | Request URI Too Long | Use POST for complex queries |
| **422** | Unprocessable Entity | Check parameter syntax |
| **429** | Rate Limited | Wait and retry with backoff |
| **500** | Server Error | Retry with exponential backoff |
| **503** | Service Unavailable | Temporary interruption |
| **504** | Gateway Timeout | Request timeout |

### Parameter Validation Errors

```json
{
  "errors": [
    {
      "code": "INVALID_PARAMETER",
      "detail": "Invalid date format in published_at.start parameter",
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

## Integration Examples

### Python Implementation
```python
import requests
import time
from datetime import datetime, timedelta

class QuantexaStoriesAPI:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news/stories'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.refresh_token = None
        self.token_expires = None
    
    def ensure_valid_token(self):
        """Ensure we have a valid access token"""
        if not self.access_token or datetime.now() >= self.token_expires:
            self.get_access_token()
    
    def get_access_token(self):
        """Get access token using OAuth"""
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
        else:
            raise Exception(f"Authentication failed: {response.status_code}")
    
    def get_headers(self, method='GET'):
        self.ensure_valid_token()
        headers = {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id
        }
        if method.upper() == 'POST':
            headers['Content-Type'] = 'application/x-www-form-urlencoded'
        return headers
    
    def search(self, method='GET', **params):
        headers = self.get_headers(method)
        
        if method.upper() == 'GET':
            response = requests.get(self.base_url, params=params, headers=headers)
        else:
            response = requests.post(self.base_url, data=params, headers=headers)
        
        if response.status_code == 429:
            # Handle rate limiting using headers
            reset_time = response.headers.get('x-ratelimit-hit-reset', 0)
            wait_time = 60  # Default wait time
            time.sleep(wait_time)
            return self.search(method, **params)
        elif response.status_code == 401:
            # Token expired, refresh and retry
            self.get_access_token()
            return self.search(method, **params)
        elif response.status_code == 200:
            return response.json()
        else:
            response.raise_for_status()
    
    def monitor_brand(self, brand_name, hours=24):
        return self.search(
            text=brand_name,
            published_at=f'[NOW-{hours}HOURS TO NOW]',
            **{'sentiment.body.polarity': 'negative',
               'per_page': 50}
        )
    
    def complex_search(self, aql_query):
        """Use POST method for complex AQL queries"""
        return self.search(
            method='POST',
            aql=aql_query,
            per_page=100
        )
```

### JavaScript Implementation
```javascript
class AylienStoriesAPI {
    constructor(applicationId, applicationKey) {
        this.applicationId = applicationId;
        this.applicationKey = applicationKey;
        this.baseURL = 'https://api.aylien.com/v6/news/stories';
    }
    
    getHeaders(method = 'GET') {
        const headers = {
            'X-AYLIEN-NewsAPI-Application-ID': this.applicationId,
            'X-AYLIEN-NewsAPI-Application-Key': this.applicationKey
        };
        if (method.toUpperCase() === 'POST') {
            headers['Content-Type'] = 'application/x-www-form-urlencoded';
        }
        return headers;
    }
    
    async search(params, method = 'GET') {
        const headers = this.getHeaders(method);
        let response;
        
        if (method.toUpperCase() === 'GET') {
            const url = new URL(this.baseURL);
            Object.keys(params).forEach(key => 
                url.searchParams.append(key, params[key])
            );
            response = await fetch(url, { headers });
        } else {
            const formData = new URLSearchParams(params);
            response = await fetch(this.baseURL, {
                method: 'POST',
                headers,
                body: formData
            });
        }
        
        if (response.status === 429) {
            const resetTime = response.headers.get('X-RateLimit-Reset');
            const waitTime = Math.max((parseInt(resetTime) - Math.floor(Date.now() / 1000)) * 1000, 60000);
            await new Promise(resolve => setTimeout(resolve, waitTime));
            return this.search(params, method);
        }
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return response.json();
    }
    
    async getAllStories(params) {
        const allStories = [];
        params.cursor = '*';
        params.per_page = 100;
        
        while (true) {
            const response = await this.search(params);
            if (!response.stories.length) break;
            
            allStories.push(...response.stories);
            
            if (!response.next_page_cursor) break;
            params.cursor = response.next_page_cursor;
        }
        
        return allStories;
    }
    
    async complexSearch(aqlQuery) {
        return this.search({
            aql: aqlQuery,
            per_page: 100
        }, 'POST');
    }
}
```

## Rate Limiting Best Practices

### Monitor Rate Limits
```python
def check_rate_limits(response_headers):
    remaining = response_headers.get('X-RateLimit-Remaining')
    limit = response_headers.get('X-RateLimit-Limit')
    reset_time = response_headers.get('X-RateLimit-Reset')
    
    if remaining and int(remaining) < 10:
        print(f"Rate limit warning: {remaining} requests remaining")
        print(f"Resets at: {reset_time}")
```

### Implement Exponential Backoff
```python
import random

def exponential_backoff_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except requests.exceptions.HTTPError as e:
            if e.response.status_code == 429 and attempt < max_retries - 1:
                wait_time = (2 ** attempt) + random.uniform(0, 1)
                time.sleep(wait_time)
            else:
                raise
```

## Next Steps

- **Advanced Queries**: Master AQL syntax for complex searches → [Document 6](06-advanced-query-language.md)
- **Entity Intelligence**: Leverage AI-powered entity capabilities → [Document 7](07-entity-recognition-intelligence.md)
- **Time Analysis**: Implement temporal analysis workflows → [Document 9](09-time-based-analysis.md)

---

*Part of the AYLIEN News API v6.1.0 Tutorial Guide Series*