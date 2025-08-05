# Quantexa News API v6.1.0: Entity Recognition & Intelligence

## Overview

Quantexa's entity recognition system (powered by AYLIEN technology) identifies and extracts people, organizations, locations, and other entities from news content. The system uses a knowledge base of **5.6 million entities** trained on Wikidata for disambiguation and enrichment.

**Key Capabilities:**
- Automatic entity extraction from text
- Disambiguation (distinguishing "Apple" the company from "Apple" the fruit)
- Prominence scoring (how important the entity is to the article)
- Entity-Level Sentiment Analysis (ELSA)
- Cross-language entity linking
- Surface form variations (recognizing "Apple Inc.", "Apple", "AAPL" as the same entity)

## Entity Model V3.1 (Current)

### Key Improvements from Legacy Models
- **Knowledge Base**: Trained on Wikidata (5.6M entities vs 1.6M in V2)
- **Entity Structure**: Single parent object with title/body child objects
- **Surface Form Consolidation**: Multiple variations grouped under one entity
- **Enhanced Features**: Prominence scoring and entity-level sentiment
- **Improved Search**: Advanced AQL entity queries with Boolean logic

### Entity Object Structure (Verified)
Based on the current V3.1 model, entities follow this structure:

```json
{
  "id": "Q312",
  "types": ["Organization", "Business"],
  "links": {
    "wikipedia": "https://en.wikipedia.org/wiki/Apple_Inc.",
    "wikidata": "https://www.wikidata.org/wiki/Q312"
  },
  "stock_tickers": ["AAPL"],
  "external_ids": {
    "duns": [{"id": "067082827"}]
  },
  "overall_prominence": 0.85,
  "overall_frequency": 3,
  "overall_sentiment": {
    "polarity": "positive",
    "confidence": 0.72
  },
  "body": {
    "sentiment": {
      "polarity": "positive",
      "confidence": 0.75
    },
    "surface_forms": [
      {
        "text": "Apple Inc.",
        "frequency": 2,
        "mentions": [
          {
            "index": {
              "start": 45,
              "end": 55
            },
            "sentiment": {
              "polarity": "positive",
              "confidence": 0.8
            }
          }
        ]
      }
    ]
  },
  "title": {
    "sentiment": {
      "polarity": "positive",
      "confidence": 0.68
    },
    "surface_forms": [
      {
        "text": "Apple",
        "frequency": 1,
        "mentions": [
          {
            "index": {
              "start": 0,
              "end": 5
            },
            "sentiment": {
              "polarity": "positive",
              "confidence": 0.85
            }
          }
        ]
      }
    ]
  }
}
```

### Key Fields Explained
- **`id`**: Wikidata identifier (e.g., "Q312" for Apple Inc.)
- **`types`**: Entity categories (Organization, Person, Location, etc.)
- **`overall_prominence`**: Importance score (0-1, higher = more important)
- **`overall_frequency`**: Total mentions across title and body
- **`overall_sentiment`**: Aggregate sentiment across all mentions
- **`surface_forms`**: Text variations as they appear in content
- **`mentions`**: Individual mention instances with sentiment and location

## Entity Types

### Primary Categories (Verified)
Based on official documentation:
- **Organization**: Companies, government agencies, NGOs
- **Person**: Individuals, public figures, executives  
- **Location**: Countries, cities, regions, venues
- **Business**: Commercial entities
- **Human**: Individual people (when no Wikipedia page exists)

### Type Hierarchy
Entity types follow a parent/child relationship structure extracted from Wikidata:

```
Organization
├── Business
├── Non-profit_organization
└── Government_agency

Person
├── Politician
├── Businessperson
└── Athlete
```

## Prominence Scoring

### Understanding Prominence
Prominence measures how central an entity is to the article's main topic. The algorithm considers multiple factors including:
- Position in the article
- Frequency of mentions
- Context and surrounding content

**Typical Score Ranges:**
- **0.9-1.0**: Primary subject of the article
- **0.7-0.8**: Important supporting entity
- **0.5-0.6**: Mentioned in context
- **0.3-0.4**: Brief mention
- **0.0-0.2**: Incidental reference

## Entity-Level Sentiment Analysis (ELSA)

