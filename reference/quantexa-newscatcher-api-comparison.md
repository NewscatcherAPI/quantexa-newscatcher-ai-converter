# Quantexa vs NewsCatcher API Comparison

## Core API Specifications

| Feature | Quantexa News API v6.1.0 | NewsCatcher News API v3 | Migration Notes |
|---------|---------------------------|-------------------------|-----------------|
| **Base URL** | `https://api.aylien.com/v6/news` | `https://v3-api.newscatcherapi.com/api/` | URL update required |
| **Authentication** | OAuth Bearer token + AppId header | API key in `x-api-token` header | Simpler auth model |
| **HTTP Methods** | GET, POST | GET, POST | Same support |
| **Response Format** | JSON, XML | JSON | JSON recommended |
| **Rate Limits** | 60/min, 3/sec + volume limits | Concurrent calls + monthly quotas (plan-dependent) | NewsCatcher higher concurrent limits |
| **Max Results/Request** | 100 | 1,000 | 10x higher limit |

## Authentication Comparison

### Quantexa v6.1.0

```python
headers = {
    "Authorization": "Bearer your_access_token",
    "AppId": "your_app_id",
    "Content-Type": "application/x-www-form-urlencoded"
}
```

### NewsCatcher v3

```python
headers = {
    "x-api-token": "your_api_key",
    "Content-Type": "application/json"
}
```

## Core Search Parameters

| Parameter Type | Quantexa v6.1.0 | NewsCatcher v3 | Conversion Notes |
|----------------|------------------|----------------|------------------|
| **Text Search** | `text="query"` | `q="query"` | Direct mapping |
| **Title Search** | `title="query"` | `search_in="title"` | Different approach |
| **Body Search** | `body="query"` | `search_in="content"` | Different field name |
| **Language** | `language=en` | `lang=en` | Minor parameter rename |
| **Multiple Languages** | `language=en&language=es` | `lang=["en","es"]` | Array format in POST |
| **Time Range** | `published_at=[NOW-7DAYS TO NOW]` | `from_="7 days ago"` | Different syntax |
| **Country Filter** | `source.locations.country=US` | `countries=["US"]` | Simplified parameter |
| **Source Filter** | `source.name=Reuters` | `sources=["reuters.com"]` | Domain-based vs name |

## Advanced Query Language

### Quantexa AQL vs NewsCatcher Advanced Querying

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Strategy |
|---------|------------------|----------------|-------------------|
| **Boolean AND** | `aql=text:"AI" AND language:en` | `q="AI", lang="en"` | Use q parameter + filters |
| **Boolean OR** | `aql=text:"AI" OR text:"ML"` | `q="AI OR ML"` | Direct OR support in q |
| **Boolean NOT** | `aql=text:"tech" NOT text:"crypto"` | `q="tech NOT crypto"` | Direct NOT support |
| **Complex Logic** | `aql=(A OR B) AND (C OR D)` | `q="(A OR B) AND (C OR D)"` | **Direct equivalent available** |
| **Exact Phrases** | `aql=title:"breaking news"` | `q="\"breaking news\""` (JSON) | **Must escape quotes in JSON** |
| **Wildcards** | Limited wildcard support | `q="invest*"` (investor, investing) | Better wildcard support |
| **Proximity Search** | Not available | `q="NEAR(\"climate\", \"change\", 15)"` | **NewsCatcher advantage** |
| **Field-Specific** | `aql=title:"news" AND body:"tech"` | `search_in="title_content"` | Less granular control |

## Exact Phrase Syntax - CRITICAL DIFFERENCE

### Quantexa AQL (Standard Lucene Syntax)

```bash
# ✅ CORRECT - Simple quotes in AQL parameter
aql=text:"climate change"
aql=title:"artificial intelligence"
aql=entities:{{surface_forms:"Apple Inc."}}
```

### NewsCatcher v3 (Context-Dependent)

**GET Requests (Simple quotes):**

```bash
# ✅ CORRECT - Simple quotes in URL parameter
q="climate change"
```

**POST Requests (JSON escaping required):**

```json
{
  "q": "\"climate change\"",
  "PER_entity_name": "\"Apple Inc.\""
}
```

**❌ WRONG - Don't mix syntaxes:**

```bash
# ❌ NewsCatcher without quotes (becomes: climate AND change)
q=climate change

# ❌ Quantexa with JSON escaping (unnecessary)
aql=text:\"climate change\"

# ❌ Wrong entity type usage
"PER_entity_name": "\"Apple Inc\""  # Apple Inc is a company, not a person
"ORG_entity_name": "\"Joe Biden\""  # Joe Biden is a person, not an organization
```

