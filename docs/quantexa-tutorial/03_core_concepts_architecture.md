# Quantexa News API v6.1.0: Core Concepts & Architecture

## API Architecture Overview

Quantexa News API v6.1.0 (powered by AYLIEN technology) follows RESTful principles with a microservices architecture. The system processes news content through a multi-stage pipeline: ingestion, enrichment, indexing, and serving.

**Base URL**: `https://api.aylien.com/v6/news`

### System Components

**Content Ingestion**: Real-time collection from global news sources
**NLP Pipeline**: Entity extraction, sentiment analysis, categorization
**Search Index**: Optimized storage with advanced query capabilities
**API Gateway**: Rate limiting, authentication, request routing
**Global Distribution**: Optimized content delivery for performance

## Data Flow Pipeline

```
Raw Articles → NLP Processing → Enrichment → Indexing → API Responses
```

1. **Ingestion**: Articles collected in near real-time from global sources
2. **Processing**: AI models extract entities, sentiment, categories, keywords
3. **Enrichment**: Geographic data, source metadata, duplicate detection added
4. **Indexing**: Structured data stored in searchable format
5. **Serving**: API queries return enriched, filtered results

## Core Endpoints Architecture

### Primary Endpoints

| Endpoint | Purpose | Primary Use | Methods |
|----------|---------|-------------|---------|
| `/stories` | Article search and retrieval | Content discovery, monitoring | GET, POST |
| `/time_series` | Temporal data aggregation | Trend analysis, volume tracking | GET, POST |
| `/clusters` | Story grouping and deduplication | Theme identification, summarization | GET, POST |
| `/trends` | Frequency analysis | Entity popularity, keyword trends | GET, POST |
| `/histograms` | Distribution analysis | Statistical analysis, quality metrics | GET, POST |

### HTTP Methods

**GET**: Simple queries with URL parameters - ideal for basic searches and caching
**POST**: Complex queries with form data - use for AQL queries or many parameters

### Response Formats

**JSON** (default): `Content-Type: application/json`
**XML**: Add `Accept: text/xml` header

### Endpoint Relationships

**Stories as Foundation**: Primary endpoint for content retrieval
**Time Series for Trends**: Aggregates story data over time periods
**Clusters for Grouping**: Groups stories by similarity
**Trends for Analysis**: Analyzes entity/keyword frequency across stories
**Histograms for Distribution**: Statistical analysis of numerical attributes

## authentication Architecture

### Bearer Token Authentication (OAuth 2.0)

**Authentication Method**: OAuth 2.0 Bearer Token with username/password grant
**Required Headers**: 
- `Authorization: Bearer {access_token}`: Your OAuth access token
- `AppId: {application_id}`: Your unique application identifier

### Security Model

```
Username + Password → OAuth Token → Bearer Token + App ID → API Requests → Responses
```

**Access Token**: JWT token valid for 1 hour
**Refresh Token**: Valid for 24 hours, used to obtain new access tokens  
**Application ID**: Identifies your specific application/integration
**Security**: Both Bearer token and App ID required for all API requests

### Security Headers Required

**For GET requests:**
```http
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
AppId: your_application_id
```

**For POST requests:**
```http
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
AppId: your_application_id
Content-Type: application/x-www-form-urlencoded
```

## Rate Limiting System

### Rate Limiting Implementation

The API implements comprehensive rate limiting per Application ID:

- **60 hits per minute** per Application ID
- **3 hits per second** per Application ID  
- **Volume limits** for stories endpoint (plan-dependent)

### Rate Limit Headers

All API responses include comprehensive rate limiting headers:
```http
x-ratelimit-hit-limit: 60                    # Hits allowed per minute
x-ratelimit-hit-remaining: 45                # Remaining hits in current period
x-ratelimit-hit-reset: 2023-09-05 16:34:00 +0000  # Hit limit reset time
x-ratelimit-volume-limit: 100000             # Monthly story volume limit
x-ratelimit-volume-remaining: 98158          # Remaining story volume
x-ratelimit-volume-reset: 2023-10-01 00:00:00 +0000  # Volume reset time
```

