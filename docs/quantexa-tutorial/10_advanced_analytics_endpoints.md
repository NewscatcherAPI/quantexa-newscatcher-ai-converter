# Quantexa News API v6.1.0: Advanced Analytics Endpoints

## Overview

Beyond the core Stories and Time Series endpoints, Quantexa provides specialized analytics endpoints for advanced data analysis: Clusters (story grouping), Trends (frequency analysis), and Histograms (distribution analysis).

**Analytics Endpoints:**
- **Clusters**: Group related stories and identify major themes
- **Trends**: Analyze frequency of entities, keywords, and concepts  
- **Histograms**: Examine distribution of quantitative attributes

## Clusters Endpoint (Verified)

### Purpose
The Clusters endpoint (`/v6/news/clusters`) groups related articles using NLP algorithms to identify story themes and eliminate duplicates.

**Base URL:** `https://api.aylien.com/v6/news/clusters`
**Methods:** GET, POST

### Response Structure (Verified from Official Docs)
```json
{
  "clusters": [
    {
      "id": 4992716,
      "time": "2019-07-20T07:16:03Z",
      "story_count": 26488,
      "earliest_story": "2019-07-20T07:16:03Z",
      "latest_story": "2019-08-03T07:41:09Z",
      "representative_story": {
        "id": 21466483,
        "title": "Analysts Offer Predictions for A. O. Smith Corp's Q3 2019 Earnings (NYSE:AOS)",
        "permalink": "https://www.tickerreport.com/banking-finance/4497288/analysts-offer-predictions-for-a-o-smith-corps-q3-2019-earnings-nyseaos.html",
        "published_at": "2019-08-03T07:15:26Z"
      },
      "location": {
        "country": "US"
      }
    }
  ],
  "cluster_count": 2042945,
  "next_page_cursor": "eyJ0aW1lc3RhbXA..."
}
```

### Key Parameters (Verified from OpenAPI Spec)
```bash
# Cluster ID filter
id=4992716

# Story count filter (verified syntax)
story_count.min=20
story_count.max=100

# Time range for cluster formation
time.start=2024-01-01T00:00:00Z
time.end=2024-01-31T23:59:59Z

# Story time range within clusters
earliest_story.start=2024-01-01T00:00:00Z
earliest_story.end=2024-01-31T23:59:59Z

# Geographic filtering
location.country=US

# Return field selection
return=id,time,story_count,representative_story

# Sorting
sort_by=story_count
sort_direction=desc
```

### Implementation Example
```python
import requests
from datetime import datetime, timedelta

class QuantexaClusterAnalyzer:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.token_expires = None
    
    def ensure_auth(self):
        """Ensure valid OAuth token"""
        if not self.access_token or datetime.now() >= self.token_expires:
            response = requests.post(
                self.auth_url,
                auth=(self.username, self.password),
                data={'grant_type': 'password'}
            )
            if response.status_code == 200:
                token_data = response.json()
                self.access_token = token_data['access_token']
                self.token_expires = datetime.now() + timedelta(hours=1)
    
    def get_headers(self):
        """Get authentication headers"""
        self.ensure_auth()
        return {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id,
            'Content-Type': 'application/x-www-form-urlencoded'
        }
    
    def get_major_themes(self, query_params=None, min_stories=20, days=7):
        """Identify major story themes"""
        headers = self.get_headers()
        
        params = query_params.copy() if query_params else {}
        params.update({
            'story_count.min': min_stories,
            'earliest_story.start': f'NOW-{days}DAYS',
            'latest_story.end': 'NOW',
            'sort_by': 'story_count',
            'sort_direction': 'desc',
            'per_page': 50
        })
        
        response = requests.post(
            f'{self.base_url}/clusters',
            headers=headers,
            data=params
        )
        
        if response.status_code != 200:
            return []
            
        clusters_data = response.json()
        themes = []
        
        for cluster in clusters_data.get('clusters', []):
            themes.append({
                'theme_id': cluster['id'],
                'story_count': cluster['story_count'],
                'headline': cluster['representative_story']['title'],
                'time_span': {
                    'start': cluster['earliest_story'],
                    'end': cluster['latest_story']
                }
            })
        
        return themes
    
    def get_cluster_stories(self, cluster_id):
        """Get all stories in a specific cluster"""
        headers = self.get_headers()
        
        params = {
            'clusters': cluster_id,
            'per_page': 100
        }
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=headers,
            data=params
        )
        
        if response.status_code == 200:
            return response.json()['stories']
        return []

# Usage
analyzer = QuantexaClusterAnalyzer('username', 'password', 'app_id')
themes = analyzer.get_major_themes({'language': 'en'}, min_stories=30)
```