## Entity Recognition & NLP

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Feature Comparison |
|---------|------------------|----------------|--------------------|
| **Entity Search** | `entities:{{surface_forms:"Tesla"}}` | `ORG_entity_name="\"Tesla\""` | Different syntax, same functionality |
| **Entity Types** | Organizations, People, Locations | Organizations, People, Locations, Misc | Similar coverage |
| **Entity Prominence** | `overall_prominence:>=0.7` | No direct equivalent | Use NLP data filtering |
| **Entity Sentiment** | `entities:{{sentiment:negative}}` | No direct equivalent | Use content sentiment |
| **Knowledge Base** | 5.6M entities (Wikidata-linked) | NER with entity recognition | Different approaches |

### Entity Parameter Mapping

| Quantexa v6.1.0 | NewsCatcher v3 | Notes |
|------------------|----------------|-------|
| `entities:{{surface_forms:"Apple Inc."}}` | `"ORG_entity_name": "\"Apple Inc\""` | Organization entities with exact match |
| `entities:{{surface_forms:"Joe Biden"}}` | `"PER_entity_name": "\"Joe Biden\""` | Person entities - quotes needed for exact match |
| `entities:{{surface_forms:"New York"}}` | `"LOC_entity_name": "\"New York\""` | Location entities - quotes needed for exact match |
| `entities:{{surface_forms:"iPhone"}}` | `"MISC_entity_name": "\"iPhone\""` | Product/miscellaneous entities |
| `entities:{{type:"Organization"}}` | `"ORG_entity_name": "*"` | Type-based filtering |

**Entity Type Guidelines:**

- **Organizations**: Companies, institutions, government agencies (Apple Inc., Microsoft, FBI)
- **People**: Individual persons (Tim Cook, Elon Musk, Joe Biden)
- **Locations**: Geographic places (New York, California, United Kingdom)
- **Miscellaneous**: Products, events, nationalities (iPhone, Olympics, American)

**⚠️ CRITICAL: NER Entity Fields Use Advanced Query Syntax**

NewsCatcher's entity fields (`ORG_entity_name`, `PER_entity_name`, `LOC_entity_name`, `MISC_entity_name`) follow the same advanced query syntax as the `q` parameter:

```json
// ❌ WRONG - Treated as AND operator
{
  "ORG_entity_name": "Tesla Motors"  // Becomes: Tesla AND Motors
}

// ✅ CORRECT - Exact match with escaping
{
  "ORG_entity_name": "\"Tesla Motors\""  // Searches for exact phrase "Tesla Motors"
}

// ✅ CORRECT - Multiple entities with Boolean logic
{
  "ORG_entity_name": "\"Apple Inc\" OR \"Microsoft Corporation\"",
  "PER_entity_name": "\"Tim Cook\" AND \"Satya Nadella\""
}
```

## Sentiment Analysis

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Notes |
|---------|------------------|----------------|-----------------|
| **Document Sentiment** | `sentiment.body.polarity:positive` | `content_sentiment_min=0.1` | Discrete → Range values |
| **Title Sentiment** | `sentiment.title.polarity:negative` | `title_sentiment_max=-0.1` | Same concept, different syntax |
| **Sentiment Range** | positive/neutral/negative | -1.0 to 1.0 (continuous) | More granular control |
| **Entity Sentiment** | Entity-Level Sentiment Analysis (ELSA) | Not directly available | Major feature gap |
| **Confidence Scores** | `sentiment.body.score:[0.8 TO 1.0]` | Built into NLP data | Different access method |

### Sentiment Conversion Guide

| Quantexa Discrete | NewsCatcher Range | Conversion |
|-------------------|-------------------|------------|
| `positive` | `content_sentiment_min=0.1` | Positive values |
| `negative` | `content_sentiment_max=-0.1` | Negative values |
| `neutral` | `content_sentiment_min=-0.1, content_sentiment_max=0.1` | Near-zero range |

## Time and Date Handling

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Conversion |
|---------|------------------|----------------|------------|
| **Relative Time** | `[NOW-7DAYS TO NOW]` | `from_="7 days ago"` | Natural language |
| **Absolute Time** | `[2024-01-01T00:00:00Z TO NOW]` | `from_="2024-01-01"` | ISO date format |
| **Time Ranges** | `[NOW-7DAYS TO NOW-1DAY]` | `from_="7 days ago", to="1 day ago"` | Separate parameters |
| **Time Series** | `/time_series` endpoint | No direct equivalent | Client-side aggregation |

