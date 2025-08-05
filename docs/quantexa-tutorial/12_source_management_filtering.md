# Quantexa News API v6.1.0: Source Management & Content Filtering

## Overview

Quantexa News API v6.1.0 (powered by AYLIEN technology) aggregates content from thousands of global publishers with comprehensive source metadata, enabling precise publisher-based filtering, authority assessment, and content quality control.

**Key Capabilities:**
- Publisher filtering by name, domain, or geographic location
- Source authority ranking using traffic metrics
- Licensed vs. public content classification
- Geographic source distribution analysis
- Source discovery through trending analysis

## Source Structure (Verified)

### Source Object Format (From Official Documentation)
```json
{
  "source": {
    "id": 123,
    "name": "Reuters",
    "domain": "reuters.com",
    "home_page_url": "https://www.reuters.com/",
    "locations": [
      {
        "country": "US",
        "state": "New York",
        "city": "New York"
      }
    ],
    "rankings": {
      "alexa": [
        {
          "rank": 284,
          "country": "US"
        }
      ]
    },
    "scopes": [
      {
        "country": "US",
        "level": "national"
      }
    ]
  },
  "license_type": 1
}
```

### Key Fields (Verified from OpenAPI Spec)
- **`id`**: Unique source identifier
- **`name`**: Publisher display name
- **`domain`**: Primary website domain
- **`locations`**: Publisher headquarters location(s)
- **`rankings.alexa`**: Website traffic ranking array (lower = higher traffic)
- **`license_type`**: 0 = public web, 1 = licensed content
- **`scopes`**: Geographic coverage areas with level (international/national/local)

## Source Filtering (Verified Parameter Syntax)

### Basic Source Queries
```bash
# Specific publisher (verified parameter)
source.name=Reuters

# Multiple publishers using AQL
aql=source.name:(Reuters OR BBC OR CNN)

# Domain-based filtering (verified parameter)
source.domain=bbc.com

# Source ID filtering (verified parameter)
source.id=123
```

### Authority-Based Filtering (Verified)
```bash
# High-authority sources (top 1000 sites)
source.rankings.alexa.rank.min=1
source.rankings.alexa.rank.max=1000

# Using AQL for ranking ranges
aql=source.rankings.alexa.rank:[1 TO 1000]

# Exclude low-authority sources
aql=NOT source.rankings.alexa.rank:[50000 TO *]
```

### Geographic Source Filtering (Verified from Official Docs)
```bash
# US-based publishers (verified parameter)
source.locations.country=US

# Multiple countries using AQL
aql=source.locations.country:(US OR GB OR CA)

# State/province filtering (verified parameter)
source.locations.state=California

# City filtering (verified parameter)  
source.locations.city=London

# Source scope filtering (verified parameter)
source.scopes.country=US
source.scopes.level=national
```

## Licensed vs Public Content (Verified)

### Content Classification
Based on official documentation:
- **License Type 0**: Public web content (freely accessible)
- **License Type 1**: Licensed premium content (subscription/paid sources)

### Filtering by License Type
```bash
# Public content only (verified field from v5 docs)
# Note: license_type filtering should be done at response processing level
# API does not expose license_type as a query parameter in v6

# Filter in post-processing
stories = response['stories']
public_stories = [story for story in stories if story.get('license_type') == 0]
licensed_stories = [story for story in stories if story.get('license_type') == 1]
```

## Source Discovery (Updated Approach)

### Discovery Through Trends Endpoint
Since dedicated autocomplete endpoints are not confirmed for v6, use the trends endpoint for source discovery:

```bash
# Discover sources covering a topic (verified approach)
field=source.name&text=artificial intelligence&published_at=[NOW-30DAYS TO NOW]

# Discover domains  
field=source.domain&published_at=[NOW-7DAYS TO NOW]
```

## Implementation Examples

