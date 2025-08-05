# NewsCatcher API v3 - Technology Sector M&A and Innovation Tracking Query Examples

## Documentation References
- [API Reference & Introduction](https://www.newscatcherapi.com/docs/v3/api-reference/overview/introduction)
- [NLP Features Guide](https://www.newscatcherapi.com/docs/v3/documentation/guides-and-concepts/nlp-features)
- [Translation Capabilities](https://www.newscatcherapi.com/docs/v3/documentation/how-to/work-with-translations)

---

## Core Use Case Queries

### Strategy 1: Strategic M&A Deal Monitoring
**Purpose**: Track major acquisitions and mergers over $100M in the tech sector

```json
{
  "q": "(acquisition OR merger OR \"M&A\" OR acquires OR \"to acquire\" OR \"deal valued\") AND (million OR billion) AND (technology OR software OR \"artificial intelligence\" OR \"cloud computing\") NOT (\"product update\" OR \"feature release\" OR \"quarterly earnings\")",
  "ORG_entity_name": "\"Google\" OR \"Alphabet\" OR \"Microsoft\" OR \"Amazon\" OR \"AWS\" OR \"Meta\" OR \"Facebook\" OR \"OpenAI\" OR \"Anthropic\"",
  "search_in": "title_content,title_content_translated",
  "theme": "Tech",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "7d"
}
```

**Key Features**:
- Filters for deal value indicators (million/billion)
- Excludes routine product updates
- Major tech companies with variations (Google/Alphabet)
- Global search with translations

### Strategy 2: AI Breakthrough and Innovation Tracking
**Purpose**: Monitor significant AI developments and breakthroughs

```json
{
  "q": "(\"AI breakthrough\" OR \"artificial intelligence breakthrough\" OR \"machine learning advancement\" OR \"neural network\" OR \"large language model\" OR LLM OR \"generative AI\") AND (breakthrough OR innovation OR \"first ever\" OR revolutionary OR \"state of the art\")",
  "ORG_entity_name": "\"Google\" OR \"DeepMind\" OR \"Microsoft\" OR \"OpenAI\" OR \"Anthropic\" OR \"Meta AI\" OR \"Google Brain\" OR \"Microsoft Research\"",
  "search_in": "title_content,title_content_translated",
  "content_sentiment_min": 0.1,
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "14d"
}
```

**Migration from Quantexa**:
- Replaces `prominence:>=0.8` with focused entity matching and positive sentiment
- Includes AI research divisions (DeepMind, Google Brain)
- High clustering threshold for related breakthroughs

### Strategy 3: Venture Capital and IPO Activity
**Purpose**: Track major funding rounds and IPO activity in tech

```json
{
  "q": "(\"venture capital\" OR \"VC funding\" OR \"Series A\" OR \"Series B\" OR \"Series C\" OR IPO OR \"initial public offering\" OR \"funding round\") AND (\"$100 million\" OR \"$200 million\" OR \"$500 million\" OR billion OR unicorn)",
  "theme": "Tech",
  "LOC_entity_name": "\"Silicon Valley\" OR \"San Francisco\" OR \"Seattle\" OR \"Austin\" OR \"New York\" OR \"London\" OR \"Berlin\" OR \"Singapore\"",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

**Geographic Coverage**:
- Major tech hubs globally
- Focuses on significant funding ($100M+)
- Unicorn tracking

### Strategy 4: Cloud Computing Strategic Moves
**Purpose**: Monitor cloud infrastructure deals and major deployments

```json
{
  "q": "(\"cloud computing\" OR \"cloud infrastructure\" OR IaaS OR PaaS OR SaaS OR \"data center\" OR \"cloud migration\") AND (acquisition OR partnership OR \"strategic alliance\" OR expansion OR \"multi-billion\")",
  "ORG_entity_name": "\"Amazon Web Services\" OR \"AWS\" OR \"Microsoft Azure\" OR \"Google Cloud\" OR \"GCP\" OR \"Oracle Cloud\" OR \"IBM Cloud\" OR \"Alibaba Cloud\"",
  "search_in": "title_content,title_content_translated",
  "theme": "Tech",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "14d"
}
```

**Cloud Focus**:
- Major cloud providers with variations
- Strategic moves only
- Infrastructure and platform deals

### Strategy 5: Startup Acquisition Pipeline
**Purpose**: Early detection of tech startup acquisitions and talent acquisitions

```json
{
  "q": "(acquires OR acquired OR \"acquisition of\" OR \"to buy\" OR \"deal to purchase\") AND (startup OR \"early stage\" OR \"stealth mode\" OR \"talent acquisition\" OR \"acqui-hire\") NOT (rumor OR speculation OR \"might acquire\")",
  "ORG_entity_name": "\"Google\" OR \"Microsoft\" OR \"Amazon\" OR \"Meta\" OR \"Apple\" OR \"Salesforce\" OR \"Adobe\" OR \"Oracle\"",
  "search_in": "title_content,title_content_translated",
  "theme": "Tech",
  "is_opinion": false,
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.8,
  "page_size": 1000,
  "from_": "7d"
}
```

**Acquisition Features**:
- Excludes rumors and speculation
- Factual reporting only
- Includes talent acquisitions
- High clustering for related deals

## Advanced Query Combinations

### Real-Time M&A Breaking News
```json
{
  "q": "(BREAKING OR CONFIRMED) AND (acquisition OR merger OR \"to acquire\") AND (Google OR Microsoft OR Amazon OR Meta OR Apple) AND (billion OR \"strategic deal\")",
  "search_in": "title",
  "sort_by": "published_at",
  "page_size": 50,
  "from_": "24h"
}
```

### AI Arms Race Monitoring
```json
{
  "q": "(\"AI arms race\" OR \"AI competition\" OR \"AI dominance\") AND (\"large language model\" OR chatbot OR \"generative AI\" OR AGI OR \"artificial general intelligence\")",
  "ORG_entity_name": "\"OpenAI\" OR \"Anthropic\" OR \"Google\" OR \"Microsoft\" OR \"Meta\" OR \"xAI\" OR \"Inflection AI\" OR \"Cohere\"",
  "search_in": "title_content,title_content_translated",
  "theme": "Tech",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "7d"
}
```

### Strategic Partnership Analysis
```json
{
  "q": "(partnership OR collaboration OR \"strategic alliance\" OR \"joint venture\") AND (\"artificial intelligence\" OR \"cloud computing\" OR blockchain OR quantum) AND (announced OR unveils OR launches)",
  "ORG_entity_name": "\"Microsoft\" OR \"OpenAI\" OR \"Google\" OR \"Amazon\" OR \"IBM\" OR \"Meta\" OR \"NVIDIA\"",
  "content_sentiment_min": 0.05,
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.75,
  "page_size": 1000,
  "from_": "14d"
}
```

### Emerging Tech Hub Monitoring
```json
{
  "q": "(\"tech hub\" OR \"innovation center\" OR \"AI lab\" OR \"research facility\") AND (opens OR launches OR expands OR \"billion investment\")",
  "LOC_entity_name": "\"Silicon Valley\" OR \"Austin\" OR \"Miami\" OR \"Dubai\" OR \"Singapore\" OR \"Bangalore\" OR \"Tel Aviv\" OR \"Toronto\"",
  "theme": "Tech",
  "search_in": "title_content,title_content_translated",
  "exclude_duplicates": true,
  "include_nlp_data": true,
  "clustering_enabled": true,
  "clustering_threshold": 0.7,
  "page_size": 1000,
  "from_": "30d"
}
```

## Key API Features Demonstrated

1. **Deal Size Filtering**: Queries include million/billion keywords to focus on $100M+ deals
2. **Innovation Detection**: Positive sentiment for breakthroughs and advancements
3. **Entity Variations**: Includes company variations (AWS/Amazon Web Services)
4. **Geographic Precision**: Tech hub locations for regional activity
5. **Exclusion Logic**: NOT operators to filter routine updates
6. **Opinion Filtering**: `is_opinion: false` for factual M&A reporting
7. **Strategic Clustering**: Different thresholds for deals vs. innovations
8. **Global Coverage**: Translation search for international deals

## Special Requirements Implementation

### Filtering for Strategic Deals Over $100M
```json
{
  "q": "(acquisition OR merger) AND (\"$100 million\" OR \"$200 million\" OR \"$300 million\" OR \"$400 million\" OR \"$500 million\" OR billion OR \"bn\" OR \"B valuation\")"
}
```

### Excluding Routine Updates
```json
{
  "q": "... NOT (\"product update\" OR \"feature announcement\" OR \"minor update\" OR \"bug fix\" OR \"version release\" OR \"quarterly results\" OR \"routine maintenance\")"
}
```

## Migration Notes from Quantexa

### Entity Prominence Alternative
```python
# Quantexa (with prominence scoring)
"aql": "entities:{{surface_forms:\"Google\" AND prominence:>=0.8}}"

# NewsCatcher (using title search and clustering)
{
  "q": "Google",
  "search_in": "title",  # Higher prominence in titles
  "clustering_threshold": 0.8,  # Group highly related articles
  "content_sentiment_min": 0.1  # Focus on positive/significant news
}
```

### Complex Boolean Conversion
```python
# Quantexa
"aql": "(text:\"acquisition\" OR text:\"merger\" OR text:\"AI breakthrough\") AND entities:{{surface_forms:\"Google\"}}"

# NewsCatcher
{
  "q": "(acquisition OR merger OR \"AI breakthrough\")",
  "ORG_entity_name": "\"Google\" OR \"Alphabet\""
}
```

## Recommended Implementation

### Daily Monitoring Dashboard

1. **High Priority Alerts** (Every hour)
   - M&A deals over $1B
   - Major AI breakthroughs
   - IPO announcements
   - Use page_size: 100 for quick scanning

2. **Strategic Intelligence** (Every 6 hours)
   - All M&A activity over $100M
   - VC funding rounds
   - Partnership announcements
   - Use page_size: 1000 for clustering

3. **Innovation Tracking** (Daily)
   - AI/ML breakthroughs
   - Cloud computing advances
   - Research publications
   - Aggregate with high clustering

4. **Competitive Analysis** (Weekly)
   - Startup acquisition patterns
   - Tech hub developments
   - Strategic partnership networks

## Performance Optimization

- **Title-First Search**: For high-prominence news, search in titles first
- **Smart Clustering**:
  - 0.7 for broad M&A monitoring
  - 0.75-0.8 for specific deals or innovations
  - Page size 1000 for maximum pattern detection
- **Entity Expansion**: Include all variations (Google/Alphabet, Meta/Facebook)
- **Time Windows**:
  - 24h for breaking M&A news
  - 7d for general monitoring
  - 30d for strategic analysis

## Sector-Specific Filters

### AI/ML Focus
```json
{
  "q": "(\"machine learning\" OR \"deep learning\" OR \"neural network\" OR transformer OR GPT OR \"computer vision\") AND (breakthrough OR paper OR research OR \"open source\")"
}
```

### Cloud Infrastructure Focus  
```json
{
  "q": "(\"data center\" OR \"edge computing\" OR \"hybrid cloud\" OR \"multi-cloud\" OR kubernetes OR \"infrastructure as code\") AND (acquisition OR investment OR expansion)"
}
```

---

*These queries leverage NewsCatcher's advanced Boolean logic and clustering to effectively replace Quantexa's prominence scoring while providing superior coverage of global tech M&A and innovation activity.*