### How ELSA Works
1. **Individual Predictions**: Sentiment calculated for each entity mention
2. **Confidence Averaging**: Average confidence scores calculated per polarity
3. **Overall Selection**: Highest confidence polarity selected as overall sentiment
4. **Tie-Breaking**: Positive > Negative > Neutral when scores are tied

### Sentiment Structure
```json
{
  "overall_sentiment": {
    "polarity": "positive",
    "confidence": 0.82
  },
  "body": {
    "sentiment": {
      "polarity": "positive", 
      "confidence": 0.75
    }
  },
  "title": {
    "sentiment": {
      "polarity": "neutral",
      "confidence": 0.65
    }
  }
}
```

## Entity Queries Using AQL (Verified Syntax)

### Basic Entity Searches
```bash
# Search by surface form
aql=entities:{{surface_forms:"Apple Inc."}}

# Search with element specification  
aql=entities:{{surface_forms:"Biden" AND element:title}}

# Search by entity ID (Wikidata)
aql=entities:{{id:"Q312"}}

# Search by entity type
aql=entities:{{surface_forms:"Square" AND type:"Organization"}}
```

### Advanced Entity Queries
```bash
# Entity with prominence threshold
aql=entities:{{surface_forms:"Tesla" AND overall_prominence:>=0.65}}

# Entity with sentiment
aql=entities:{{surface_forms:"Apple" AND sentiment:positive}}

# Multiple entities with Boolean logic
aql=entities:{{surface_forms:"Biden"}} AND entities:{{surface_forms:"Washington"}}

# Complex entity conditions
aql=entities:{{surface_forms:"Amazon" AND element:title AND type:Organization AND overall_prominence:>=0.65}}
```

### Entity Sentiment Queries
```bash
# Negative sentiment toward specific entity
aql=entities:{{surface_forms:"Facebook" AND sentiment:negative}}

# Positive coverage of technology companies
aql=entities:{{type:"Organization" AND sentiment:positive}} AND categories:{{taxonomy:aylien AND label:"Technology"}}
```

## Autocomplete Endpoints

### Entity Name Discovery
**Endpoint:** `/v2/autocomplete/suggestions/entity-names`

```bash
curl -X GET 'https://api.aylien.com/v2/autocomplete/suggestions/entity-names' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'term=apple' \
  -d 'limit=10'
```

**Response Format:**
```json
{
  "suggestions": [
    {
      "id": "Q312",
      "text": "Apple Inc.",
      "type": "Organization", 
      "type_id": "Q43229",
      "links": {
        "wikipedia": "https://en.wikipedia.org/wiki/Apple_Inc."
      }
    },
    {
      "id": "Q89", 
      "text": "Apple",
      "type": "Food",
      "type_id": "Q2095",
      "links": {
        "wikipedia": "https://en.wikipedia.org/wiki/Apple"
      }
    }
  ]
}
```

### Entity Type Discovery
**Endpoint:** `/v2/autocomplete/suggestions/entity-types`

```bash
curl -X GET 'https://api.aylien.com/v2/autocomplete/suggestions/entity-types' \
  -H 'Authorization: Bearer your_access_token' \
  -H 'AppId: your_application_id' \
  -G \
  -d 'term=organization' \
  -d 'limit=5'
```

## Implementation Examples