### Python Source Analysis (Updated Authentication)
```python
import requests
from datetime import datetime, timedelta

class QuantexaSourceAnalyzer:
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
    
    def discover_sources_by_topic(self, topic, limit=20, days=30):
        """Find sources covering a specific topic using trends endpoint"""
        headers = self.get_headers()
        
        response = requests.post(f'{self.base_url}/trends', 
            headers=headers,
            data={
                'text': topic,
                'field': 'source.name',
                'published_at': f'[NOW-{days}DAYS TO NOW]',
                'per_page': limit
            }
        )
        
        if response.status_code == 200:
            return response.json()['trends']
        else:
            self.handle_api_error(response)
            return []
    
    def analyze_source_authority(self, query_params, days=30):
        """Analyze source authority distribution"""
        headers = self.get_headers()
        
        data = query_params.copy()
        data['published_at'] = f'[NOW-{days}DAYS TO NOW]'
        data['per_page'] = 100
        
        response = requests.post(f'{self.base_url}/stories', 
            headers=headers, data=data)
        
        if response.status_code != 200:
            self.handle_api_error(response)
            return {}
            
        stories = response.json()['stories']
        
        authority_buckets = {
            'very_high': 0,    # 1-1K
            'high': 0,         # 1K-10K  
            'medium': 0,       # 10K-100K
            'low': 0,          # 100K+
            'unranked': 0      # No ranking data
        }
        
        for story in stories:
            rankings = story.get('source', {}).get('rankings', {}).get('alexa', [])
            rank = rankings[0]['rank'] if rankings else None
            
            if not rank:
                authority_buckets['unranked'] += 1
            elif rank <= 1000:
                authority_buckets['very_high'] += 1
            elif rank <= 10000:
                authority_buckets['high'] += 1
            elif rank <= 100000:
                authority_buckets['medium'] += 1
            else:
                authority_buckets['low'] += 1
        
        return authority_buckets
    
    def get_top_sources(self, query_params, limit=20, days=30):
        """Identify most active sources for a topic using trends endpoint"""
        headers = self.get_headers()
        
        data = query_params.copy()
        data.update({
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'field': 'source.name',
            'per_page': limit
        })
        
        response = requests.post(f'{self.base_url}/trends', 
            headers=headers, data=data)
        
        if response.status_code != 200:
            self.handle_api_error(response)
            return []
        
        trends = response.json()['trends']
        
        # Enrich with basic source information from stories
        enriched_sources = []
        for trend in trends:
            # Get a sample story from this source to extract metadata
            sample_response = requests.post(f'{self.base_url}/stories',
                headers=headers,
                data={
                    'source.name': trend['value'],
                    'per_page': 1
                }
            )
            
            source_data = {}
            if sample_response.status_code == 200:
                stories = sample_response.json()['stories']
                if stories:
                    source = stories[0].get('source', {})
                    source_data = {
                        'domain': source.get('domain', 'Unknown'),
                        'country': source.get('locations', [{}])[0].get('country', 'Unknown') if source.get('locations') else 'Unknown',
                        'alexa_rank': source.get('rankings', {}).get('alexa', [{}])[0].get('rank') if source.get('rankings', {}).get('alexa') else None
                    }
            
            enriched_sources.append({
                'name': trend['value'],
                'article_count': trend['count'],
                'domain': source_data.get('domain', 'Unknown'),
                'country': source_data.get('country', 'Unknown'),
                'authority_rank': source_data.get('alexa_rank')
            })
        
        return enriched_sources
    
    def analyze_content_mix(self, query_params, days=30):
        """Analyze mix of licensed vs public content"""
        headers = self.get_headers()
        
        data = query_params.copy()
        data['published_at'] = f'[NOW-{days}DAYS TO NOW]'
        data['per_page'] = 100
        
        response = requests.post(f'{self.base_url}/stories', 
            headers=headers, data=data)
        
        if response.status_code != 200:
            self.handle_api_error(response)
            return {}
            
        stories = response.json()['stories']
        
        license_counts = {'public': 0, 'licensed': 0}
        
        for story in stories:
            license_type = story.get('license_type', 0)
            if license_type == 1:
                license_counts['licensed'] += 1
            else:
                license_counts['public'] += 1
        
        total = len(stories)
        return {
            'total_stories': total,
            'public_count': license_counts['public'],
            'licensed_count': license_counts['licensed'],
            'public_percentage': (license_counts['public'] / total) * 100 if total > 0 else 0,
            'licensed_percentage': (license_counts['licensed'] / total) * 100 if total > 0 else 0
        }
    
    def handle_api_error(self, response):
        """Handle API errors properly"""
        if response.status_code == 400:
            error_data = response.json()
            error_detail = error_data.get('errors', [{}])[0].get('detail', 'Bad request')
            raise ValueError(f"Bad request: {error_detail}")
        elif response.status_code == 401:
            raise ValueError("Authentication failed - refresh token or check credentials")
        elif response.status_code == 403:
            raise PermissionError("Feature not available on subscription plan")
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

# Usage
analyzer = QuantexaSourceAnalyzer('username', 'password', 'app_id')
tech_sources = analyzer.discover_sources_by_topic('artificial intelligence')
authority_analysis = analyzer.analyze_source_authority({'text': 'technology'})
content_mix = analyzer.analyze_content_mix({'text': 'finance'})
```

