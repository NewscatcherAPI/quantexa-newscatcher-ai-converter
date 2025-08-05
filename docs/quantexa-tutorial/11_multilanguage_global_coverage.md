# Quantexa News API v6.1.0: Multi-Language & Global Coverage

## Overview

Quantexa News API v6.1.0 (powered by AYLIEN technology) provides news content in 16 languages with automatic English translation, enabling global news monitoring and cross-language analysis. The platform aggregates content from publishers worldwide with multilingual NLP processing.

**Supported Languages (Verified):** English (en), German (de), French (fr), Italian (it), Spanish (es), Portuguese (pt), Russian (ru), Dutch (nl), Arabic (ar), Turkish (tr), Traditional Chinese (zh-tw), Simplified Chinese (zh-cn), Swedish (sv), Danish (da), Finnish (fi), Norwegian (no), Farsi (fa)

## Language Support Structure (Verified)

### Language Codes (From OpenAPI Spec)
```bash
# Major languages
language=en     # English
language=es     # Spanish  
language=fr     # French
language=de     # German
language=zh-cn  # Simplified Chinese
language=zh-tw  # Traditional Chinese
language=ar     # Arabic
language=ru     # Russian
language=no     # Norwegian
language=fa     # Farsi

# Multiple languages
language=en&language=es&language=fr
```

### Content Structure (Verified)
Each non-English article includes both original text and English translation:

```json
{
  "title": "Título Original en Español",
  "body": "Contenido original del artículo...",
  "language": "es",
  "translations": {
    "en": {
      "title": "Original Spanish Title",
      "body": "Original article content..."
    }
  }
}
```

## NLP Processing Features

### Core Capabilities
All languages receive the following processing:
- **Entity Recognition**: Cross-language entity extraction with Wikidata linking
- **Sentiment Analysis**: Document-level sentiment classification
- **Categorization**: Topic classification using multiple taxonomies
- **Keyword Extraction**: Automated keyword identification
- **Clustering**: Story grouping across languages

### Processing Approach
1. **Native English**: Processed directly with full NLP pipeline
2. **Non-English Languages**: Machine translated to English, then processed
3. **Entity Normalization**: Consistent Wikidata IDs across all languages

## Cross-Language Entity Linking (Verified)

### Entity Normalization
Entities are normalized across languages using Wikidata IDs:

```json
{
  "entities": [
    {
      "id": "Q312",
      "types": ["Organization"],
      "links": {
        "wikidata": "https://www.wikidata.org/wiki/Q312",
        "wikipedia": "https://en.wikipedia.org/wiki/Apple_Inc."
      },
      "body": {
        "surface_forms": [
          {
            "text": "Apple Inc."
          }
        ]
      },
      "overall_prominence": 0.85
    }
  ],
  "translations": {
    "en": {
      "body": "Translated content with entities preserved..."
    }
  }
}
```

### Cross-Language Queries (Using Correct Syntax)
```bash
# Find entity mentions across all languages using entity ID
aql=entities:{{id:"Q312"}}

# Language-specific entity search with correct syntax
aql=entities:{{surface_forms:"Apple Inc." AND element:body}} AND language:en

# Multilingual entity monitoring
aql=entities:{{id:"Q312"}} AND language:(en OR es OR fr)
```

## Implementation Examples

