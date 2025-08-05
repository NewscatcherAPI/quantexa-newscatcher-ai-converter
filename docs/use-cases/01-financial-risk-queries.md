# NewsCatcher API v3 - Financial Services Risk Monitoring Query Examples

## Documentation References
- [API Reference & Introduction](https://www.newscatcherapi.com/docs/v3/api-reference/overview/introduction)
- [NLP Features Guide](https://www.newscatcherapi.com/docs/v3/documentation/guides-and-concepts/nlp-features)
- [Translation Capabilities](https://www.newscatcherapi.com/docs/v3/documentation/how-to/work-with-translations)

---

## Core Use Case Queries

### Strategy 1: Comprehensive Global Coverage
**Purpose**: Cast a wide net for all financial crime and compliance issues globally

```json
{
  "q": "(\"money laundering\" OR \"sanctions violations\" OR \"AML\" OR \"anti-money laundering\" OR \"compliance fine\" OR \"regulatory action\" OR \"financial crime\") AND (bank OR fintech OR \"financial services\")",
  "search_in": "title_content,title_content_translated",
  "theme": "Financial Crime",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

**Key Features**:
- Searches across all languages with automatic translation
- Uses Financial Crime theme for focused results
- Clustering at 0.7 threshold for balanced grouping
- Maximum page size (1000) for comprehensive clustering scope

### Strategy 2: Entity-Focused Query for Major Banks
**Purpose**: Monitor specific financial institutions with negative sentiment

```json
{
  "q": "(\"money laundering\" OR \"sanctions\" OR compliance OR regulatory OR fine OR penalty) AND negative",
  "ORG_entity_name": "\"JPMorgan Chase\" OR \"Bank of America\" OR \"Wells Fargo\" OR \"Citigroup\" OR \"Goldman Sachs\" OR \"HSBC\" OR \"Deutsche Bank\" OR \"BNP Paribas\"",
  "content_sentiment_max": -0.1,
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "7d"
}
```

**Migration from Quantexa**:
- Converts `entities:{{surface_forms:"JPMorgan Chase"}}` to `ORG_entity_name` with proper escaping
- Maps `sentiment.body.polarity:negative` to `content_sentiment_max: -0.1`
- Expands to include major global banks using OR logic

### Strategy 3: Geographic-Specific Regulatory Actions
**Purpose**: Focus on US and EU regulatory enforcement

```json
{
  "q": "(\"regulatory action\" OR \"compliance violation\" OR \"enforcement action\" OR fine OR penalty OR sanction) AND (SEC OR \"Department of Justice\" OR DOJ OR \"European Central Bank\" OR ECB OR FCA OR BaFin)",
  "countries": ["US", "GB", "DE", "FR", "NL", "CH", "LU"],
  "theme": "Finance",
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 500,
  "from_": "14d"
}
```

**Key Features**:
- Targets major financial centers (US, UK, EU countries)
- Includes regulatory body names for precision
- Broader Finance theme to catch all regulatory news
- Extended timeframe (14 days) for enforcement actions

### Strategy 4: High-Precision AML/Sanctions Violations
**Purpose**: Identify significant compliance breaches with high accuracy

```json
{
  "q": "(\"money laundering\" OR \"AML violation\" OR \"sanctions breach\" OR \"OFAC violation\") AND (\"million dollar\" OR \"billion dollar\" OR arrested OR charged OR \"criminal investigation\")",
  "ORG_entity_name": "\"*bank*\" OR \"*financial*\" OR \"Stripe\" OR \"PayPal\" OR \"Square\" OR \"Revolut\" OR \"Wise\"",
  "content_sentiment_max": -0.2,
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "30d"
}
```

**Advanced Features**:
- Wildcard usage (`"*bank*"`) to catch any banking entity
- Strong negative sentiment threshold (-0.2)
- Includes major fintech players
- Longer timeframe for significant cases

### Strategy 5: Exclusion-Based Query for Clean Results
**Purpose**: Filter out market reports and focus on actual violations

```json
{
  "q": "(\"compliance fine\" OR \"regulatory penalty\" OR \"money laundering case\") NOT (\"market report\" OR \"quarterly earnings\" OR \"stock price\" OR forecast OR prediction OR analysis)",
  "theme": "Financial Crime",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "is_opinion": false,
  "from_": "7d"
}
```

**Filtering Features**:
- NOT operators to exclude market analysis
- `is_opinion: false` to focus on factual reporting
- Balanced clustering for diverse coverage

## Advanced Query Combinations

### Fintech-Specific Monitoring
```json
{
  "q": "(fintech OR \"financial technology\" OR \"payment processor\" OR \"digital bank\") AND (\"compliance issue\" OR investigation OR \"regulatory scrutiny\" OR fine)",
  "ORG_entity_name": "\"Robinhood\" OR \"Coinbase\" OR \"Binance\" OR \"FTX\" OR \"Kraken\" OR \"Chime\" OR \"N26\" OR \"Monzo\"",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

### Real-Time Breaking News Alert
```json
{
  "q": "(BREAKING OR URGENT) AND (\"money laundering\" OR \"bank raid\" OR \"compliance breach\" OR \"regulatory emergency\")",
  "search_in": "title",
  "theme": "Financial Crime",
  "sort_by": "published_at",
  "page_size": 50,
  "from_": "1h"
}
```

## Key API Features Demonstrated

1. **Global Multilingual Coverage**: Using `title_content_translated` searches across 95+ languages with automatic translation
2. **Advanced Entity Recognition**: Proper use of `ORG_entity_name` with OR logic and wildcards
3. **Sentiment Analysis**: Converting Quantexa's discrete sentiment to NewsCatcher's continuous scale
4. **Smart Clustering**: Different thresholds (0.6-0.8) based on query specificity
5. **Maximum Clustering Scope**: Using `page_size: 1000` to cluster more articles together
6. **Complex Boolean Logic**: Nested queries with AND, OR, NOT operators
7. **Theme Classification**: Strategic use of "Financial Crime" and "Finance" themes
8. **Exclusion Filtering**: Using NOT operators and `is_opinion: false` for factual content

## Migration Notes from Quantexa

### Entity Search Conversion
```python
# Quantexa
"aql": "entities:{{surface_forms:\"JPMorgan Chase\"}} AND sentiment:negative"

# NewsCatcher (with expansion)
{
  "ORG_entity_name": "\"JPMorgan Chase\" OR \"JP Morgan\" OR \"Chase Bank\"",
  "content_sentiment_max": -0.1
}
```

### Time Range Conversion
```python
# Quantexa
"published_at": "[NOW-7DAYS TO NOW]"

# NewsCatcher
"from_": "7 days ago"
# or
"from_": "7d"
```

### Complex AQL to Boolean Query
```python
# Quantexa
"aql": "(text:\"money laundering\" OR text:\"AML\") AND entities:{{type:\"Organization\"}}"

# NewsCatcher
{
  "q": "(\"money laundering\" OR \"AML\")",
  "ORG_entity_name": "*"  # Matches any organization
}
```

## Recommended Implementation

1. **Start with Strategy 1** for comprehensive coverage
2. **Add Strategy 2** for monitoring specific institutions of interest
3. **Use Strategy 4** for high-value compliance violations
4. **Implement Strategy 5** to reduce noise in results
5. **Set up real-time alerts** using the breaking news query

## Performance Optimization

- **Use `page_size: 1000`** for maximum clustering effectiveness
- **Enable `exclude_duplicates`** to reduce redundant content
- **Set appropriate `clustering_threshold`**:
  - 0.6-0.7 for broad monitoring
  - 0.8+ for specific violation tracking
- **Leverage `include_nlp_data`** for enhanced filtering capabilities

---

*These queries are optimized for NewsCatcher API v3's capabilities, providing superior global coverage and clustering compared to Quantexa's limitations.*