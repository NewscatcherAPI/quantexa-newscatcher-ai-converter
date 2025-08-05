# Quantexa News API v6.1.0: Categories & Classification Systems

## Overview

Quantexa's classification system (powered by AYLIEN technology) automatically categorizes news articles using multiple taxonomy systems. Each article receives category assignments with confidence scores, enabling precise content filtering and analysis.

**Available Taxonomies:**
- **Smart Tagger**: ~3,000 proprietary topical categories
- **Industry Classifications**: ~1,500 business sectors (separate `industries` parameter)
- **IPTC**: International Press Telecommunications Council standard
- **IAB**: Interactive Advertising Bureau categories

## Category Structure

### Category Object Format (Verified)
```json
{
  "taxonomy": "aylien",
  "id": "ay.tech.ai",
  "label": "Artificial Intelligence", 
  "score": 0.89,
  "confident": true,
  "links": {
    "parents": ["https://api.aylien.com/api/v1/classify/taxonomy/aylien/ay.tech"],
    "self": "https://api.aylien.com/api/v1/classify/taxonomy/aylien/ay.tech.ai"
  }
}
```

### Key Fields (Verified)
- **`taxonomy`**: Classification system used (aylien, iptc, iab-qag)
- **`id`**: Unique category identifier
- **`label`**: Human-readable category name
- **`score`**: Confidence score (0-1, higher = more confident)
- **`confident`**: Boolean indicating high-confidence classification (threshold varies by taxonomy)
- **`links`**: Hierarchical relationship URLs

## Smart Tagger Taxonomy (Verified)

### Hierarchical Structure
```
ay.tech (Technology)
├── ay.tech.ai (Artificial Intelligence)
├── ay.tech.mobile (Mobile Technology)
├── ay.tech.cloud (Cloud Computing)
└── ay.tech.cyber (Cybersecurity)

ay.fin (Finance)
├── ay.fin.markets (Financial Markets)
├── ay.fin.banking (Banking)
└── ay.fin.crypto (Cryptocurrency)
```

### Major Category Groups (Verified from Official Docs)
- **ay.tech**: Technology and computing
- **ay.fin**: Finance and economics  
- **ay.pol**: Politics and government
- **ay.culture**: Culture, Entertainment and the Arts
- **ay.spec**: Special categories (e.g., ay.spec.adverse for Adverse Events)

## Industry Classifications (Separate Parameter)

### Industry Parameter Syntax (Verified)
```bash
# Industries use separate parameter
industries={{id:(in.hcare.pharma) AND score:[0.7 TO 1]}}

# Search by industry label
industries={{label:("Pharmaceuticals") AND score:[0.7 TO 1]}}
```

### Key Industry Sectors (Verified)
- **in.hcare.pharma**: Pharmaceutical and biotech
- **in.energy**: Oil, gas, renewable energy
- **in.retail**: Consumer retail and e-commerce
- **in.automotive**: Car manufacturing, parts, services

## IPTC Taxonomy (Verified)

### Standard News Categories
```json
{
  "taxonomy": "iptc",
  "id": "04000000",
  "label": "economy, business and finance",
  "score": 0.85
}
```

### Major IPTC Categories (Verified)
- **01000000**: arts, culture and entertainment
- **04000000**: economy, business and finance
- **11000000**: politics
- **15000000**: science and technology

## IAB Taxonomy (Verified)

### IAB Categories
```json
{
  "taxonomy": "iab-qag",
  "id": "IAB1",
  "label": "Arts & Entertainment",
  "score": 0.72
}
```

### Key IAB Categories
- **IAB1**: Arts & Entertainment
- **IAB3**: Business
- **IAB3-10**: Human Resources

## Category-Based Filtering (Official Syntax)

### Basic Category Queries (Verified)
```bash
# Technology articles with high confidence (flat parameter)
categories={{taxonomy:aylien AND id:(ay.tech) AND score:>=0.8}}

# Using AQL syntax
aql=categories:{{taxonomy:aylien AND id:"ay.tech" AND score:[0.8 TO *]}}

# Financial news from any taxonomy
categories={{taxonomy:aylien AND id:(ay.fin)}} OR {{taxonomy:iptc AND id:04000000}}
```

### Multi-Category Logic (Verified)
```bash
# Multiple categories with OR logic
categories={{taxonomy:aylien AND id:(ay.tech OR ay.fin) AND score:>=0.7}}

# Using AQL for complex logic
aql=(categories:{{taxonomy:aylien AND id:"ay.tech.ai"}}) AND NOT (categories:{{taxonomy:aylien AND id:"ay.fin.crypto"}})
```

