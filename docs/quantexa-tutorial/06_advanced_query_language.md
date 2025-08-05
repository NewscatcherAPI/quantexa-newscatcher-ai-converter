# Quantexa News API v6.1.0: Advanced Query Language (AQL)

## Overview

AQL (AYLIEN Query Language) is a Lucene-based syntax that enables complex searches through a single `aql` parameter. It provides more powerful querying capabilities than individual URL parameters and allows for complex Boolean logic across multiple fields.

**Key Benefits:**
- Complex Boolean logic across multiple fields
- Nested queries and field-specific searches
- Single parameter for complex query construction
- Better performance for advanced searches
- Support for OR operations (not possible with flat parameters)

## AQL vs Flat Parameters

### Flat Parameters (Basic)
```bash
# Multiple URL parameters (limited to AND logic)
text=artificial intelligence&language=en&sentiment.body.polarity=positive
```

### AQL Equivalent
```bash
# Single AQL parameter with explicit Boolean logic
aql=(text:"artificial intelligence") AND (language:en) AND (sentiment.body.polarity:positive)
```

### AQL Advantages - OR Logic
```bash
# OR logic not possible with flat parameters
aql=(text:"money laundering") OR (translations.en.body:"money laundering")
```

## Basic AQL Syntax

### Field Targeting
```bash
# Search specific fields
aql=title:"AI breakthrough"
aql=body:"machine learning"
aql=text:"artificial intelligence"
```

### Boolean Operators
```bash
# AND operator (both conditions must match)
aql=text:"AI" AND language:en

# OR operator (either condition can match)
aql=text:"AI" OR text:"artificial intelligence"

# NOT operator (exclude results)
aql=text:"technology" NOT text:"cryptocurrency"
```

### Parentheses for Grouping
```bash
# Complex Boolean logic
aql=(text:"AI" OR text:"machine learning") AND (language:en OR language:es) NOT text:"cryptocurrency"
```

## Field-Specific Searches

### Text Fields
```bash
# Title search
aql=title:"Breaking News"

# Body search
aql=body:"artificial intelligence"

# Combined text search (title and body)
aql=text:"machine learning"

# Search across original and translated content
aql=(text:"money laundering") OR (translations.en.body:"money laundering")
```

### Entity Searches (Using Official Syntax)
```bash
# Entity by surface form (verified syntax)
aql=entities:{{surface_forms:"Apple Inc."}}

# Entity by surface form with element specification
aql=entities:{{surface_forms:"Biden" AND element:title}}

# Multiple entities with OR logic
aql=entities:{{surface_forms:"Biden"}} AND entities:{{surface_forms:"Washington"}}

# Entity with prominence threshold (if supported)
aql=entities:{{surface_forms:"Tesla" AND overall_prominence:>=0.65}}

# Entity with sentiment (Entity Level Sentiment Analysis)
aql=entities:{{surface_forms:"Apple" AND sentiment:positive}}

# Entity by type and element
aql=entities:{{surface_forms:"Amazon" AND element:title AND type:Organization}}
```

### Category and Industry Searches (Using Official Syntax)
```bash
# AYLIEN Smart Tagger categories
aql=categories:{{taxonomy:aylien AND id:"ay.tech"}}
aql=categories:{{taxonomy:aylien AND label:"Technology"}}

# Category with score threshold
aql=categories:{{taxonomy:aylien AND id:"ay.spec.adverse" AND score:[0.7 TO 0.9]}}

# Multiple categories with Boolean logic
aql=(categories:{{taxonomy:aylien AND label:"Cybersecurity"}}) OR (categories:{{taxonomy:aylien AND label:"Cyberterrorism"}})

# IPTC taxonomy
aql=categories:{{taxonomy:iptc AND id:"04000000" AND score:[0.8 TO *]}}
aql=categories:{{taxonomy:iptc AND label:"economy, business, and finance"}}

# IAB taxonomy
aql=categories:{{taxonomy:iab-qag AND label:"Human Resources"}}
aql=categories:{{taxonomy:iab-qag AND id:"IAB3-10"}}
```

### Source and Publisher Fields
```bash
# Publisher name
aql=source.name:"BBC"

# Domain search
aql=source.domain:"bbc.com"

# Country filtering
aql=source.locations.country:"US"
```

### Time Filtering
```bash
# Date range using date math
aql=published_at:[NOW-7DAYS TO NOW]

# Specific date range
aql=published_at:[2024-01-01T00:00:00Z TO 2024-01-31T23:59:59Z]

# Open-ended range
aql=published_at:[NOW-30DAYS TO *]
```