### Rate Limit Management

**Hit Monitoring**: Track `x-ratelimit-hit-remaining` to avoid 429 responses
**Volume Monitoring**: Monitor `x-ratelimit-volume-remaining` for story quotas
**Reset Tracking**: Use reset timestamps to plan request timing
**Handling**: Implement exponential backoff for 429 responses with proper wait times

## Response Architecture

### Endpoint-Specific Response Structures

#### Stories Response
```json
{
  "stories": [...],              // Array of story objects
  "next_page_cursor": "...",     // Pagination token
  "published_at.start": "...",   // Query time range start
  "published_at.end": "...",     // Query time range end
  "warnings": [...]              // Optional query warnings
}
```

#### Clusters Response
```json
{
  "clusters": [...],             // Array of cluster objects
  "cluster_count": 1250,         // Total clusters found
  "next_page_cursor": "..."      // Pagination token
}
```

#### Time Series Response
```json
{
  "time_series": [...],          // Array of time series data points
  "period": "+1DAY",             // Time period interval
  "published_at.start": "...",   // Query time range start
  "published_at.end": "..."      // Query time range end
}
```

#### Trends Response
```json
{
  "trends": [...],               // Array of trend objects
  "field": "entities.surface_forms.text", // Analyzed field
  "published_at.start": "...",   // Query time range start
  "published_at.end": "..."      // Query time range end
}
```

#### Histograms Response
```json
{
  "intervals": [...],            // Array of histogram intervals
  "field": "words_count",        // Analyzed field
  "interval.start": 0,           // Histogram start value
  "interval.end": 1000,          // Histogram end value
  "interval.width": 50,          // Histogram bin width
  "published_at.start": "...",   // Query time range start
  "published_at.end": "..."      // Query time range end
}
```

### Common Response Fields

**Pagination**: `next_page_cursor` for cursor-based navigation
**Time Ranges**: `published_at.start/end` show queried time period
**Enrichments**: AI-generated data (entities, sentiment, categories)
**Source Data**: Publisher information, rankings, geographic data

## Error Handling Architecture

### HTTP Status Code Patterns

**2xx Success**:
- `200 OK`: Successful request with data

**4xx Client Errors**:
- `400 Bad Request`: Invalid parameters or malformed request
- `401 Unauthorized`: Authentication failure, invalid credentials, or expired token
- `403 Forbidden`: Feature not available on subscription plan
- `404 Not Found`: Endpoint or resource doesn't exist
- `405 Method Not Allowed`: HTTP method not supported for endpoint
- `414 Request URI Too Long`: URL exceeds 8KB limit for GET requests
- `422 Unprocessable Entity`: Parameter validation errors
- `429 Too Many Requests`: Rate limit exceeded

**5xx Server Errors**:
- `500 Internal Server Error`: Unexpected server error
- `503 Service Unavailable`: Temporary service interruption
- `504 Gateway Timeout`: Request timeout

### Error Response Format