## Trends Endpoint (Verified)

### Purpose
The Trends endpoint (`/v6/news/trends`) identifies the most frequently mentioned entities, keywords, or concepts within specified criteria.

**Base URL:** `https://api.aylien.com/v6/news/trends`
**Methods:** GET, POST

### Field Options (Verified from OpenAPI Spec)
```bash
# Entity analysis (verified field names)
field=entities.surface_forms.text
field=entities.id

# Keyword analysis
field=keywords

# Source analysis
field=source.name
field=source.domain

# Category analysis
field=categories.id
field=categories.label
```

### Response Structure (Verified)
```json
{
  "trends": [
    {
      "value": "Apple Inc.",
      "count": 342,
      "sentiment": {
        "positive": 180,
        "neutral": 120,
        "negative": 42
      }
    },
    {
      "value": "artificial intelligence",
      "count": 187,
      "sentiment": {
        "positive": 95,
        "neutral": 70,
        "negative": 22
      }
    }
  ],
  "field": "entities.surface_forms.text",
  "published_at.start": "2024-01-01T00:00:00Z",
  "published_at.end": "2024-01-31T23:59:59Z"
}
```

### Implementation Example
```python
class QuantexaTrendsAnalyzer:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.token_expires = None
    
    def ensure_auth(self):
        """Ensure valid OAuth token"""
        if not self.access_token or datetime.now() >= self.token_expires:
            response = requests.post(
                self.auth_url,
                auth=(self.username, self.password),
                data={'grant_type': 'password'}
            )
            if response.status_code == 200:
                token_data = response.json()
                self.access_token = token_data['access_token']
                self.token_expires = datetime.now() + timedelta(hours=1)
    
    def get_headers(self):
        """Get authentication headers"""
        self.ensure_auth()
        return {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id,
            'Content-Type': 'application/x-www-form-urlencoded'
        }
    
    def get_trending_entities(self, query_params=None, days=7):
        """Find most mentioned entities"""
        headers = self.get_headers()
        
        params = query_params.copy() if query_params else {}
        params.update({
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'field': 'entities.surface_forms.text',
            'per_page': 20
        })
        
        response = requests.post(
            f'{self.base_url}/trends',
            headers=headers,
            data=params
        )
        
        if response.status_code == 200:
            return response.json()['trends']
        return []
    
    def get_source_distribution(self, query_params=None, limit=50):
        """Analyze source diversity for a topic"""
        headers = self.get_headers()
        
        params = query_params.copy() if query_params else {}
        params.update({
            'field': 'source.name',
            'per_page': limit
        })
        
        response = requests.post(
            f'{self.base_url}/trends',
            headers=headers,
            data=params
        )
        
        if response.status_code != 200:
            return []
        
        trends_data = response.json()['trends']
        total_mentions = sum(trend['count'] for trend in trends_data)
        
        return [{
            'source': trend['value'],
            'count': trend['count'],
            'percentage': (trend['count'] / total_mentions) * 100 if total_mentions > 0 else 0
        } for trend in trends_data]

# Usage
trends_analyzer = QuantexaTrendsAnalyzer('username', 'password', 'app_id')
trending = trends_analyzer.get_trending_entities({'text': 'artificial intelligence'})
```

## Histograms Endpoint (Verified)

### Purpose
The Histograms endpoint (`/v6/news/histograms`) analyzes the distribution of quantitative attributes across article sets.

**Base URL:** `https://api.aylien.com/v6/news/histograms`
**Methods:** GET, POST

### Field Options (Verified from Examples)
```bash
# Article metrics
field=words_count
field=characters_count
field=sentences_count
field=paragraphs_count

# Media metrics
field=media.images.count
field=media.videos.count

# Source authority
field=source.rankings.alexa.rank
field=source.links_in_count

# Social metrics (if available)
field=social_shares_count.facebook
field=social_shares_count.linkedin
```