## Categories and Classification

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Strategy |
|---------|------------------|----------------|-------------------|
| **AYLIEN Taxonomy** | `categories:{{taxonomy:aylien AND id:"ay.tech"}}` | `theme="Tech"` | Map to themes |
| **IPTC Categories** | `categories:{{taxonomy:iptc AND id:"04000000"}}` | `iptc_tags=["04000000"]` | Direct mapping available |
| **IAB Categories** | `categories:{{taxonomy:iab-qag AND id:"IAB1"}}` | `iab_tags=["IAB1"]` | Direct mapping available |
| **Confidence Scores** | `categories:{{score:>=0.8}}` | Built into NLP data | Access via NLP response |
| **Multi-taxonomy** | Multiple taxonomy support | Limited to IPTC/IAB + themes | Reduced flexibility |

## Source and Publisher Management

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Conversion Notes |
|---------|------------------|----------------|-----------------|
| **Source Name** | `source.name="Reuters"` | `sources=["reuters.com"]` | Domain-based approach |
| **Source Domain** | `source.domain="bbc.com"` | `sources=["bbc.com"]` | Direct mapping |
| **Source Country** | `source.locations.country=US` | `countries=["US"]` | Publisher location |
| **Source Authority** | `source.rankings.alexa.rank:[1 TO 1000]` | `from_rank=1, to_rank=1000` | SEO ranking available |
| **Source Discovery** | `/trends` endpoint | `/sources` endpoint | Different approach |

## Pagination and Data Retrieval

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Notes |
|---------|------------------|----------------|-----------------|
| **Pagination** | Cursor-based (`cursor`, `next_page_cursor`) | Page-based (`page`, `page_size`) | Different pagination model |
| **Results Per Page** | `per_page` (max 100) | `page_size` (max 1,000) | 10x higher limit |
| **Field Selection** | `return` parameter | All fields returned | No field selection |
| **Response Size** | Configurable | Full response | Larger responses |

## Language and Translation

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Notes |
|---------|------------------|----------------|-----------------|
| **Language Support** | 16 languages | 54+ languages | Much broader support |
| **Translation** | Automatic English translation | Automatic English translation with NLP on translated text; supports search in translated content | Similar capability |
| **Language Detection** | Automatic | Automatic | Same functionality |
| **Multilingual Search** | Cross-language entity linking | English translation search | Different approach |

## Advanced Analytics Endpoints

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Migration Strategy |
|---------|------------------|----------------|--------------------|
| **Time Series** | `/time_series` endpoint | No direct equivalent | Use search + client aggregation |
| **Clusters** | `/clusters` endpoint | `clustering_enabled=true` | Dynamic per-page clustering (clustering_enabled + optional threshold) |
| **Trends** | `/trends` endpoint | `/aggregation` endpoint | Similar functionality |
| **Histograms** | `/histograms` endpoint | No direct equivalent | Client-side analysis |

## NLP and AI Features

| Feature | Quantexa v6.1.0 | NewsCatcher v3 | Feature Comparison |
|---------|------------------|----------------|--------------------|
| **Article Summarization** | Not available | Available in NLP plans | NewsCatcher advantage |
| **Theme Classification** | Category-based | Built-in themes | Different approach |
| **Named Entity Recognition** | Advanced (5.6M entities) | Standard NER | Quantexa more comprehensive |
| **Entity-Level Sentiment** | ELSA (major feature) | Not available | Quantexa advantage |
| **Content Clustering** | Available | Available | Similar functionality |
| **Duplicate Detection** | Available | Available | Similar functionality |

## Migration Complexity Assessment

### ✅ **Direct Migration (Low Complexity)**

- Basic text search
- Language filtering
- Country filtering
- Time range filtering
- Boolean queries (AND, OR, NOT)
- Complex nested Boolean logic

### ⚠️ **Moderate Migration (Medium Complexity)**

- Entity recognition (different syntax)
- Sentiment analysis (discrete → range)
- Source filtering (name → domain)
- Category mapping (taxonomy → themes/tags)
- **Exact phrase escaping (JSON formatting)**

### 🔴 **Complex Migration (High Complexity)**

- Entity-Level Sentiment Analysis → No direct equivalent
- Entity prominence scoring → Custom filtering
- Time series analysis → Client-side implementation
- Multi-taxonomy categories → Limited options
- Field-specific Boolean logic → Combined search approach

## Feature Gaps and Workarounds

### Features Not Available in NewsCatcher

1. **Entity-Level Sentiment Analysis (ELSA)**: Major Quantexa differentiator
   - *Workaround*: No direct equivalent. Document-level sentiment may be filtered alongside entity presence, but lacks mention-level granularity.
