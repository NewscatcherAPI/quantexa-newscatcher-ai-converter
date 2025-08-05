# NewsCatcher API v3 - Supply Chain Disruption Intelligence Query Examples

## Documentation References
- [API Reference & Introduction](https://www.newscatcherapi.com/docs/v3/api-reference/overview/introduction)
- [NLP Features Guide](https://www.newscatcherapi.com/docs/v3/documentation/guides-and-concepts/nlp-features)
- [Translation Capabilities](https://www.newscatcherapi.com/docs/v3/documentation/how-to/work-with-translations)

---

## Core Use Case Queries

### Strategy 1: Comprehensive Global Disruption Coverage
**Purpose**: Monitor all supply chain disruptions globally with focus on actual impacts

```json
{
  "q": "(\"supply chain disruption\" OR \"logistics delay\" OR \"shipping crisis\" OR \"port congestion\" OR \"semiconductor shortage\" OR \"raw materials shortage\" OR \"component shortage\" OR \"production halt\") AND (manufacturing OR factory OR plant OR assembly) NOT (\"shipping rates\" OR \"freight index\" OR \"market analysis\" OR forecast)",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "content_sentiment_max": -0.05,
  "from_": "7d"
}
```

**Key Features**:
- Searches across all languages with automatic translation
- NOT operators exclude routine market reports
- Slight negative sentiment bias to catch problems
- Maximum clustering scope (1000 articles per page)

### Strategy 2: Asia-Pacific Manufacturing Hub Focus
**Purpose**: Target disruptions in key APAC manufacturing centers

```json
{
  "q": "(disruption OR shortage OR delay OR congestion OR \"supply crisis\") AND (manufacturing OR production OR assembly OR factory)",
  "countries": ["CN", "JP", "KR", "TW", "VN", "TH", "MY", "SG", "IN", "ID"],
  "search_in": "title_content,title_content_translated",
  "ORG_entity_name": "\"Foxconn\" OR \"TSMC\" OR \"Samsung\" OR \"Toyota\" OR \"Honda\" OR \"Sony\" OR \"LG\" OR \"Hyundai\"",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "7d"
}
```

**Geographic Coverage**:
- China (CN), Japan (JP), South Korea (KR), Taiwan (TW)
- Vietnam (VN), Thailand (TH), Malaysia (MY), Singapore (SG)
- India (IN), Indonesia (ID)
- Major APAC manufacturers included

### Strategy 3: Automotive Industry Supply Chain
**Purpose**: Track disruptions specifically affecting automotive manufacturing

```json
{
  "q": "(\"chip shortage\" OR \"semiconductor shortage\" OR \"parts shortage\" OR \"production stoppage\" OR \"assembly line\" OR \"factory shutdown\") AND (automotive OR vehicle OR car OR \"auto parts\")",
  "theme": "Automotive",
  "ORG_entity_name": "\"Tesla\" OR \"Toyota\" OR \"Volkswagen\" OR \"GM\" OR \"General Motors\" OR \"Ford\" OR \"Stellantis\" OR \"BMW\" OR \"Mercedes\" OR \"Nissan\" OR \"Honda\"",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "14d"
}
```

**Industry Features**:
- Automotive theme for focused results
- Major global automakers with OR logic
- Higher clustering threshold (0.8) for specific issues
- Extended timeframe for production impacts

### Strategy 4: Electronics & Semiconductor Crisis Detection
**Purpose**: Monitor critical component shortages in electronics manufacturing

```json
{
  "q": "(\"semiconductor shortage\" OR \"chip crisis\" OR \"silicon shortage\" OR \"component shortage\" OR \"circuit board\" OR PCB) AND (shortage OR disruption OR \"supply constraint\" OR allocation) NOT (\"stock price\" OR \"earnings call\" OR investor)",
  "theme": "Tech",
  "LOC_entity_name": "\"Taiwan\" OR \"China\" OR \"South Korea\" OR \"Silicon Valley\"",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "content_sentiment_max": -0.1,
  "from_": "7d"
}
```

**Technical Focus**:
- Specific semiconductor and electronics terms
- Key manufacturing locations
- Excludes financial news
- Stronger negative sentiment filter

### Strategy 5: Real-Time Port & Logistics Disruptions
**Purpose**: Immediate alerts for major shipping and port issues

```json
{
  "q": "(\"port congestion\" OR \"port closure\" OR \"shipping delay\" OR \"vessel backlog\" OR \"container shortage\") AND (BREAKING OR urgent OR \"major disruption\" OR crisis OR emergency)",
  "LOC_entity_name": "\"Shanghai\" OR \"Singapore\" OR \"Los Angeles\" OR \"Long Beach\" OR \"Rotterdam\" OR \"Hamburg\" OR \"Shenzhen\"",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "is_opinion": false,
  "sort_by": "published_at",
  "page_size": 100,
  "from_": "24h"
}
```

**Real-Time Features**:
- Major global ports by name
- Breaking news indicators
- 24-hour window for immediate issues
- Factual reporting only

## Advanced Query Combinations

### Multi-Industry Impact Analysis
```json
{
  "q": "(\"supply chain\" OR logistics OR shipping) AND (disruption OR crisis OR shortage) AND impact AND (manufacturing OR automotive OR electronics OR technology)",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.65,
  "page_size": 1000,
  "ORG_entity_name": "\"Apple\" OR \"Intel\" OR \"AMD\" OR \"Nvidia\" OR \"Qualcomm\" OR \"Bosch\" OR \"Continental\" OR \"Denso\"",
  "from_": "7d"
}
```

### Force Majeure & Natural Disaster Impact
```json
{
  "q": "(\"force majeure\" OR earthquake OR typhoon OR flood OR \"extreme weather\") AND (factory OR plant OR \"production facility\" OR \"supply chain\") AND (closed OR damaged OR suspended OR disrupted)",
  "countries": ["CN", "JP", "TW", "PH", "TH", "VN"],
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "3d"
}
```

### Raw Materials & Commodity Shortages
```json
{
  "q": "(\"raw materials\" OR commodity OR metals OR \"rare earth\" OR lithium OR cobalt OR aluminum) AND (shortage OR \"supply constraint\" OR \"export restriction\" OR embargo)",
  "theme": "Business",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "content_sentiment_max": -0.05,
  "from_": "14d"
}
```

## Key API Features Demonstrated

1. **Global Multilingual Coverage**: Using `title_content_translated` to catch disruptions reported in local languages
2. **Strategic Exclusions**: NOT operators to filter routine shipping news and focus on actual disruptions
3. **Geographic Targeting**: Country codes for APAC manufacturing hubs while maintaining global awareness
4. **Entity Recognition**: Major manufacturers and ports using proper OR logic
5. **Theme Classification**: Strategic use of Automotive, Tech, and Business themes
6. **Sentiment Analysis**: Negative sentiment bias to catch problems early
7. **Real-Time Monitoring**: Short time windows for urgent disruptions
8. **Maximum Clustering**: 1000 article pages for comprehensive grouping

## Implementation Best Practices

### Tiered Monitoring Approach

1. **Tier 1 - Immediate (1-24 hours)**
   - Use Strategy 5 for port/logistics emergencies
   - Check every hour for breaking disruptions
   - Page size: 100 for quick processing

2. **Tier 2 - Daily (7 days)**
   - Run Strategies 1, 2, and 4 daily
   - Comprehensive coverage with clustering
   - Page size: 1000 for maximum clustering

3. **Tier 3 - Weekly (14-30 days)**
   - Strategy 3 for automotive industry
   - Raw materials monitoring
   - Trend analysis and pattern detection

### Exclusion Patterns for Clean Results

```json
{
  "q": "... NOT (\"market report\" OR \"stock market\" OR \"earnings call\" OR \"investor update\" OR \"freight rates\" OR \"shipping index\" OR forecast OR prediction OR \"market outlook\")"
}
```

### Entity Expansion for Better Coverage

```json
{
  "ORG_entity_name": "\"Toyota\" OR \"Toyota Motor\" OR \"Toyota Manufacturing\" OR \"DENSO\" OR \"Aisin\""
}
```

## Recommended Alert Thresholds

- **Critical Disruption**: Negative sentiment < -0.3 + "crisis" or "halt" in title
- **Major Disruption**: Clustering shows 10+ similar articles within 24 hours
- **Emerging Issue**: 5+ articles mentioning same facility/route in 48 hours
- **Regional Pattern**: 3+ disruptions in same country within 7 days

## Performance Optimization

- **Clustering Strategy**:
  - 0.65-0.7 for broad supply chain monitoring
  - 0.75-0.8 for specific component/facility issues
  - Use page_size: 1000 to maximize clustering effectiveness

- **Language Coverage**:
  - Always include `title_content_translated` for APAC coverage
  - Critical for catching local factory announcements
  - Enables monitoring of non-English supply chain news

- **Deduplication**:
  - Always enable `exclude_duplicates`
  - Reduces noise from syndicated content
  - Focus on unique disruption events

---

*These queries leverage NewsCatcher's superior multilingual capabilities and clustering features to provide comprehensive supply chain intelligence across global manufacturing networks.*