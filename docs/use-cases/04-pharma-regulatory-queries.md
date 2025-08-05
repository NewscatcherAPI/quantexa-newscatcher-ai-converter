# NewsCatcher API v3 - Pharmaceutical R&D & Regulatory Intelligence Query Examples

## Documentation References
- [API Reference & Introduction](https://www.newscatcherapi.com/docs/v3/api-reference/overview/introduction)
- [NLP Features Guide](https://www.newscatcherapi.com/docs/v3/documentation/guides-and-concepts/nlp-features)
- [Translation Capabilities](https://www.newscatcherapi.com/docs/v3/documentation/how-to/work-with-translations)

---

## Core Use Case Queries

### Strategy 1: Comprehensive Regulatory Approval Monitoring
**Purpose**: Track all FDA and EMA approvals, clinical trials, and regulatory decisions globally

```json
{
  "q": "(\"FDA approval\" OR \"EMA approval\" OR \"regulatory approval\" OR \"clinical trial results\" OR \"drug approval\" OR \"breakthrough designation\" OR \"fast track designation\") AND (pharmaceutical OR biotech OR drug OR therapy)",
  "search_in": "title_content,title_content_translated",
  "theme": "Health",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

**Key Features**:
- Global search including translations for international trials
- Health theme for medical focus
- Captures both US (FDA) and EU (EMA) approvals
- Maximum clustering for related announcements

### Strategy 2: Target Company Clinical Pipeline Tracking
**Purpose**: Monitor specific pharma companies' drug development and trial results

```json
{
  "q": "(\"clinical trial\" OR \"phase 1\" OR \"phase 2\" OR \"phase 3\" OR \"trial results\" OR \"study results\" OR pipeline OR \"drug development\")",
  "ORG_entity_name": "\"Pfizer\" OR \"Moderna\" OR \"Johnson & Johnson\" OR \"J&J\" OR \"Novartis\" OR \"Roche\" OR \"Genentech\"",
  "search_in": "title_content,title_content_translated",
  "countries": ["US", "GB", "DE", "FR", "CH", "BE", "NL", "DK", "SE"],
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "14d"
}
```

**Migration from Quantexa**:
- Converts `entities:{{surface_forms:"Pfizer" OR surface_forms:"Moderna"}}` to proper OR syntax
- Adds geographic filtering for US/EU jurisdictions
- Includes subsidiary names (e.g., Genentech for Roche)

### Strategy 3: Drug Safety & Recall Monitoring
**Purpose**: Track adverse events, recalls, and safety warnings with negative sentiment

```json
{
  "q": "(\"drug recall\" OR \"safety warning\" OR \"adverse event\" OR \"side effects\" OR \"black box warning\" OR withdrawal OR suspension) AND (FDA OR EMA OR \"regulatory agency\")",
  "theme": "Health",
  "content_sentiment_max": -0.1,
  "search_in": "title_content,title_content_translated",
  "countries": ["US", "GB", "DE", "FR", "IT", "ES"],
  "is_opinion": false,
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "7d"
}
```

**Safety Features**:
- Negative sentiment filter for problems
- Factual reporting only
- High clustering threshold for related safety issues
- Key US/EU markets

### Strategy 4: Biotech M&A and Patent Intelligence
**Purpose**: Monitor mergers, acquisitions, and patent activity in biotech sector

```json
{
  "q": "(\"pharmaceutical patent\" OR \"drug patent\" OR \"biotech merger\" OR acquisition OR \"licensing deal\" OR partnership OR collaboration) AND (pharmaceutical OR biotechnology)",
  "ORG_entity_name": "\"Pfizer\" OR \"Moderna\" OR \"Johnson & Johnson\" OR \"Novartis\" OR \"Roche\" OR \"AstraZeneca\" OR \"GSK\" OR \"Merck\"",
  "theme": "Business",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "30d"
}
```

**Business Intelligence**:
- Business theme for M&A focus
- Extended timeframe for deal tracking
- Major pharma players included

### Strategy 5: Breakthrough Therapy & Innovation Tracking
**Purpose**: Identify positive developments and breakthrough designations

```json
{
  "q": "(\"breakthrough therapy\" OR \"orphan drug\" OR \"fast track\" OR \"priority review\" OR \"accelerated approval\" OR \"first in class\") AND (FDA OR EMA)",
  "content_sentiment_min": 0.1,
  "search_in": "title_content,title_content_translated",
  "theme": "Health",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "7d"
}
```

**Innovation Tracking**:
- Positive sentiment for breakthroughs
- Regulatory designation keywords
- Global coverage for innovation

## Advanced Query Combinations

### Real-Time FDA/EMA Decision Monitoring
```json
{
  "q": "(BREAKING OR URGENT) AND (\"FDA approves\" OR \"FDA rejects\" OR \"EMA approves\" OR \"EMA rejects\" OR \"PDUFA date\" OR \"CHMP opinion\")",
  "search_in": "title",
  "sort_by": "published_at",
  "page_size": 100,
  "from_": "24h"
}
```

### COVID-19 & Vaccine Development Updates
```json
{
  "q": "(vaccine OR \"COVID-19\" OR \"SARS-CoV-2\" OR coronavirus) AND (\"clinical trial\" OR approval OR efficacy OR \"variant protection\")",
  "ORG_entity_name": "\"Pfizer\" OR \"BioNTech\" OR \"Moderna\" OR \"Johnson & Johnson\" OR \"AstraZeneca\" OR \"Novavax\"",
  "search_in": "title_content,title_content_translated",
  "theme": "Health",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

### Oncology Pipeline Monitoring
```json
{
  "q": "(oncology OR cancer OR tumor OR \"immuno-oncology\" OR \"CAR-T\" OR checkpoint) AND (\"clinical trial\" OR \"study results\" OR approval OR \"response rate\")",
  "ORG_entity_name": "\"Merck\" OR \"Bristol Myers Squibb\" OR \"BMS\" OR \"Roche\" OR \"AstraZeneca\" OR \"Pfizer\"",
  "search_in": "title_content,title_content_translated",
  "countries": ["US", "GB", "DE", "FR", "CH", "JP"],
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "14d"
}
```

### Gene Therapy & Rare Disease Focus
```json
{
  "q": "(\"gene therapy\" OR \"cell therapy\" OR CRISPR OR \"rare disease\" OR \"orphan indication\") AND (trial OR approval OR \"FDA decision\" OR \"EMA opinion\")",
  "search_in": "title_content,title_content_translated",
  "theme": "Health",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "30d"
}
```

## Key API Features Demonstrated

1. **Global Regulatory Coverage**: Searches across US FDA and EU EMA jurisdictions
2. **Entity Recognition**: Major pharma companies with proper escaping and OR logic
3. **Sentiment Analysis**: Negative for safety issues, positive for breakthroughs
4. **Theme Flexibility**: Health theme for clinical, Business for M&A
5. **Real-Time Monitoring**: Breaking news queries for time-sensitive approvals
6. **Geographic Precision**: US and EU country filtering for regulatory focus
7. **Clustering Intelligence**: Different thresholds based on information type
8. **Translation Search**: Captures international clinical trial announcements

## Regulatory Body Coverage

### US Regulatory Agencies
```json
{
  "q": "(FDA OR \"Food and Drug Administration\" OR \"CDC\" OR \"NIH\" OR \"CMS\") AND (approval OR guidance OR \"warning letter\" OR decision)"
}
```

### European Regulatory Agencies
```json
{
  "q": "(EMA OR \"European Medicines Agency\" OR \"CHMP\" OR \"COMP\" OR \"PRAC\" OR \"national competent authority\") AND (opinion OR recommendation OR approval)"
}
```

## Migration Notes from Quantexa

### Entity Syntax Conversion
```python
# Quantexa
"aql": "entities:{{surface_forms:\"Pfizer\" OR surface_forms:\"Moderna\"}}"

# NewsCatcher (cleaner syntax)
{
  "ORG_entity_name": "\"Pfizer\" OR \"Moderna\""
}
```

### Complex Boolean Logic
```python
# Quantexa
"aql": "text:\"FDA approval\" OR text:\"clinical trial\" AND entities:{{surface_forms:\"Pfizer\"}}"

# NewsCatcher (with proper precedence)
{
  "q": "(\"FDA approval\" OR \"clinical trial\")",
  "ORG_entity_name": "\"Pfizer\""
}
```

## Recommended Implementation

### Tiered Alert System

1. **Critical Alerts** (Real-time, <1 hour)
   - FDA/EMA approval decisions
   - Drug recalls or safety warnings
   - Major M&A announcements
   - Use smaller page_size (100) for speed

2. **Daily Monitoring** (Every 24 hours)
   - Clinical trial results
   - Pipeline updates
   - Patent filings
   - Use page_size: 1000 for clustering

3. **Weekly Analysis** (Every 7 days)
   - Competitive intelligence
   - Therapy area trends
   - Regulatory guidance changes

4. **Monthly Strategic Review** (Every 30 days)
   - M&A landscape analysis
   - Patent expiration tracking
   - Emerging therapy monitoring

## Performance Optimization

- **Time-Sensitive Queries**: Use `"from_": "1h"` for approval decisions
- **Entity Variations**: Include common abbreviations (J&J, BMS, GSK)
- **Clustering Strategy**:
  - 0.7 for general pharma news
  - 0.75-0.8 for specific drug/trial news
  - Maximum page size (1000) for comprehensive clustering
- **Geographic Efficiency**: 
  - US coverage: Include US for FDA
  - EU coverage: GB, DE, FR, CH, BE, NL for EMA scope
  - Add JP for global trials

## Clinical Trial Phase Detection

```json
{
  "q": "\"Pfizer announces\" AND (\"phase 1 results\" OR \"phase 2 results\" OR \"phase 3 results\" OR \"pivotal trial\")",
  "search_in": "title_content",
  "from_": "7d"
}
```

---

*These queries leverage NewsCatcher's global coverage and real-time capabilities to provide comprehensive pharmaceutical intelligence across regulatory jurisdictions.*