2. **Entity Prominence Scoring**: Quantexa's prominence algorithms
   - *Workaround*: Use entity frequency and NLP data for relevance
3. **Time Series Aggregation**: Built-in temporal analytics endpoint
   - *Workaround*: Use search endpoint with time ranges + client aggregation
4. **Multi-Taxonomy Categories**: AYLIEN + IPTC + IAB support
   - *Workaround*: Map to available taxonomies (IPTC/IAB + themes)
5. **Field-Specific Boolean Logic**: Separate title vs body logic
   - *Workaround*: Use search_in parameter with combined logic

### NewsCatcher Advantages

1. **Higher Rate Limits**: 1,000 results vs 100 per request
2. **More Languages**: 54+ vs 16 languages
3. **Advanced Query Syntax**: Proximity search with NEAR operator
4. **Better Wildcard Support**: More flexible * and ? wildcards
5. **Article Summaries**: Built-in summarization
6. **Better Source Coverage**: 90,000+ sources
7. **Simpler Authentication**: API key vs OAuth flow

## Migration Recommendations

### **Phase 1: Core Functionality**

1. Migrate basic search queries (text, language, time)
2. Update authentication from OAuth to API key
3. Convert entity searches to new parameter format
4. Map sentiment from discrete to range values

### **Phase 2: Advanced Features**

1. Implement client-side AQL→Boolean conversion
2. Build custom entity prominence scoring
3. Create time series aggregation logic
4. Map categories to NewsCatcher taxonomies

### **Phase 3: Optimization**

1. Leverage higher rate limits for performance
2. Utilize additional language support
3. Integrate article summarization features
4. Optimize for NewsCatcher's source coverage

## Code Examples

### Basic Search Migration

**Quantexa:**

```python
params = {
    "text": "artificial intelligence",
    "language": "en",
    "published_at": "[NOW-7DAYS TO NOW]",
    "per_page": 10
}
```

**NewsCatcher:**

```python
payload = {
    "q": "\"artificial intelligence\"",  # Exact phrase with JSON escaping
    "lang": "en",
    "from_": "7 days ago",
    "page_size": 10
}
```

### Entity Search Migration

**Quantexa:**

```python
params = {
    "aql": "entities:{{surface_forms:\"Tesla\" AND sentiment:negative}}"
}
```

**NewsCatcher:**

```python
payload = {
    "q": "Tesla",
    "ORG_entity_name": "\"Tesla\"",  # Must escape for exact match
    "content_sentiment_max": -0.1,
    "include_nlp_data": True
}
```

**⚠️ Common Migration Error:**

```python
# ❌ WRONG - Will search for Bank AND America (AND operator)
payload = {
    "ORG_entity_name": "Bank of America"
}

# ✅ CORRECT - Exact phrase match
payload = {
    "ORG_entity_name": "\"Bank of America\""
}
```

### Complex Query Migration

**Quantexa:**

```python
params = {
    "aql": "(text:\"AI\" OR text:\"ML\") AND sentiment.body.polarity:positive"
}
```

**NewsCatcher:**

```python
payload = {
    "q": "(\"AI\" OR \"machine learning\") AND artificial",
    "content_sentiment_min": 0.1
}
```

### Advanced Boolean Logic Migration

**Quantexa:**

```python
params = {
    "aql": "(entities:{{surface_forms:\"Apple\"}} OR entities:{{surface_forms:\"Microsoft\"}}) AND categories:{{taxonomy:aylien AND id:\"ay.tech\"}}"
}
```

**NewsCatcher:**

```python
payload = {
    "q": "(Apple OR Microsoft) AND technology",
    "ORG_entity_name": "\"Apple\" OR \"Microsoft\"",  # Both need escaping for exact match
    "theme": "Tech",
    "include_nlp_data": True
}
```

### Exact Phrase Search Examples

**Quantexa AQL (Simple quotes):**

```python
params = {
    "aql": "title:\"breaking news\" AND body:\"climate change\""
}
```

**NewsCatcher GET (Simple quotes):**

```bash
q="breaking news"&search_in=title
```

**NewsCatcher POST (JSON escaping):**

```python
payload = {
    "q": "\"breaking news\"",
    "search_in": "title_content"
}
```

### Proximity Search (NewsCatcher Advantage)

**NewsCatcher Only:**

```python
payload = {
    "q": "NEAR(\"climate change\", \"Paris agreement\", 15)",
    "lang": "en"
}
```

---

*This comparison is based on Quantexa News API v6.1.0 and NewsCatcher News API v3 as of 2025. Features and capabilities may vary by subscription plan.*