### Sentiment Analysis
```bash
# Document-level sentiment
aql=sentiment.body.polarity:positive
aql=sentiment.title.polarity:negative

# Entity-level sentiment (ELSA)
aql=entities:{{surface_forms:"Apple" AND sentiment:positive}}
```

## Range Queries

### Numeric Ranges
```bash
# Category confidence score range
aql=categories:{{score:[0.8 TO 1.0]}}

# Open-ended ranges
aql=categories:{{score:[0.7 TO *]}}
```

### Date Ranges
```bash
# Last 24 hours
aql=published_at:[NOW-1DAY TO NOW]

# Specific period
aql=published_at:[2024-01-01T00:00:00Z TO 2024-01-15T23:59:59Z]

# Open-ended range
aql=published_at:[2024-01-01T00:00:00Z TO *]
```

## Complex Query Examples

### Brand Monitoring with Entity-Level Sentiment
```bash
# Monitor brand mentions with entity-level sentiment
aql=entities:{{surface_forms:"YourBrand" AND sentiment:negative}} AND published_at:[NOW-1DAY TO NOW]
```

### Competitive Analysis
```bash
# Compare competitors in technology category
aql=(entities:{{surface_forms:"Apple"}} OR entities:{{surface_forms:"Samsung"}}) AND categories:{{taxonomy:aylien AND label:"Technology"}} AND language:en
```

### Crisis Detection
```bash
# High-impact negative coverage with multiple conditions
aql=entities:{{surface_forms:"YourCompany"}} AND sentiment.body.polarity:negative AND published_at:[NOW-6HOURS TO NOW]
```

### Topic Research with Multiple Taxonomies
```bash
# Research emerging tech across different taxonomies
aql=(text:"quantum computing" OR text:"quantum technology") AND (categories:{{taxonomy:aylien AND label:"Technology"}} OR categories:{{taxonomy:iptc AND label:"science and technology"}}) AND language:en
```

### Multilingual Content Search
```bash
# Search across original and translated content
aql=(text:"artificial intelligence") OR (translations.en.body:"artificial intelligence")
```

## Authentication and HTTP Methods

### GET Request with AQL
```bash
curl -X GET 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'aql=text:"artificial intelligence" AND language:en' \
  -d 'per_page=10'
```

### POST Request for Complex AQL (Recommended)
```bash
curl -X POST 'https://api.aylien.com/v6/news/stories' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'aql=(entities:{{surface_forms:"Apple"}} OR entities:{{surface_forms:"Microsoft"}}) AND categories:{{taxonomy:aylien AND label:"Technology"}} AND sentiment.body.polarity:positive' \
  -d 'per_page=50'
```

## Special Characters and Escaping

### Reserved Characters
Characters requiring escaping in Lucene syntax: `+ - = && || > < ! ( ) { } [ ] ^ " ~ * ? : \ /`

```bash
# Escape special characters with backslash
aql=text:"Apple Inc\."
aql=text:"C\+\+"
aql=title:"What\?"
```

### Phrase Searches
```bash
# Exact phrase matching
aql=text:"artificial intelligence"
aql=entities:{{surface_forms:"Elon Musk"}}
```

## Performance Optimization

### Query Efficiency Tips

**Use Specific Fields:**
```bash
# Good: Target specific field when appropriate
aql=title:"breaking news"

# Consider: Broader text search when needed
aql=text:"breaking news"
```

**Most Restrictive Filters First:**
```bash
# Good: Time bounds first for better performance
aql=published_at:[NOW-1DAY TO NOW] AND language:en AND text:"AI"

# Less efficient: Broad searches first
aql=text:"AI" AND published_at:[NOW-1DAY TO NOW] AND language:en
```

**Always Include Time Bounds:**
```bash
# Always include reasonable time bounds
aql=text:"technology" AND published_at:[NOW-30DAYS TO NOW]
```

### Query Complexity Guidelines

- Use parentheses for complex Boolean logic organization
- Combine related conditions efficiently
- Use POST method for complex queries to avoid URL length limits
- Consider using flat parameters for simple queries

## Implementation Examples

