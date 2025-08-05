# NewsCatcher API v3 - ESG & Sustainability Reputation Monitoring Query Examples

## Documentation References
- [API Reference & Introduction](https://www.newscatcherapi.com/docs/v3/api-reference/overview/introduction)
- [NLP Features Guide](https://www.newscatcherapi.com/docs/v3/documentation/guides-and-concepts/nlp-features)
- [Translation Capabilities](https://www.newscatcherapi.com/docs/v3/documentation/how-to/work-with-translations)

---

## Core Use Case Queries

### Strategy 1: Comprehensive Multilingual ESG Coverage
**Purpose**: Monitor all Environmental, Social, and Governance (ESG) and sustainability issues across English, German, and French markets.

```json
{
  "q": "(ESG OR \"environmental social governance\" OR sustainability OR \"corporate responsibility\" OR CSR) AND (controversy OR scandal OR violation OR issue OR \"greenwashing\" OR criticism)",
  "lang": ["en", "de", "fr"],
  "search_in": "title_content",
  "theme": "Business",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

**Key Features**:
- Multi-language array for EN, DE, FR markets
- Broad ESG terminology with controversy indicators
- Business theme for corporate focus
- Maximum clustering for pattern detection

### Strategy 2: Fortune 500 Controversy Detection
**Purpose**: Track negative ESG news for major corporations with entity recognition

```json
{
  "q": "(\"ESG controversy\" OR \"greenwashing\" OR \"carbon emissions scandal\" OR \"diversity issues\" OR \"environmental violation\" OR \"sustainability failure\" OR \"climate pledge\" OR accused OR lawsuit)",
  "ORG_entity_name": "\"Apple\" OR \"Microsoft\" OR \"Amazon\" OR \"ExxonMobil\" OR \"Shell\" OR \"BP\" OR \"Chevron\" OR \"Nestle\" OR \"Unilever\" OR \"P&G\" OR \"Walmart\" OR \"*Fortune 500*\"",
  "content_sentiment_max": -0.1,
  "lang": ["en", "de", "fr"],
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "7d"
}
```

**Migration from Quantexa**:
- Converts `entities:{{type:"Organization"}}` to specific Fortune 500 companies
- Maps `categories:{{taxonomy:aylien AND id:"ay.business"}}` to Business theme
- Adds sentiment analysis for controversy detection

### Strategy 3: Industry-Specific ESG Monitoring
**Purpose**: Targeted monitoring for Energy, Consumer Goods, and Technology sectors

```json
{
  "q": "(sustainability OR ESG OR \"environmental impact\" OR \"carbon footprint\" OR \"diversity equity inclusion\" OR DEI) AND (energy OR \"consumer goods\" OR technology OR tech)",
  "theme": "Business",
  "countries": ["US", "CA", "GB", "DE", "FR", "NL", "CH", "SE", "DK", "NO"],
  "ORG_entity_name": "\"Tesla\" OR \"Apple\" OR \"Google\" OR \"Microsoft\" OR \"Meta\" OR \"Shell\" OR \"TotalEnergies\" OR \"Nestle\" OR \"Procter & Gamble\" OR \"Coca-Cola\"",
  "search_in": "title_content",
  "lang": ["en", "de", "fr"],
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "14d"
}
```

**Geographic Coverage**:
- North America: US, CA
- Europe: GB, DE, FR, NL, CH, SE, DK, NO
- Major companies from each target industry

### Strategy 4: Greenwashing & Deceptive Practices Detection
**Purpose**: Identify potential greenwashing and misleading sustainability claims

```json
{
  "q": "(greenwashing OR \"misleading claims\" OR \"false advertising\" OR \"deceptive practices\") AND (sustainability OR \"green marketing\" OR \"eco-friendly\" OR \"carbon neutral\" OR \"net zero\") AND (accused OR investigation OR lawsuit OR penalty)",
  "content_sentiment_max": -0.2,
  "lang": ["en", "de", "fr"],
  "search_in": "title_content",
  "is_opinion": false,
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "30d"
}
```

**Advanced Features**:
- Strong negative sentiment (-0.2) for serious accusations
- Factual reporting only (no opinions)
- Extended timeframe for legal developments
- High clustering threshold for related cases

### Strategy 5: Positive ESG Leadership & Innovation
**Purpose**: Balance monitoring with positive sustainability achievements

```json
{
  "q": "(\"sustainability award\" OR \"ESG leader\" OR \"carbon neutral achieved\" OR \"renewable energy\" OR \"circular economy\" OR \"sustainable innovation\") NOT (controversy OR scandal OR accused)",
  "content_sentiment_min": 0.1,
  "theme": "Business",
  "lang": ["en", "de", "fr"],
  "countries": ["US", "CA", "GB", "DE", "FR", "NL", "SE", "DK"],
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

**Positive Tracking**:
- Minimum positive sentiment (0.1)
- Excludes controversy terms
- Tracks leadership and innovation

## Advanced Query Combinations

### Regulatory Compliance & Violations
```json
{
  "q": "(\"environmental violation\" OR \"EPA fine\" OR \"EU directive breach\" OR \"sustainability reporting\" OR \"CSRD compliance\" OR \"SEC climate disclosure\") AND (fine OR penalty OR violation OR \"non-compliance\")",
  "lang": ["en", "de", "fr"],
  "ORG_entity_name": "\"*energy*\" OR \"*oil*\" OR \"*chemical*\" OR \"*manufacturing*\"",
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "14d"
}
```

### Supply Chain & Human Rights Issues
```json
{
  "q": "(\"supply chain\" OR \"human rights\" OR \"child labor\" OR \"forced labor\" OR \"modern slavery\") AND (ESG OR sustainability OR \"corporate responsibility\") AND (investigation OR violation OR controversy)",
  "theme": "Business",
  "lang": ["en", "de", "fr"],
  "ORG_entity_name": "\"Nike\" OR \"Adidas\" OR \"H&M\" OR \"Zara\" OR \"Apple\" OR \"Samsung\" OR \"Nestle\"",
  "content_sentiment_max": -0.15,
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "30d"
}
```

### Climate & Carbon Emissions Focus
```json
{
  "q": "(\"carbon emissions\" OR \"climate change\" OR \"global warming\" OR \"greenhouse gas\" OR GHG OR \"scope 3 emissions\") AND (report OR disclosure OR target OR commitment OR failure)",
  "lang": ["en", "de", "fr"],
  "countries": ["US", "GB", "DE", "FR"],
  "theme": "Business",
  "search_in": "title_content",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

## Key API Features Demonstrated

1. **Multi-Language Support**: Array format `["en", "de", "fr"]` for targeted language coverage
2. **Geographic Precision**: Country filtering for North America and Europe
3. **Entity Recognition**: Fortune 500 companies with proper OR logic and wildcards
4. **Sentiment Analysis**: Both negative (controversies) and positive (achievements) tracking
5. **Theme Classification**: Business theme for corporate focus
6. **Advanced Boolean Logic**: Complex queries with AND, OR, NOT operators
7. **Clustering Intelligence**: Different thresholds for controversy detection vs. general monitoring
8. **Opinion Filtering**: `is_opinion: false` for factual reporting on violations

## Language-Specific Considerations

### German Market Queries
```json
{
  "q": "(Nachhaltigkeit OR \"Greenwashing\" OR Umweltverstoss OR ESG) AND (Skandal OR Kontroverse)",
  "lang": ["de"],
  "countries": ["DE", "AT", "CH"],
  "search_in": "title_content"
}
```

### French Market Queries
```json
{
  "q": "(durabilité OR \"développement durable\" OR RSE OR ESG) AND (controverse OR scandale)",
  "lang": ["fr"],
  "countries": ["FR", "BE", "CH", "LU"],
  "search_in": "title_content"
}
```

## Migration Notes from Quantexa

### AQL to Boolean Conversion
```python
# Quantexa
"aql": "(text:\"ESG\" OR text:\"sustainability\") AND categories:{{taxonomy:aylien AND id:\"ay.business\"}} AND entities:{{type:\"Organization\"}}"

# NewsCatcher
{
  "q": "(ESG OR sustainability)",
  "theme": "Business",
  "ORG_entity_name": "*"  # Any organization
}
```

### Multi-Language Handling
```python
# Quantexa (multiple requests)
"language": "en"
"language": "de" 
"language": "fr"

# NewsCatcher (single request)
"lang": ["en", "de", "fr"]
```

## Recommended Implementation

### Monitoring Dashboard Structure

1. **Critical Alerts** (Real-time)
   - Greenwashing accusations with high negative sentiment
   - Regulatory violations and fines
   - Major lawsuits filed

2. **Daily Monitoring**
   - General ESG controversies (Strategy 1)
   - Fortune 500 specific issues (Strategy 2)
   - Positive developments (Strategy 5)

3. **Weekly Analysis**
   - Industry trends (Strategy 3)
   - Supply chain issues
   - Regulatory compliance updates

4. **Monthly Reports**
   - Greenwashing patterns (Strategy 4)
   - Climate commitment tracking
   - Peer comparison analysis

## Performance Optimization

- **Language Efficiency**: Single request with `lang: ["en", "de", "fr"]` instead of separate queries
- **Entity Coverage**: Use wildcards (`"*energy*"`) to catch company variations
- **Clustering Strategy**:
  - 0.7 for general ESG monitoring
  - 0.75-0.8 for specific controversy tracking
  - Page size 1000 for comprehensive pattern detection
- **Sentiment Thresholds**:
  - -0.1 for general negative news
  - -0.2 for serious accusations
  - +0.1 for positive achievements

---

*These queries leverage NewsCatcher's multi-language capabilities and advanced entity recognition to provide comprehensive ESG monitoring across North American and European markets.*