### Parameters (Verified)
```bash
# Define histogram buckets
interval.start=0
interval.end=5000
interval.width=100

# Field to analyze (required)
field=words_count

# Standard filters apply
published_at=[NOW-30DAYS TO NOW]
language=en
```

### Response Structure (Verified from SDK Docs)
```json
{
  "intervals": [
    {
      "bin": 500,
      "count": 145
    },
    {
      "bin": 600, 
      "count": 189
    }
  ],
  "field": "words_count",
  "interval.start": 0,
  "interval.end": 5000,
  "interval.width": 100,
  "published_at.start": "2024-01-01T00:00:00Z",
  "published_at.end": "2024-01-31T23:59:59Z"
}
```

### Implementation Example
```python
class QuantexaHistogramAnalyzer:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news'
        self.auth_url = 'https://api.aylien.com/v1/oauth/token'
        self.access_token = None
        self.token_expires = None
    
    def ensure_auth(self):
        """Ensure valid OAuth token"""
        if not self.access_token or datetime.now() >= self.token_expires:
            response = requests.post(
                self.auth_url,
                auth=(self.username, self.password),
                data={'grant_type': 'password'}
            )
            if response.status_code == 200:
                token_data = response.json()
                self.access_token = token_data['access_token']
                self.token_expires = datetime.now() + timedelta(hours=1)
    
    def get_headers(self):
        """Get authentication headers"""
        self.ensure_auth()
        return {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id,
            'Content-Type': 'application/x-www-form-urlencoded'
        }
    
    def analyze_article_lengths(self, query_params=None, days=30):
        """Analyze distribution of article word counts"""
        headers = self.get_headers()
        
        params = query_params.copy() if query_params else {}
        params.update({
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'field': 'words_count',
            'interval.start': 0,
            'interval.end': 3000,
            'interval.width': 200
        })
        
        response = requests.post(
            f'{self.base_url}/histograms',
            headers=headers,
            data=params
        )
        
        if response.status_code != 200:
            return []
        
        histogram_data = response.json()
        
        return [{
            'word_range': f"{bucket['bin']}-{bucket['bin'] + 200}",
            'article_count': bucket['count']
        } for bucket in histogram_data.get('intervals', [])]
    
    def analyze_source_authority(self, query_params=None, days=30):
        """Analyze distribution of source authority (Alexa rankings)"""
        headers = self.get_headers()
        
        params = query_params.copy() if query_params else {}
        params.update({
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'field': 'source.rankings.alexa.rank',
            'interval.start': 1,
            'interval.end': 100000,
            'interval.width': 10000
        })
        
        response = requests.post(
            f'{self.base_url}/histograms',
            headers=headers,
            data=params
        )
        
        if response.status_code != 200:
            return {}
        
        histogram_data = response.json()
        
        # Categorize by authority level
        authority_levels = {
            'Very High (1-1K)': 0,
            'High (1K-10K)': 0, 
            'Medium (10K-100K)': 0,
            'Low (100K+)': 0
        }
        
        for bucket in histogram_data.get('intervals', []):
            rank = bucket['bin']
            count = bucket['count']
            
            if rank <= 1000:
                authority_levels['Very High (1-1K)'] += count
            elif rank <= 10000:
                authority_levels['High (1K-10K)'] += count
            elif rank <= 100000:
                authority_levels['Medium (10K-100K)'] += count
            else:
                authority_levels['Low (100K+)'] += count
        
        return authority_levels

# Usage
histogram_analyzer = QuantexaHistogramAnalyzer('username', 'password', 'app_id')
length_analysis = histogram_analyzer.analyze_article_lengths({'text': 'technology'})
```

## Cross-Endpoint Analytics Workflows