### Python Multilingual Analysis
```python
import requests
from datetime import datetime, timedelta

class QuantexaMultilingualAnalyzer:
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
    
    def monitor_global_brand(self, brand_entity_id, languages=['en', 'es', 'fr', 'de'], days=7):
        """Monitor brand across multiple languages using verified entity syntax"""
        results = {}
        
        for lang in languages:
            headers = self.get_headers()
            
            # Use verified entity syntax from Document 7
            aql = f'entities:{{id:"{brand_entity_id}"}} AND language:{lang}'
            
            response = requests.post(f'{self.base_url}/stories', 
                headers=headers,
                data={
                    'aql': aql,
                    'published_at': f'[NOW-{days}DAYS TO NOW]',
                    'per_page': 50
                }
            )
            
            if response.status_code == 200:
                data = response.json()
                results[lang] = {
                    'story_count': len(data['stories']),
                    'sentiment_distribution': self._analyze_sentiment(data['stories']),
                    'top_sources': self._get_top_sources(data['stories'])
                }
        
        return results
    
    def compare_regional_coverage(self, topic, regions):
        """Compare coverage across different regions/languages"""
        region_language_map = {
            'north_america': ['en'],
            'latin_america': ['es', 'pt'], 
            'europe': ['en', 'fr', 'de', 'it'],
            'asia': ['zh-cn', 'zh-tw'],
            'middle_east': ['ar', 'fa']
        }
        
        results = {}
        for region, languages in region_language_map.items():
            if region not in regions:
                continue
            
            headers = self.get_headers()
            
            # Use verified syntax for multilingual search from official docs
            aql = f'(text:"{topic}") OR (translations.en.body:"{topic}")'
            lang_filter = '&'.join([f'language={lang}' for lang in languages])
            
            response = requests.post(f'{self.base_url}/time_series',
                headers=headers,
                data={
                    'aql': aql,
                    'published_at': '[NOW-30DAYS TO NOW]',
                    'period': '+1DAY',
                    **{f'language': lang for lang in languages}
                }
            )
            
            if response.status_code == 200:
                data = response.json()
                total_volume = sum(point['count'] for point in data['time_series'])
                results[region] = {
                    'languages': languages,
                    'total_volume': total_volume,
                    'daily_average': total_volume / 30
                }
        
        return results
    
    def _analyze_sentiment(self, stories):
        """Analyze sentiment distribution"""
        sentiment_counts = {'positive': 0, 'negative': 0, 'neutral': 0}
        
        for story in stories:
            polarity = story.get('sentiment', {}).get('body', {}).get('polarity', 'neutral')
            sentiment_counts[polarity] += 1
        
        return sentiment_counts
    
    def _get_top_sources(self, stories):
        """Get top sources by frequency"""
        source_counts = {}
        for story in stories:
            source_name = story.get('source', {}).get('name', 'Unknown')
            source_counts[source_name] = source_counts.get(source_name, 0) + 1
        
        return sorted(source_counts.items(), key=lambda x: x[1], reverse=True)[:5]

# Usage
analyzer = QuantexaMultilingualAnalyzer('username', 'password', 'app_id')
brand_analysis = analyzer.monitor_global_brand('Q312', ['en', 'es', 'fr'])  # Apple Inc.
regional_comparison = analyzer.compare_regional_coverage('artificial intelligence', ['north_america', 'europe'])
```

### JavaScript Cross-Language Search
```javascript
class QuantexaCrossLanguageSearch {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.authURL = 'https://api.aylien.com/v1/oauth/token';
        this.accessToken = null;
        this.tokenExpires = null;
        this.languageGroups = {
            european: ['en', 'fr', 'de', 'es', 'it', 'pt', 'nl', 'sv', 'da', 'fi', 'no'],
            asian: ['zh-cn', 'zh-tw'],
            middle_eastern: ['ar', 'fa', 'tr'],
            slavic: ['ru']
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
    
    async searchByLanguageGroup(query, languageGroup, days = 7) {
        const languages = this.languageGroups[languageGroup];
        if (!languages) {
            throw new Error(`Unknown language group: ${languageGroup}`);
        }
        
        const headers = await this.getHeaders();
        
        // Use verified AQL syntax for multilingual search
        const aql = `(text:"${query}") OR (translations.en.body:"${query}")`;
        
        const formData = new URLSearchParams({
            aql: aql,
            published_at: `[NOW-${days}DAYS TO NOW]`,
            per_page: '100'
        });
        
        // Add language filters
        languages.forEach(lang => {
            formData.append('language', lang);
        });
        
        const response = await fetch(`${this.baseURL}/stories`, {
            method: 'POST',
            headers,
            body: formData
        });
        
        return response.ok ? await response.json() : null;
    }
    
    async detectGlobalTrends(entityId, days = 30) {
        const results = {};
        
        // Search across all major language groups
        for (const [group, languages] of Object.entries(this.languageGroups)) {
            const headers = await this.getHeaders();
            
            // Use verified entity syntax
            const aql = `entities:{{id:"${entityId}"}}`;
            
            const formData = new URLSearchParams({
                aql: aql,
                published_at: `[NOW-${days}DAYS TO NOW]`,
                period: '+1DAY'
            });
            
            // Add language filters
            languages.forEach(lang => {
                formData.append('language', lang);
            });
            
            const response = await fetch(`${this.baseURL}/time_series`, {
                method: 'POST',
                headers,
                body: formData
            });
            
            if (response.ok) {
                const data = await response.json();
                results[group] = {
                    languages: languages,
                    trend_data: data.time_series,
                    total_mentions: data.time_series.reduce((sum, point) => sum + point.count, 0)
                };
            }
        }
        
        return results;
    }
    
    async findLocalizedTopics(globalTopic, targetLanguage, days = 14) {
        const headers = await this.getHeaders();
        
        // Search for topic in target language
        const localFormData = new URLSearchParams({
            text: globalTopic,
            language: targetLanguage,
            published_at: `[NOW-${days}DAYS TO NOW]`,
            field: 'entities.surface_forms.text',
            per_page: '20'
        });
        
        const localResponse = await fetch(`${this.baseURL}/trends`, {
            method: 'POST',
            headers,
            body: localFormData
        });
        
        // Compare with English baseline
        const englishFormData = new URLSearchParams({
            text: globalTopic,
            language: 'en',
            published_at: `[NOW-${days}DAYS TO NOW]`,
            field: 'entities.surface_forms.text',
            per_page: '20'
        });
        
        const englishResponse = await fetch(`${this.baseURL}/trends`, {
            method: 'POST',
            headers,
            body: englishFormData
        });
        
        const [localData, englishData] = await Promise.all([
            localResponse.ok ? localResponse.json() : null,
            englishResponse.ok ? englishResponse.json() : null
        ]);
        
        return {
            target_language: targetLanguage,
            local_trends: localData?.trends || [],
            english_trends: englishData?.trends || [],
            unique_local_entities: this.findUniqueEntities(localData?.trends || [], englishData?.trends || [])
        };
    }
    
    findUniqueEntities(localTrends, englishTrends) {
        const englishEntities = new Set(englishTrends.map(trend => trend.value.toLowerCase()));
        return localTrends.filter(trend => !englishEntities.has(trend.value.toLowerCase()));
    }
}

// Usage
const analyzer = new QuantexaCrossLanguageSearch('username', 'password', 'app_id');
const europeanNews = await analyzer.searchByLanguageGroup('climate change', 'european');
const globalTrends = await analyzer.detectGlobalTrends('Q312');  // Apple Inc.
```