### Python Entity Analysis with OAuth
```python
import requests
from datetime import datetime, timedelta

class QuantexaEntityAnalyzer:
    def __init__(self, username, password, app_id):
        self.username = username
        self.password = password
        self.app_id = app_id
        self.base_url = 'https://api.aylien.com/v6/news'
        self.autocomplete_url = 'https://api.aylien.com/v2/autocomplete/suggestions'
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
            'AppId': self.app_id
        }
    
    def find_entity_suggestions(self, term, limit=10):
        """Find entity suggestions for disambiguation"""
        headers = self.get_headers()
        response = requests.get(
            f'{self.autocomplete_url}/entity-names',
            headers=headers,
            params={'term': term, 'limit': limit}
        )
        return response.json() if response.status_code == 200 else None
    
    def get_entity_coverage(self, entity_id, days=30):  
        """Get coverage volume for specific entity by Wikidata ID"""
        headers = self.get_headers()
        aql = f'entities:{{id:"{entity_id}"}} AND published_at:[NOW-{days}DAYS TO NOW]'
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
            data={'aql': aql, 'per_page': 1}
        )
        return response.json() if response.status_code == 200 else None
    
    def analyze_entity_sentiment(self, surface_form, prominence_threshold=0.6, days=7):
        """Analyze sentiment toward specific entity"""
        headers = self.get_headers()
        aql = f'entities:{{surface_forms:"{surface_form}" AND overall_prominence:>={prominence_threshold}}} AND published_at:[NOW-{days}DAYS TO NOW]'
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
            data={'aql': aql, 'per_page': 100}
        )
        
        if response.status_code != 200:
            return None
            
        stories = response.json()['stories']
        sentiment_counts = {'positive': 0, 'negative': 0, 'neutral': 0}
        
        for story in stories:
            for entity in story.get('entities', []):
                # Check if this entity matches our search
                for surface_form_obj in entity.get('body', {}).get('surface_forms', []):
                    if surface_form_obj.get('text', '').lower() == surface_form.lower():
                        sentiment = entity.get('overall_sentiment', {}).get('polarity', 'neutral')
                        sentiment_counts[sentiment] += 1
        
        return sentiment_counts
    
    def find_co_mentioned_entities(self, primary_entity, prominence_threshold=0.5, limit=20):
        """Find entities frequently mentioned with primary entity"""
        headers = self.get_headers() 
        aql = f'entities:{{surface_forms:"{primary_entity}" AND overall_prominence:>={prominence_threshold}}} AND published_at:[NOW-30DAYS TO NOW]'
        
        response = requests.post(
            f'{self.base_url}/stories',
            headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
            data={'aql': aql, 'per_page': 100}
        )
        
        if response.status_code != 200:
            return []
            
        stories = response.json()['stories']
        co_entities = {}
        
        for story in stories:
            for entity in story.get('entities', []):
                entity_id = entity.get('id')
                if entity_id and entity_id != primary_entity:
                    # Get primary surface form
                    surface_forms = entity.get('body', {}).get('surface_forms', [])
                    if surface_forms:
                        entity_text = surface_forms[0].get('text', '')
                        co_entities[entity_text] = co_entities.get(entity_text, 0) + 1
        
        return sorted(co_entities.items(), key=lambda x: x[1], reverse=True)[:limit]

# Usage Examples
analyzer = QuantexaEntityAnalyzer('username', 'password', 'app_id')

# Find entity suggestions
suggestions = analyzer.find_entity_suggestions('apple')
print("Entity suggestions:", suggestions)

# Analyze sentiment
sentiment_stats = analyzer.analyze_entity_sentiment('Tesla', prominence_threshold=0.7)
print("Sentiment analysis:", sentiment_stats)

# Find co-mentioned entities
co_entities = analyzer.find_co_mentioned_entities('Apple Inc.', limit=10)
print("Co-mentioned entities:", co_entities)
```

