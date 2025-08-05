# Quantexa News API v6.1.0: Introduction & Overview

## What is Quantexa News API v6?

Quantexa News API v6.1.0 (powered by AYLIEN technology) is a RESTful news data intelligence platform providing programmatic access to global news content with AI-powered enrichments. The API aggregates content from publishers worldwide and applies natural language processing to extract structured intelligence.

**Base URL**: `https://api.aylien.com/v6/news`

### Technical Specifications

| Metric | Value |
|--------|-------|
| **API Version** | 6.1.0 |
| **Base URL** | `https://api.aylien.com/v6/news` |
| **Languages** | 16 languages + English translation |
| **Response Formats** | JSON, XML |
| **HTTP Methods** | GET, POST (all endpoints) |
| **Authentication** | Bearer Token (OAuth) |
| **Rate Limiting** | 60 hits/minute, 3 hits/second + volume limits |

### Language Support
The API supports content in 16 languages with automatic English translation:

**Supported Languages**: English (en), German (de), French (fr), Italian (it), Spanish (es), Portuguese (pt), Russian (ru), Dutch (nl), Arabic (ar), Turkish (tr), Traditional Chinese (zh-tw), Simplified Chinese (zh-cn), Swedish (sv), Danish (da), Finnish (fi), Farsi (fa)

## Core API Endpoints

### Stories Endpoint (`/stories`)
Search and retrieve news articles with full-text search, entity filtering, sentiment analysis, and category classification.

**Methods**: GET, POST  
**Use Cases**: Brand monitoring, competitive intelligence, content discovery

### Time Series Endpoint (`/time_series`)
Analyze quantitative changes over time including volume trends, sentiment patterns, and entity mention frequency.

**Methods**: GET, POST  
**Use Cases**: Trend analysis, market research, impact assessment

### Clusters Endpoint (`/clusters`)
Group related articles using NLP algorithms to identify story themes and eliminate duplicates.

**Methods**: GET, POST  
**Use Cases**: News summarization, topic identification, coverage analysis

### Trends Endpoint (`/trends`)
Identify most frequently mentioned entities, keywords, and concepts within specified criteria.

**Methods**: GET, POST  
**Use Cases**: Influencer identification, keyword research, competitive analysis

### Histograms Endpoint (`/histograms`)
Analyze distribution of quantitative attributes across article sets.

**Methods**: GET, POST  
**Use Cases**: Content quality assessment, source analysis

### Autocomplete Endpoints (`/v2/autocomplete/suggestions/`)
Helper endpoints for entity and source discovery:
- `/entity-types` - Search entity types for disambiguation
- `/entity-names` - Search entity knowledge base 
- `/sources` - Search news publisher inventory

## Key Differentiators

### Advanced NLP Pipeline
- **Smart Tagger**: Proprietary categorization system with AYLIEN taxonomy
- **Entity Recognition**: Advanced entity extraction with Wikipedia/Wikidata links
- **Sentiment Analysis**: Document and entity-level sentiment tracking (positive, neutral, negative)
- **Cross-language Support**: Entity normalization across 16 languages

### Query Capabilities
- **AQL (AYLIEN Query Language)**: Lucene-based syntax for complex searches
- **Boolean Logic**: Advanced parameter syntax with nested conditions
- **Date Math**: Relative time expressions (NOW-7DAYS, etc.)
- **Geographic Filtering**: Country, region, city-level targeting using ISO 3166-1 alpha-2 codes
- **Sorting & Pagination**: Flexible result ordering with cursor-based pagination

### Data Quality Features
- **Source Metadata**: Publisher rankings, domain authority, geographic distribution
- **Duplicate Detection**: Automated clustering and syndication tracking
- **Quality Scoring**: Confidence metrics for all AI-generated enrichments
- **Licensed Content**: Access to premium publisher content with license_type indicators

## API Architecture

### Authentication Flow
1. Obtain username, password, and Application ID from your Quantexa account
2. Request Bearer token from OAuth endpoint
3. Include Bearer token and App ID in headers for all API calls:
   - `Authorization: Bearer {access_token}`
   - `AppId: {your_application_id}`