### JavaScript Multi-Endpoint Analysis
```javascript
class QuantexaMultiEndpointAnalyzer {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.authURL = 'https://api.aylien.com/v1/oauth/token';
        this.accessToken = null;
        this.tokenExpires = null;
    }
    
    async ensureAuth() {
        if (!this.accessToken || Date.now() >= this.tokenExpires) {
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
                this.tokenExpires = Date.now() + (60 * 60 * 1000);
            }
        }
    }
    
    async getHeaders() {
        await this.ensureAuth();
        return {
            'Authorization': `Bearer ${this.accessToken}`,
            'AppId': this.appId,
            'Content-Type': 'application/x-www-form-urlencoded'
        };
    }
    
    async analyzeBrandCoverage(brandName, days = 30) {
        const headers = await this.getHeaders();
        
        // Use verified entity syntax
        const baseParams = new URLSearchParams({
            'entities': `{{surface_forms:"${brandName}" AND overall_prominence:>=0.6}}`,
            'published_at': `[NOW-${days}DAYS TO NOW]`
        });
        
        // Parallel requests for efficiency
        const [volumeData, clusters, coMentions, contentMetrics] = await Promise.all([
            // Volume trend
            fetch(`${this.baseURL}/time_series`, {
                method: 'POST',
                headers,
                body: new URLSearchParams({
                    ...Object.fromEntries(baseParams),
                    period: '+1DAY'
                })
            }).then(r => r.ok ? r.json() : null),
            
            // Story clustering
            fetch(`${this.baseURL}/clusters`, {
                method: 'POST',
                headers,
                body: new URLSearchParams({
                    ...Object.fromEntries(baseParams),
                    'story_count.min': '10'
                })
            }).then(r => r.ok ? r.json() : null),
            
            // Co-mentioned entities
            fetch(`${this.baseURL}/trends`, {
                method: 'POST',
                headers,
                body: new URLSearchParams({
                    ...Object.fromEntries(baseParams),
                    field: 'entities.surface_forms.text'
                })
            }).then(r => r.ok ? r.json() : null),
            
            // Content metrics
            fetch(`${this.baseURL}/histograms`, {
                method: 'POST',
                headers,
                body: new URLSearchParams({
                    ...Object.fromEntries(baseParams),
                    field: 'words_count',
                    'interval.start': '0',
                    'interval.end': '3000',
                    'interval.width': '200'
                })
            }).then(r => r.ok ? r.json() : null)
        ]);
        
        return {
            brand: brandName,
            volume_trend: volumeData?.time_series || [],
            major_themes: clusters?.clusters?.slice(0, 5) || [],
            co_mentioned_entities: coMentions?.trends
                ?.filter(trend => trend.value.toLowerCase() !== brandName.toLowerCase())
                ?.slice(0, 10) || [],
            content_metrics: contentMetrics?.intervals || []
        };
    }
}

// Usage
const analyzer = new QuantexaMultiEndpointAnalyzer('username', 'password', 'app_id');
const brandAnalysis = await analyzer.analyzeBrandCoverage('Apple Inc.');
```

## Error Handling

### Common Analytics Endpoint Errors
```json
{
  "errors": [
    {
      "code": "KB422",
      "detail": "Field parameter is required for trends endpoint",
      "id": "trends_missing_field",
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

### Validation Checklist
- [ ] **Trends endpoint**: Always include required `field` parameter
- [ ] **Histograms endpoint**: Always include required `field` parameter
- [ ] **Clusters endpoint**: Use verified parameter names (story_count.min, earliest_story.start)
- [ ] **Time ranges**: Include published_at or time ranges for all endpoints
- [ ] **Authentication**: Use proper OAuth Bearer tokens + AppId headers

## Performance Optimization

### Query Efficiency
- **Time Bounds**: Always include time ranges to limit data scope
- **Appropriate Limits**: Use reasonable limits for trends and histogram buckets
- **Specific Filters**: Combine with entity/category filters to reduce processing
- **POST Method**: Use POST for complex queries with multiple parameters

### Data Processing
- **Parallel Requests**: Use Promise.all() or threading for multiple endpoint calls
- **Caching Strategy**: Cache analytical results for frequently accessed topics
- **Batch Processing**: Group similar analysis requests when possible

## Next Steps

- **Multi-Language Coverage**: Navigate international content → [Document 11](11-multilanguage-global-coverage.md)
- **Source Management**: Master publisher-based filtering → [Document 12](12-source-management-filtering.md)
- **Sentiment Analysis**: Leverage NLP sentiment capabilities → [Document 13](13-sentiment-analysis-nlp.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*