### JavaScript Entity Search
```javascript
class QuantexaEntitySearch {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.autocompleteURL = 'https://api.aylien.com/v2/autocomplete/suggestions';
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
            'AppId': this.appId
        };
    }
    
    async findEntitySuggestions(term, limit = 10) {
        const headers = await this.getHeaders();
        const url = new URL(`${this.autocompleteURL}/entity-names`);
        url.searchParams.append('term', term);
        url.searchParams.append('limit', limit);
        
        const response = await fetch(url, { headers });
        return response.ok ? await response.json() : null;
    }
    
    async getEntityMentions(surfaceForm, prominenceThreshold = 0.6, days = 7) {
        const headers = await this.getHeaders();
        const aql = `entities:{{surface_forms:"${surfaceForm}" AND overall_prominence:>=${prominenceThreshold}}} AND published_at:[NOW-${days}DAYS TO NOW]`;
        
        const response = await fetch(`${this.baseURL}/stories`, {
            method: 'POST',
            headers: {
                ...headers,
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            body: new URLSearchParams({
                aql: aql,
                per_page: 100
            })
        });
        
        return response.ok ? await response.json() : null;
    }
    
    async compareEntitySentiment(entityNames) {
        const results = {};
        
        for (const entityName of entityNames) {
            const aql = `entities:{{surface_forms:"${entityName}" AND overall_prominence:>=0.6}} AND published_at:[NOW-7DAYS TO NOW]`;
            
            const headers = await this.getHeaders();
            const response = await fetch(`${this.baseURL}/stories`, {
                method: 'POST',
                headers: {
                    ...headers,
                    'Content-Type': 'application/x-www-form-urlencoded'
                },
                body: new URLSearchParams({
                    aql: aql,
                    per_page: 50
                })
            });
            
            if (response.ok) {
                const data = await response.json();
                results[entityName] = this.calculateSentimentStats(data.stories, entityName);
            }
        }
        
        return results;
    }
    
    calculateSentimentStats(stories, entityName) {
        const stats = { positive: 0, negative: 0, neutral: 0, total: 0 };
        
        stories.forEach(story => {
            story.entities?.forEach(entity => {
                entity.body?.surface_forms?.forEach(sf => {
                    if (sf.text.toLowerCase() === entityName.toLowerCase()) {
                        const sentiment = entity.overall_sentiment?.polarity || 'neutral';
                        stats[sentiment]++;
                        stats.total++;
                    }
                });
            });
        });
        
        return stats;
    }
}

// Usage Examples
const entitySearch = new QuantexaEntitySearch('username', 'password', 'app_id');

// Find entity suggestions
const suggestions = await entitySearch.findEntitySuggestions('tesla');
console.log('Entity suggestions:', suggestions);

// Compare sentiment across entities
const sentimentComparison = await entitySearch.compareEntitySentiment(['Apple Inc.', 'Microsoft', 'Google']);
console.log('Sentiment comparison:', sentimentComparison);
```

## Best Practices

### Entity Query Optimization
1. **Use Prominence Thresholds**: Filter noise with `overall_prominence:>=0.6`
2. **Combine with Time Ranges**: Always include time bounds for better performance
3. **Use Entity IDs**: For exact matching across surface forms, use Wikidata IDs
4. **Entity Type Filtering**: Combine entity searches with type constraints

### Disambiguation Strategy  
1. **Always Use Autocomplete**: Verify entity IDs before queries to ensure correct disambiguation
2. **Check Entity Types**: Confirm you have the right entity (Apple company vs fruit)
3. **Multiple Surface Forms**: Consider all variations when building comprehensive searches
4. **Context Verification**: Use prominence scores to ensure relevant mentions

### Cross-Language Entity Tracking
- Entities are normalized across languages using Wikidata IDs
- Surface forms vary by language but link to same canonical entity
- Use canonical IDs for cross-language entity monitoring

## Common Use Cases

### Brand Monitoring with Entity Disambiguation
```python
def monitor_brand_with_disambiguation(brand_term):
    # Step 1: Find correct entity
    suggestions = analyzer.find_entity_suggestions(brand_term)
    if not suggestions or not suggestions.get('suggestions'):
        return None
    
    # Step 2: Select the organization entity (assuming brand monitoring)
    brand_entity = None
    for suggestion in suggestions['suggestions']:
        if 'Organization' in suggestion.get('type', ''):
            brand_entity = suggestion
            break
    
    if not brand_entity:
        return None
    
    # Step 3: Monitor with high prominence
    aql = f'entities:{{id:"{brand_entity["id"]}" AND overall_prominence:>=0.7}} AND published_at:[NOW-1DAY TO NOW]'
    
    headers = analyzer.get_headers()
    response = requests.post(
        f'{analyzer.base_url}/stories',
        headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
        data={'aql': aql, 'per_page': 100}
    )
    
    return response.json() if response.status_code == 200 else None
```