### Response Structure
All endpoints return consistent JSON (or XML) with:
- **Primary Data**: Stories, clusters, trends, etc.
- **Metadata**: Total counts, pagination cursors, query information
- **Enrichments**: AI-generated categories, entities, sentiment scores

### Rate Limiting
The API implements comprehensive rate limiting with response headers:
- **60 hits per minute** per Application ID
- **3 hits per second** per Application ID  
- **Volume limits** for stories endpoint (plan-dependent)

**Rate Limit Headers**:
- `x-ratelimit-hit-limit`: Hits allowed per period
- `x-ratelimit-hit-remaining`: Remaining hits in current period
- `x-ratelimit-hit-reset`: Reset time for hit limit
- `x-ratelimit-volume-limit`: Monthly story volume limit
- `x-ratelimit-volume-remaining`: Remaining story volume

### Error Handling
- **200**: Success with data
- **400**: Bad Request - invalid parameters
- **401**: Unauthorized - invalid credentials or expired token
- **403**: Forbidden - feature not available on plan
- **404**: Not Found - invalid endpoint
- **405**: Method Not Allowed - unsupported HTTP method
- **414**: Request URI Too Long - URL exceeds 8KB limit
- **422**: Unprocessable Entity - parameter validation errors
- **429**: Too Many Requests - rate limit exceeded
- **500**: Internal Server Error - server issues
- **503**: Service Unavailable - temporary unavailability
- **504**: Gateway Timeout - request timeout

## Common Use Cases

### Brand Monitoring
Monitor mentions of company names, products, executives with real-time sentiment tracking and geographic distribution analysis.

### Competitive Intelligence  
Track competitor coverage, product launches, market positioning with entity-based filtering and trend analysis.

### Crisis Management
Detect negative sentiment spikes, volume anomalies, and emerging issues through automated alerting systems.

### Market Research
Analyze industry trends, consumer sentiment, regulatory changes using time series and categorical analysis.

### Content Strategy
Identify trending topics, influential sources, successful content themes for editorial planning.

## Prerequisites

### Account Requirements
- Active Quantexa News Intelligence subscription
- Account credentials (username, password, Application ID)
- Understanding of rate limits and volume quotas

### Technical Requirements  
- HTTP client capability (browser, Postman, programming language)
- JSON/XML parsing capability
- Basic understanding of RESTful APIs and OAuth authentication
- Development environment (for code integration)

### Knowledge Foundation
- Boolean search logic and AQL syntax
- News industry terminology
- Data analysis concepts
- NLP fundamentals (helpful but not required)

## Support & Resources

- **Support Email**: [support@aylien.com](mailto:support@aylien.com)
- **Product Information**: [https://aylien.com/product/news-api](https://aylien.com/product/news-api)
- **Terms of Service**: [https://aylien.com/terms](https://aylien.com/terms)
- **Documentation**: [https://docs.aylien.com/newsapi/v6/](https://docs.aylien.com/newsapi/v6/)

## Access Methods

### 1. Search UI (app.aylien.com)
Web interface for query building and testing. Generates code automatically for technical implementation.

**Best For**: Business users, query prototyping, result validation

### 2. Postman Integration
Import official OpenAPI specification for testing and development.

**Best For**: API exploration, testing, prototyping

### 3. Direct Code Integration
Full programmatic access using HTTP clients in any language with OAuth authentication.

**Best For**: Production applications, automation, custom integrations

## Next Steps

1. **Getting Started**: Set up authentication and make first API call → [Document 2](02-getting-started-guide.md)
2. **Core Concepts**: Understand API architecture and design patterns → [Document 3](03-core-concepts-architecture.md)  
3. **Stories Endpoint**: Master primary search functionality → [Document 5](05-stories-endpoint-guide.md)
4. **Advanced Queries**: Learn AQL syntax for complex searches → [Document 6](06-advanced-query-language.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*