### Python AQL Query Builder
```python
import requests
from datetime import datetime, timedelta

class QuantexaAQLBuilder:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.conditions = []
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
    
    def text(self, value, field="text"):
        """Add text search condition  """
        self.conditions.append(f'{field}:"{value}"')
        return self
    
    def entity(self, surface_form, element=None, sentiment=None, entity_type=None):
        """Add entity search using official syntax"""
        parts = [f'surface_forms:"{surface_form}"']
        
        if element:
            parts.append(f'element:{element}')
        if sentiment:
            parts.append(f'sentiment:{sentiment}')
        if entity_type:
            parts.append(f'type:{entity_type}')
            
        condition = f'entities:{{{{{" AND ".join(parts)}}}}}'
        self.conditions.append(condition)
        return self
    
    def category(self, taxonomy, identifier, score_min=None, score_max=None):
        """Add category search using official syntax"""
        parts = [f'taxonomy:{taxonomy}']
        
        # Handle both ID and label
        if identifier.startswith('ay.') or identifier.startswith('IAB') or identifier.isdigit():
            parts.append(f'id:"{identifier}"')
        else:
            parts.append(f'label:"{identifier}"')
            
        if score_min and score_max:
            parts.append(f'score:[{score_min} TO {score_max}]')
        elif score_min:
            parts.append(f'score:[{score_min} TO *]')
            
        condition = f'categories:{{{{{" AND ".join(parts)}}}}}'
        self.conditions.append(condition)
        return self
    
    def sentiment(self, polarity, field="body"):
        """Add sentiment condition"""
        self.conditions.append(f'sentiment.{field}.polarity:{polarity}')
        return self
    
    def time_range(self, range_expr):
        """Add time range condition"""
        self.conditions.append(f'published_at:[{range_expr}]')
        return self
    
    def language(self, lang):
        """Add language condition"""
        self.conditions.append(f'language:{lang}')
        return self
    
    def build(self):
        """Build final AQL query"""
        if not self.conditions:
            return ""
        return ' AND '.join(f'({condition})' for condition in self.conditions)
    
    def search(self, endpoint="stories", per_page=10):
        """Execute search with built AQL query"""
        self.ensure_auth()
        
        aql_query = self.build()
        if not aql_query:
            raise ValueError("No query conditions specified")
        
        headers = {
            'Authorization': f'Bearer {self.access_token}',
            'AppId': self.app_id,
            'Content-Type': 'application/x-www-form-urlencoded'
        }
        
        data = {
            'aql': aql_query,
            'per_page': per_page
        }
        
        response = requests.post(
            f'{self.base_url}/{endpoint}',
            headers=headers,
            data=data
        )
        
        if response.status_code == 200:
            return response.json()
        else:
            response.raise_for_status()

# Usage Examples
builder = QuantexaAQLBuilder('username', 'password', 'app_id')

# Simple entity and category search
result1 = (builder
    .entity("Apple Inc.", element="title", sentiment="positive")
    .category("aylien", "Technology", score_min=0.8)
    .time_range("NOW-7DAYS TO NOW")
    .search())

# Reset for new query
builder = QuantexaAQLBuilder('username', 'password', 'app_id')

# Complex competitive analysis
result2 = (builder
    .text("artificial intelligence")
    .category("aylien", "ay.tech", score_min=0.7)
    .language("en")
    .time_range("NOW-30DAYS TO NOW")
    .search())

print(f"Generated AQL: {builder.build()}")
```

### JavaScript AQL Implementation
```javascript
class QuantexaAQL {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.conditions = [];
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
    
    static create(username, password, appId) {
        return new QuantexaAQL(username, password, appId);
    }
    
    text(value, field = "text") {
        this.conditions.push(`${field}:"${value}"`);
        return this;
    }
    
    entity(surfaceForm, options = {}) {
        const parts = [`surface_forms:"${surfaceForm}"`];
        
        if (options.element) parts.push(`element:${options.element}`);
        if (options.sentiment) parts.push(`sentiment:${options.sentiment}`);
        if (options.type) parts.push(`type:${options.type}`);
        
        const condition = `entities:{{${parts.join(' AND ')}}}`;
        this.conditions.push(condition);
        return this;
    }
    
    category(taxonomy, identifier, scoreMin = null) {
        const parts = [`taxonomy:${taxonomy}`];
        
        if (identifier.startsWith('ay.') || identifier.startsWith('IAB') || /^\d+$/.test(identifier)) {
            parts.push(`id:"${identifier}"`);
        } else {
            parts.push(`label:"${identifier}"`);
        }
        
        if (scoreMin) {
            parts.push(`score:[${scoreMin} TO *]`);
        }
        
        const condition = `categories:{{${parts.join(' AND ')}}}`;
        this.conditions.push(condition);
        return this;
    }
    
    timeRange(range) {
        this.conditions.push(`published_at:[${range}]`);
        return this;
    }
    
    language(lang) {
        this.conditions.push(`language:${lang}`);
        return this;
    }
    
    build() {
        if (this.conditions.length === 0) return "";
        return this.conditions.map(c => `(${c})`).join(' AND ');
    }
    
    async search(endpoint = "stories", perPage = 10) {
        await this.ensureAuth();
        
        const aqlQuery = this.build();
        if (!aqlQuery) {
            throw new Error("No query conditions specified");
        }
        
        const headers = {
            'Authorization': `Bearer ${this.accessToken}`,
            'AppId': this.appId,
            'Content-Type': 'application/x-www-form-urlencoded'
        };
        
        const formData = new URLSearchParams({
            'aql': aqlQuery,
            'per_page': perPage
        });
        
        const response = await fetch(`${this.baseURL}/${endpoint}`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        return response.json();
    }
}

// Usage Examples
const aql1 = QuantexaAQL.create('username', 'password', 'app_id')
    .entity("Tesla", { sentiment: "positive", element: "title" })
    .category("aylien", "Technology", 0.8)
    .timeRange("NOW-7DAYS TO NOW");

const result1 = await aql1.search();
console.log('Generated AQL:', aql1.build());

// New query
const aql2 = QuantexaAQL.create('username', 'password', 'app_id')
    .text("machine learning")
    .language("en")
    .timeRange("NOW-3DAYS TO NOW");

const result2 = await aql2.search();
```