```json
{
  "errors": [
    {
      "code": "KB400",
      "detail": "Unsupported query parameter",
      "id": "stories_params_invalid",
      "links": {
        "about": "https://docs.aylien.com/newsapi/v6/errors",
        "docs": "https://docs.aylien.com/newsapi/v6/parameters"
      },
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

## Query Processing Architecture

### Parameter Types

**Filter Parameters**: Narrow results by criteria
- `language`: Language filtering
- `published_at.start/end`: Time range filtering
- `source.domain`: Publisher filtering
- `sentiment.body.polarity`: Sentiment filtering

**Search Parameters**: Find content using text matching
- `text`: Full-text search across title and body
- `title`: Search only in article titles
- `body`: Search only in article content
- `entities`: Search by entity names

**Output Parameters**: Control response format and pagination
- `per_page`: Results per page (1-100)
- `cursor`: Pagination token
- `return`: Specify returned fields
- `sort_by`: Sort order specification
- `sort_direction`: Ascending or descending

**Analysis Parameters**: Configure specialized queries
- `aql`: Advanced Query Language for complex logic
- `period`: Time series interval (e.g., `+1DAY`)
- `field`: Histogram/trends analysis field

### Query Execution Flow

1. **Parameter Validation**: Check syntax and supported values
2. **Authentication Check**: Verify API credentials
3. **Rate Limit Check**: Ensure within subscription limits
4. **Query Translation**: Convert parameters to internal query format
5. **Index Search**: Execute against news content index
6. **Result Processing**: Apply enrichments and formatting
7. **Response Assembly**: Build standardized JSON/XML response

## Data Enrichment Architecture

### NLP Processing Pipeline

**Entity Recognition**: 
- Extract people, organizations, locations from text
- Link to comprehensive knowledge base
- Calculate prominence scores and sentiment

**Sentiment Analysis**:
- Document-level sentiment classification (positive/neutral/negative)
- Entity-specific sentiment extraction
- Confidence scoring for all predictions

**Categorization**:
- Smart Tagger: Proprietary category system
- Industry classification with sector targeting
- IPTC/IAB standard taxonomies support
- Multi-label classification with confidence scores

### Knowledge Base Integration

**Entity Knowledge Base**: Wikipedia/Wikidata-linked entities with metadata
**Source Database**: Publisher profiles with traffic rankings and geographic data
**Category Hierarchies**: Structured taxonomies for precise filtering
**Geographic Database**: Country, region, city mappings for location-based filtering

## Performance Architecture

### Optimization Strategies

**Caching Layer**: Frequently accessed data cached globally
**Index Optimization**: Search indexes tuned for news content patterns
**Query Optimization**: Automatic query rewriting for better performance
**Connection Pooling**: Persistent connections reduce latency

### Response Time Guidelines

Response times vary based on query complexity, subscription plan, and current system load. For optimal performance:

- Use specific time ranges rather than open-ended queries
- Limit `per_page` for faster initial results
- Use POST method for complex queries with many parameters
- Consider using clusters endpoint to reduce duplicate processing

### Scalability Design

**Load Balancing**: Intelligent request routing based on query complexity
**Geographic Distribution**: Optimized routing for reduced latency
**Auto-scaling**: Dynamic capacity adjustment based on demand
**Redundancy**: Multiple availability zones for high availability

## Integration Patterns

### Synchronous Integration
Direct API calls for real-time data needs. Best for interactive applications, dashboards, alerts.

**Best Practices**:
- Implement proper error handling for all status codes
- Use rate limit headers to avoid 429 responses
- Cache responses when appropriate to reduce API calls

### Batch Integration  
Bulk data processing for analytics, reporting, data warehousing. Use pagination and rate limit management.

**Best Practices**:
- Use cursor-based pagination for consistent results
- Implement exponential backoff for rate limit handling
- Process in time-based chunks to manage memory usage

### Webhook Integration
Not currently supported - polling required for real-time monitoring.

**Alternative Approach**:
- Implement scheduled polling using time series endpoint
- Use short time ranges (e.g., last 5 minutes) for near real-time data
- Monitor rate limits to determine optimal polling frequency

### Data Export Integration
Use API responses to populate external systems, databases, or data lakes.

**Best Practices**:
- Use consistent field selection with `return` parameter
- Implement checkpointing for large data exports
- Consider using multiple endpoints for comprehensive data coverage

## Next Steps

- **Authentication Implementation**: Secure production setup → [Document 4](04-authentication-security.md)
- **Stories Endpoint Mastery**: Primary search functionality → [Document 5](05-stories-endpoint-guide.md)
- **Advanced Querying**: AQL syntax and complex searches → [Document 6](06-advanced-query-language.md)
- **Production Patterns**: Enterprise integration best practices → [Document 14](14-integration-patterns-best-practices.md)

---

*Part of the AYLIEN News API v6.1.0 Tutorial Guide Series*