### JavaScript Source Management (Updated Authentication)
```javascript
class QuantexaSourceManager {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.authURL = 'https://api.aylien.com/v1/oauth/token';
        this.accessToken = null;
        this.tokenExpires = null;
        this.authorityTiers = {
            premium: { min: 1, max: 1000 },
            high: { min: 1001, max: 10000 },
            medium: { min: 10001, max: 100000 },
            low: { min: 100001, max: Infinity }
        };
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
            } else {
                throw new Error(`Authentication failed: ${response.status}`);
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
    
    async discoverSourcesByTopic(topic, limit = 20, days = 30) {
        const headers = await this.getHeaders();
        
        const formData = new URLSearchParams({
            text: topic,
            field: 'source.name',
            published_at: `[NOW-${days}DAYS TO NOW]`,
            per_page: limit
        });
        
        const response = await fetch(`${this.baseURL}/trends`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        if (response.ok) {
            const data = await response.json();
            return data.trends || [];
        } else {
            this.handleApiError(response);
            return [];
        }
    }
    
    async filterByAuthority(queryParams, authorityTier, days = 30) {
        const tier = this.authorityTiers[authorityTier];
        if (!tier) {
            throw new Error(`Invalid authority tier: ${authorityTier}`);
        }
        
        const headers = await this.getHeaders();
        
        const formData = new URLSearchParams({
            published_at: `[NOW-${days}DAYS TO NOW]`,
            'source.rankings.alexa.rank.min': tier.min,
            per_page: 100
        });
        
        if (tier.max !== Infinity) {
            formData.append('source.rankings.alexa.rank.max', tier.max);
        }
        
        // Add other query parameters
        Object.entries(queryParams).forEach(([key, value]) => {
            formData.append(key, value);
        });
        
        const response = await fetch(`${this.baseURL}/stories`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        if (response.ok) {
            return await response.json();
        } else {
            this.handleApiError(response);
            return null;
        }
    }
    
    async analyzeSourceDiversity(queryParams, days = 30) {
        const headers = await this.getHeaders();
        
        const formData = new URLSearchParams({
            field: 'source.locations.country',
            published_at: `[NOW-${days}DAYS TO NOW]`,
            per_page: 50
        });
        
        Object.entries(queryParams).forEach(([key, value]) => {
            formData.append(key, value);
        });
        
        const response = await fetch(`${this.baseURL}/trends`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        if (!response.ok) {
            this.handleApiError(response);
            return null;
        }
        
        const data = await response.json();
        const totalSources = data.trends.reduce((sum, trend) => sum + trend.count, 0);
        
        return {
            geographic_distribution: data.trends.map(trend => ({
                country: trend.value,
                source_count: trend.count,
                percentage: (trend.count / totalSources) * 100
            })),
            diversity_score: this.calculateDiversityScore(data.trends),
            total_countries: data.trends.length
        };
    }
    
    calculateDiversityScore(trends) {
        // Shannon diversity index for source distribution
        const total = trends.reduce((sum, trend) => sum + trend.count, 0);
        let diversity = 0;
        
        for (const trend of trends) {
            const proportion = trend.count / total;
            if (proportion > 0) {
                diversity -= proportion * Math.log2(proportion);
            }
        }
        
        return diversity;
    }
    
    async validateSources(sources) {
        const results = {};
        
        for (const source of sources) {
            try {
                const headers = await this.getHeaders();
                
                const formData = new URLSearchParams({
                    'source.name': source,
                    published_at: '[NOW-30DAYS TO NOW]',
                    per_page: 1
                });
                
                const response = await fetch(`${this.baseURL}/stories`, {
                    method: 'POST',
                    headers,
                    body: formData
                });
                
                if (response.ok) {
                    const data = await response.json();
                    
                    if (data.stories && data.stories.length > 0) {
                        const sourceData = data.stories[0].source;
                        const rankings = sourceData.rankings?.alexa || [];
                        
                        results[source] = {
                            verified: true,
                            domain: sourceData.domain,
                            country: sourceData.locations?.[0]?.country || 'Unknown',
                            has_ranking: rankings.length > 0,
                            authority_rank: rankings[0]?.rank || null
                        };
                    } else {
                        results[source] = {
                            verified: false,
                            reason: 'No recent articles found from this source'
                        };
                    }
                } else {
                    results[source] = {
                        verified: false,
                        reason: `API error: ${response.status}`
                    };
                }
            } catch (error) {
                results[source] = {
                    verified: false,
                    reason: `Validation error: ${error.message}`
                };
            }
        }
        
        return results;
    }
    
    async handleApiError(response) {
        if (response.status === 400) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Bad request';
            throw new Error(`Bad request: ${errorDetail}`);
        } else if (response.status === 401) {
            throw new Error('Authentication failed - check credentials');
        } else if (response.status === 403) {
            throw new Error('Feature not available on subscription plan');
        } else if (response.status === 422) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Invalid parameters';
            throw new Error(`Parameter validation error: ${errorDetail}`);
        } else if (response.status === 429) {
            const resetTime = response.headers.get('x-ratelimit-hit-reset');
            throw new Error(`Rate limit exceeded - retry after ${resetTime}`);
        } else if (response.status >= 500) {
            throw new Error(`Server error (${response.status}) - retry request`);
        } else {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
    }
}

// Usage
const sourceManager = new QuantexaSourceManager('username', 'password', 'app_id');
const techSources = await sourceManager.discoverSourcesByTopic('artificial intelligence');
const premiumContent = await sourceManager.filterByAuthority({text: 'finance'}, 'premium');
const sourceDiversity = await sourceManager.analyzeSourceDiversity({text: 'technology'});
```