### Confidence-Based Filtering (Verified)
```bash
# Only high-confidence classifications using flat parameter
categories.confident=true

# Score range filtering
categories={{taxonomy:aylien AND score:[0.5 TO 1.0]}}

# Very high confidence threshold
categories={{taxonomy:aylien AND score:>=0.9}}
```

## Parameter Syntax (Official Format)

### Flat Parameters (Current Recommended Syntax)
```bash
# Basic category search
categories={{taxonomy:aylien AND id:(ay.tech) AND score:>=0.65}}

# Multiple categories
categories={{taxonomy:aylien AND id:(ay.tech OR ay.fin) AND score:>=0.7}}

# IPTC category by ID
categories={{taxonomy:iptc AND id:04000000 AND score:[0.8 TO *]}}

# IAB category by label
categories={{taxonomy:iab-qag AND label:"Human Resources"}}
```

### AQL Format (For Complex Queries)
```bash
# Basic AQL category query
aql=categories:{{taxonomy:aylien AND id:"ay.tech" AND score:[0.7 TO *]}}

# Complex Boolean logic with AQL
aql=(categories:{{taxonomy:aylien AND id:"ay.tech"}}) OR (categories:{{taxonomy:iptc AND id:"15000000"}})
```

## Implementation Examples

### Python Category Analysis
```python
import requests
from datetime import datetime, timedelta

class QuantexaCategoryAnalyzer:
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
    
    def get_category_distribution(self, base_query="", days=30):
        """Analyze category distribution for a query"""
        headers = self.get_headers()
        
        # Use flat parameter syntax
        query_data = {
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'categories.confident': 'true',
            'per_page': 100
        }
        
        if base_query:
            query_data['text'] = base_query
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=headers,
            data=query_data
        )
        
        if response.status_code != 200:
            return None
            
        stories = response.json()['stories']
        category_counts = {}
        
        for story in stories:
            for category in story.get('categories', []):
                if category.get('confident', False):  # Only high-confidence categories
                    key = f"{category['taxonomy']}:{category['id']}"
                    category_counts[key] = category_counts.get(key, 0) + 1
        
        return sorted(category_counts.items(), key=lambda x: x[1], reverse=True)
    
    def compare_category_volumes(self, category_ids, days=7):
        """Compare volumes across different categories"""
        results = {}
        headers = self.get_headers()
        
        for category_id in category_ids:
            # Use official flat parameter syntax
            query_data = {
                'published_at': f'[NOW-{days}DAYS TO NOW]',
                'categories': f'{{{{taxonomy:aylien AND id:({category_id}) AND score:>=0.7}}}}',
                'per_page': 1  # We just need the count
            }
            
            response = requests.post(
                f'{self.base_url}/stories',
                headers=headers,
                data=query_data
            )
            
            if response.status_code == 200:
                # Note: Actual count would need to be extracted from response metadata
                results[category_id] = len(response.json()['stories'])
        
        return results
    
    def get_category_sentiment(self, category_id, days=7):
        """Analyze sentiment for specific category"""
        headers = self.get_headers()
        
        query_data = {
            'categories': f'{{{{taxonomy:aylien AND id:({category_id}) AND score:>=0.7}}}}',
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'per_page': 100
        }
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=headers,
            data=query_data
        )
        
        if response.status_code != 200:
            return None
            
        stories = response.json()['stories']
        sentiment_stats = {'positive': 0, 'negative': 0, 'neutral': 0}
        
        for story in stories:
            polarity = story.get('sentiment', {}).get('body', {}).get('polarity', 'neutral')
            sentiment_stats[polarity] += 1
        
        return sentiment_stats

# Usage
analyzer = QuantexaCategoryAnalyzer('username', 'password', 'app_id')
category_dist = analyzer.get_category_distribution("artificial intelligence")
sentiment_analysis = analyzer.get_category_sentiment("ay.tech.ai")
```