### Competitive Analysis with Entity-Level Sentiment
```python
def analyze_competitor_sentiment(competitors, days=30):
    results = {}
    
    for competitor in competitors:
        # Get entity suggestions first
        suggestions = analyzer.find_entity_suggestions(competitor)
        if not suggestions or not suggestions.get('suggestions'):
            continue
            
        # Find the organization entity
        org_entity = None
        for suggestion in suggestions['suggestions']:
            if 'Organization' in suggestion.get('type', ''):
                org_entity = suggestion
                break
        
        if not org_entity:
            continue
        
        # Analyze sentiment using entity ID
        aql = f'entities:{{id:"{org_entity["id"]}" AND overall_prominence:>=0.6}} AND published_at:[NOW-{days}DAYS TO NOW]'
        
        headers = analyzer.get_headers()
        response = requests.post(
            f'{analyzer.base_url}/stories',
            headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
            data={'aql': aql, 'per_page': 100}
        )
        
        if response.status_code == 200:
            stories = response.json()['stories']
            sentiment_stats = {'positive': 0, 'negative': 0, 'neutral': 0, 'total': len(stories)}
            
            for story in stories:
                for entity in story.get('entities', []):
                    if entity.get('id') == org_entity['id']:
                        sentiment = entity.get('overall_sentiment', {}).get('polarity', 'neutral')
                        sentiment_stats[sentiment] += 1
            
            results[competitor] = sentiment_stats
    
    return results
```

### Entity Co-occurrence Analysis
```python
def find_entity_relationships(primary_entity_id, days=30, min_co_occurrences=5):
    """Find entities that frequently co-occur with the primary entity"""
    
    # Search for stories mentioning the primary entity
    aql = f'entities:{{id:"{primary_entity_id}" AND overall_prominence:>=0.5}} AND published_at:[NOW-{days}DAYS TO NOW]'
    
    headers = analyzer.get_headers()
    response = requests.post(
        f'{analyzer.base_url}/stories',
        headers=dict(headers, **{'Content-Type': 'application/x-www-form-urlencoded'}),
        data={'aql': aql, 'per_page': 100}
    )
    
    if response.status_code != 200:
        return []
    
    stories = response.json()['stories']
    co_entity_counts = {}
    
    for story in stories:
        story_entities = set()
        for entity in story.get('entities', []):
            entity_id = entity.get('id')
            if entity_id and entity_id != primary_entity_id:
                # Only count high-prominence entities
                if entity.get('overall_prominence', 0) >= 0.5:
                    story_entities.add(entity_id)
        
        # Count co-occurrences
        for entity_id in story_entities:
            co_entity_counts[entity_id] = co_entity_counts.get(entity_id, 0) + 1
    
    # Filter by minimum co-occurrences and sort
    filtered_entities = {k: v for k, v in co_entity_counts.items() if v >= min_co_occurrences}
    return sorted(filtered_entities.items(), key=lambda x: x[1], reverse=True)
```

## Migration from Legacy Entity Models

### V2 to V3.1 Key Changes
1. **Knowledge Base**: DBPedia → Wikidata (1.6M → 5.6M entities)
2. **Structure**: Separate title/body objects → unified entity with child elements
3. **Surface Forms**: Multiple objects → consolidated under single entity
4. **New Features**: Prominence scoring, entity-level sentiment

### Query Migration Examples
```bash
# Legacy V2 Syntax (deprecated)
entities.title.links.dbpedia=http://dbpedia.org/resource/Apple_Inc.

# Current V3.1 AQL Syntax
aql=entities:{{id:"Q312" AND element:title}}
```

### Response Processing Migration
```python
# Legacy V2 Processing
def process_v2_entities(story):
    title_entities = story.get('entities', {}).get('title', [])
    body_entities = story.get('entities', {}).get('body', [])
    return title_entities + body_entities

# Current V3.1 Processing  
def process_v31_entities(story):
    entities = story.get('entities', [])
    processed = []
    for entity in entities:
        processed.append({
            'id': entity.get('id'),
            'surface_forms': [sf.get('text') for sf in entity.get('body', {}).get('surface_forms', [])],
            'prominence': entity.get('overall_prominence'),
            'sentiment': entity.get('overall_sentiment', {}).get('polarity')
        })
    return processed
```

## Next Steps

- **Categories & Classification**: Master taxonomy systems → [Document 8](08-categories-classification.md)
- **Time Analysis**: Implement temporal analysis workflows → [Document 9](09-time-based-analysis.md)
- **Advanced Analytics**: Multi-endpoint analytical workflows → [Document 10](10-advanced-analytics-endpoints.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*