## Content Quality Assessment (Updated)

### Quality Indicators
- **Source Authority**: Alexa ranking as traffic proxy (note: snapshot from historical data)
- **Geographic Diversity**: Coverage across different regions
- **License Mix**: Balance of premium vs. public sources
- **Source Consistency**: Reliable publisher track record

### Quality Scoring Implementation
```python
def calculate_content_quality_score(stories):
    """Calculate quality score based on source characteristics"""
    if not stories:
        return 0
    
    total_score = 0
    scored_stories = 0
    
    for story in stories:
        story_score = 0
        source = story.get('source', {})
        
        # Authority score (40% weight)
        rankings = source.get('rankings', {}).get('alexa', [])
        alexa_rank = rankings[0]['rank'] if rankings else None
        
        if alexa_rank:
            if alexa_rank <= 1000:
                story_score += 40
            elif alexa_rank <= 10000:
                story_score += 30
            elif alexa_rank <= 100000:
                story_score += 20
            else:
                story_score += 10
        
        # Licensed content bonus (30% weight)
        if story.get('license_type') == 1:
            story_score += 30
        
        # Geographic scope (30% weight)
        scopes = source.get('scopes', [])
        if any(scope.get('level') == 'international' for scope in scopes):
            story_score += 30
        elif any(scope.get('level') == 'national' for scope in scopes):
            story_score += 20
        else:
            story_score += 10
        
        total_score += story_score
        scored_stories += 1
    
    return total_score / scored_stories if scored_stories > 0 else 0
```

## Best Practices (Updated)

### Source Selection Strategy
- **Authority Filtering**: Use Alexa rankings to ensure credible sources (historical data)
- **Geographic Balance**: Include sources from relevant geographic regions
- **License Mix**: Balance premium and public sources based on needs
- **Domain Diversity**: Avoid over-reliance on single publishers

### Performance Optimization
- **Source Caching**: Cache source metadata for frequently used publishers
- **Batch Discovery**: Use trends endpoint efficiently for source discovery
- **Authority Prefiltering**: Apply ranking filters using parameter ranges
- **POST Method**: Use POST for complex source filtering queries

### Error Handling (V6.1.0 Compliant)
```python
def handle_source_filtering_errors(response):
    """Handle source filtering specific errors"""
    if response.status_code == 422:
        error_data = response.json()
        detail = error_data.get('errors', [{}])[0].get('detail', '')
        if 'source' in detail.lower():
            raise ValueError(f"Invalid source parameter: {detail}")
    elif response.status_code == 400:
        error_data = response.json()
        if 'unsupported query parameter' in error_data.get('errors', [{}])[0].get('detail', '').lower():
            raise ValueError("Unsupported source parameter - check v6.1.0 documentation")
```

## Next Steps

- **Sentiment Analysis**: Leverage NLP sentiment capabilities → [Document 13](13-sentiment-analysis-nlp.md)
- **Integration Patterns**: Enterprise production best practices → [Document 14](14-integration-patterns-best-practices.md)
- **Comparative Analysis**: Framework for vendor evaluation → [Document 15](15-comparative-analysis-framework.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*