### JavaScript Category Filtering
```javascript
class QuantexaCategoryFilter {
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
    
    async searchByCategory(categoryId, confidence = 0.7, days = 7) {
        const headers = await this.getHeaders();
        
        // Use official flat parameter syntax
        const formData = new URLSearchParams({
            'categories': `{{taxonomy:aylien AND id:(${categoryId}) AND score:>=${confidence}}}`,
            'published_at': `[NOW-${days}DAYS TO NOW]`,
            'per_page': 50
        });
        
        const response = await fetch(`${this.baseURL}/stories`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        return response.ok ? await response.json() : null;
    }
    
    async compareCategoryVolumes(categories, days = 30) {
        const results = {};
        
        for (const category of categories) {
            const headers = await this.getHeaders();
            
            const formData = new URLSearchParams({
                'categories': `{{taxonomy:aylien AND id:(${category}) AND score:>=0.65}}`,
                'categories.confident': 'true',
                'published_at': `[NOW-${days}DAYS TO NOW]`,
                'per_page': 1
            });
            
            const response = await fetch(`${this.baseURL}/stories`, {
                method: 'POST',
                headers,
                body: formData
            });
            
            if (response.ok) {
                const data = await response.json();
                results[category] = data.stories.length; // Note: This would need proper count extraction
            }
        }
        
        return results;
    }
    
    buildMultiCategoryQuery(categories, operator = 'OR', confidence = 0.65) {
        const categoryConditions = categories.map(cat => `id:(${cat})`);
        const categoryClause = categoryConditions.join(` ${operator} `);
        
        return `{{taxonomy:aylien AND (${categoryClause}) AND score:>=${confidence}}}`;
    }
}

// Usage
const filter = new QuantexaCategoryFilter('username', 'password', 'app_id');
const techNews = await filter.searchByCategory('ay.tech', 0.8, 7);
const categoryComparison = await filter.compareCategoryVolumes(['ay.tech', 'ay.fin'], 30);
```

## Best Practices (Verified)

### Confidence Score Usage
- **≥0.9**: Very high confidence, use for precise filtering
- **≥0.7**: High confidence, good for most applications  
- **≥0.5**: Medium confidence, broader but noisier results
- **categories.confident=true**: Use boolean flag for high-confidence filtering

### Multi-Taxonomy Strategy
```bash
# Use multiple taxonomies for comprehensive coverage
categories={{taxonomy:aylien AND id:(ay.tech.ai)}} OR {{taxonomy:iptc AND id:15000000}}
```

### Hierarchical Filtering (Verified)
```bash
# Parent category includes all children automatically
categories={{taxonomy:aylien AND id:(ay.tech)}}  # Includes ay.tech.ai, ay.tech.mobile, etc.

# Specific subcategory only
categories={{taxonomy:aylien AND id:(ay.tech.ai)}}  # Only AI articles
```

## Common Query Patterns (Updated with Correct Syntax)

### Industry Analysis (Using Separate Industries Parameter)
```bash
# Automotive industry news with high confidence
industries={{id:(in.automotive) AND score:>=0.8}} AND published_at:[NOW-30DAYS TO NOW]
```

### Topic Research
```bash
# Technology articles using flat parameter
categories={{taxonomy:aylien AND id:(ay.tech) AND score:>=0.75}}

# Excluding specific subcategories with AQL
aql=categories:{{taxonomy:aylien AND id:"ay.tech"}} AND NOT categories:{{taxonomy:aylien AND id:"ay.tech.social"}}
```

### Cross-Category Analysis
```bash
# Articles covering both technology and finance
categories={{taxonomy:aylien AND id:(ay.tech)}} AND categories={{taxonomy:aylien AND id:(ay.fin)}}
```

### Regulatory Monitoring
```bash
# Government policy affecting technology sector
categories={{taxonomy:aylien AND id:(ay.pol)}} AND categories={{taxonomy:aylien AND id:(ay.tech)}}
```

## Performance Considerations

### Query Optimization
- Use `categories.confident=true` for faster queries with high-quality results
- Combine category filters with time ranges for better performance
- Prefer specific category IDs over broad parent categories when possible
- Use flat parameters for simple queries, AQL for complex Boolean logic

### Caching Strategy
- Cache category distribution results for frequently used queries
- Store category mappings (ID to label) for UI display
- Monitor category trends over time for pattern recognition

## Error Handling

### Common Parameter Errors
```json
{
  "errors": [
    {
      "code": "KB422",
      "detail": "Invalid category taxonomy specified",
      "id": "categories_invalid_taxonomy",
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

### Validation Checklist
- [ ] Verify taxonomy names: `aylien`, `iptc`, `iab-qag`
- [ ] Check category ID format for each taxonomy
- [ ] Ensure score ranges are 0-1
- [ ] Use proper double-brace syntax: `{{}}`
- [ ] Separate industries parameter from categories

## Next Steps

- **Time Analysis**: Implement temporal analysis workflows → [Document 9](09-time-based-analysis.md)
- **Advanced Analytics**: Multi-endpoint analytical workflows → [Document 10](10-advanced-analytics-endpoints.md)
- **Multi-Language Coverage**: Navigate international content → [Document 11](11-multilanguage-global-coverage.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*