## Error Handling

### Common AQL Errors
```json
{
  "errors": [
    {
      "code": "KB422",
      "detail": "Invalid AQL syntax: unbalanced parentheses in query",
      "id": "aql_syntax_error",
      "links": {
        "about": "https://docs.aylien.com/newsapi/v6/parameters",
        "docs": "https://docs.aylien.com/newsapi/v6/"
      },
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

### Syntax Validation Checklist
- [ ] Verify balanced parentheses and braces
- [ ] Check field name spelling
- [ ] Ensure proper escaping of special characters
- [ ] Validate date format in range queries
- [ ] Confirm entity syntax uses `entities:{{}}` format
- [ ] Verify category syntax uses `categories:{{}}` format
- [ ] Test Boolean operator precedence

### Debugging Tips
```python
def validate_aql_syntax(aql_query):
    """Basic AQL syntax validation"""
    issues = []
    
    # Check balanced parentheses
    if aql_query.count('(') != aql_query.count(')'):
        issues.append("Unbalanced parentheses")
    
    # Check balanced braces
    if aql_query.count('{') != aql_query.count('}'):
        issues.append("Unbalanced braces")
    
    # Check for required syntax patterns
    if 'entities:' in aql_query and not 'entities:{{' in aql_query:
        issues.append("Entity syntax should use entities:{{}} format")
    
    if 'categories:' in aql_query and not 'categories:{{' in aql_query:
        issues.append("Category syntax should use categories:{{}} format")
    
    return issues

# Usage
query = 'entities:{{surface_forms:"Apple"}} AND categories:{{taxonomy:aylien}}'
issues = validate_aql_syntax(query)
if issues:
    print("Syntax issues found:", issues)
```

## Migration from Flat Parameters

### Simple Conversion
```bash
# Flat parameters
text=AI&language=en&published_at=[NOW-1DAY TO NOW]

# AQL equivalent
aql=text:"AI" AND language:en AND published_at:[NOW-1DAY TO NOW]
```

### Complex Entity Migration
```bash
# Old V2/V3 entity syntax (deprecated)
entities.title.text=Apple&entities.body.text=Tesla

# New AQL entity syntax (current)
aql=entities:{{surface_forms:"Apple" AND element:title}} OR entities:{{surface_forms:"Tesla" AND element:body}}
```

### Category Migration
```bash
# Flat category parameter
categories={{taxonomy:aylien AND id:ay.tech AND score:>=0.8}}

# AQL category syntax (recommended for complex queries)
aql=categories:{{taxonomy:aylien AND id:"ay.tech" AND score:[0.8 TO *]}}
```

## Best Practices

### When to Use AQL
- **Complex Boolean Logic**: OR operations, nested conditions
- **Multi-field Entity Searches**: Combining surface forms, sentiment, prominence
- **Category Combinations**: Multiple taxonomies or score ranges
- **Multilingual Queries**: Searching across original and translated content

### When to Use Flat Parameters
- **Simple Queries**: Single field searches with AND logic only
- **Quick Testing**: Rapid prototyping and debugging
- **URL Compatibility**: When query needs to be shared as URL

### Performance Optimization
- Use time bounds in all queries
- Combine most restrictive conditions first
- Use POST method for complex AQL queries
- Test query performance with different field orders

## Next Steps

- **Entity Intelligence**: Master entity-specific searches → [Document 7](07-entity-recognition-intelligence.md)
- **Categories & Classification**: Understand taxonomy systems → [Document 8](08-categories-classification.md)
- **Time Analysis**: Implement temporal analysis workflows → [Document 9](09-time-based-analysis.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*