## Best Practices (Updated)

### Language Selection Strategy
```bash
# Always specify language to improve performance
language=en  # Better than no language filter

# Use multiple languages for regional analysis
language=es&language=pt  # Latin American coverage
language=zh-cn&language=zh-tw  # Chinese coverage
```

### Multilingual Search Patterns (Verified from Official Docs)
```bash
# Search original text only
text="money laundering"

# Search translated content only
translations.en.body="money laundering"

# Search both original and translated (verified AQL syntax)
aql=(text:"money laundering") OR (translations.en.body:"money laundering")
```

### Performance Optimization
- **Language-Specific Queries**: More efficient than multi-language searches
- **Entity-Based Filtering**: Use Wikidata IDs for cross-language entity tracking
- **Regional Batching**: Group similar language queries together
- **POST Method**: Use POST for complex multilingual queries

## Regional Content Strategies

### Geographic Language Mapping (Verified)
```python
def get_regional_languages(region):
    """Map regions to primary languages based on API support"""
    mappings = {
        'north_america': ['en'],
        'europe': ['en', 'fr', 'de', 'es', 'it'],
        'latin_america': ['es', 'pt'],
        'east_asia': ['zh-cn', 'zh-tw'],
        'middle_east': ['ar', 'fa', 'tr'],
        'nordic': ['sv', 'da', 'fi', 'no', 'en']
    }
    return mappings.get(region, ['en'])
```

### Cultural Context Considerations
- **Local vs Global Entities**: Different entities may trend in different regions
- **Translation Quality**: Machine translation optimized for speed while maintaining quality
- **Time Zone Considerations**: Peak publishing times vary by region
- **Source Authority**: Publisher rankings vary by geographic market

## Error Handling (V6.1.0 Compliant)

### Common Response Codes
| Code | Meaning | Action |
|------|---------|--------|
| **200** | Success | Process results |
| **400** | Bad Request | Check parameter syntax |
| **401** | Unauthorized | Refresh Bearer token |
| **403** | Forbidden | Check multilingual license |
| **422** | Unprocessable Entity | Validate language codes |
| **429** | Rate Limited | Implement backoff |

### Language Parameter Validation
```python
def validate_language_code(lang_code):
    """Validate language code against supported languages"""
    supported_languages = [
        'en', 'de', 'fr', 'it', 'es', 'pt', 'ar', 'da', 'fi', 
        'nl', 'ru', 'sv', 'tr', 'zh-tw', 'zh-cn', 'no', 'fa'
    ]
    return lang_code in supported_languages

def handle_multilingual_errors(response):
    """Handle multilingual-specific errors"""
    if response.status_code == 403:
        error_data = response.json()
        if 'multilingual' in error_data.get('errors', [{}])[0].get('detail', '').lower():
            raise PermissionError("Multilingual support requires upgraded license")
    elif response.status_code == 422:
        error_data = response.json()
        detail = error_data.get('errors', [{}])[0].get('detail', '')
        if 'language' in detail.lower():
            raise ValueError(f"Invalid language parameter: {detail}")
```

## Next Steps

- **Source Management**: Master publisher-based filtering → [Document 12](12-source-management-filtering.md)
- **Sentiment Analysis**: Leverage NLP sentiment capabilities → [Document 13](13-sentiment-analysis-nlp.md)
- **Integration Patterns**: Enterprise production best practices → [Document 14](14-integration-patterns-best-practices.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*