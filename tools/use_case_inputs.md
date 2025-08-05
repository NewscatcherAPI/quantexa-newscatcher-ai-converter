# Use Case Inputs - Proven Examples

These are the exact inputs used to generate the example outputs in [docs/use-cases/](../docs/use-cases/). Copy these formats to test the conversion tool or as templates for your own use cases.

## Use Case 1: Financial Services Risk Monitoring

```
Use Case: "Monitor financial crime and regulatory compliance issues affecting banks and fintech companies"
Current Quantexa: aql=text:"money laundering" AND entities:{{surface_forms:"JPMorgan Chase"}} AND sentiment.body.polarity:negative
Keywords: "money laundering, sanctions violations, AML, compliance fine, regulatory action, financial crime"
Industries: "Banking, Fintech, Financial Services"
Geographic Focus: "Global, especially US and EU"
```

**Generated Output**: [01-financial-risk-queries.md](../docs/use-cases/01-financial-risk-queries.md)

---

## Use Case 2: Supply Chain Disruption Intelligence

```
Use Case: "Track supply chain disruptions and logistics issues for manufacturing companies"
Current Quantexa: None provided
Keywords: "supply chain disruption, logistics delay, shipping crisis, port congestion, semiconductor shortage, raw materials shortage"
Industries: "Manufacturing, Automotive, Electronics"
Geographic Focus: "Global supply chains, focus on Asia-Pacific manufacturing hubs"
Special Requirements: "Need to exclude routine shipping news, focus on actual disruptions"
```

**Generated Output**: [02-supply-chain-queries.md](../docs/use-cases/02-supply-chain-queries.md)

---

## Use Case 3: ESG & Sustainability Reputation Monitoring

```
Use Case: "Monitor ESG controversies and sustainability issues for Fortune 500 companies"
Current Quantexa: aql=(text:"ESG" OR text:"sustainability") AND categories:{{taxonomy:aylien AND id:"ay.business"}} AND entities:{{type:"Organization"}}
Keywords: "ESG controversy, greenwashing, carbon emissions scandal, diversity issues, sustainability report, environmental violation"
Industries: "Energy, Consumer Goods, Technology"
Languages: "English, German, French"
Geographic Focus: "North America, Europe"
```

**Generated Output**: [03-esg-sustainability-queries.md](../docs/use-cases/03-esg-sustainability-queries.md)

---

## Use Case 4: Pharmaceutical R&D & Regulatory Intelligence

```
Use Case: "Track drug approvals, clinical trial results, and regulatory decisions for biotech companies"
Current Quantexa: aql=text:"FDA approval" OR text:"clinical trial" AND entities:{{surface_forms:"Pfizer" OR surface_forms:"Moderna" OR surface_forms:"Johnson & Johnson"}}
Keywords: "FDA approval, clinical trial results, drug recall, pharmaceutical patent, biotech merger, regulatory approval"
Industries: "Pharmaceuticals, Biotechnology, Healthcare"
Companies of Interest: "Pfizer, Moderna, Johnson & Johnson, Novartis, Roche"
Geographic Focus: "US, EU regulatory jurisdictions"
```

**Generated Output**: [04-pharma-regulatory-queries.md](../docs/use-cases/04-pharma-regulatory-queries.md)

---

## Use Case 5: Technology Sector M&A and Innovation Tracking

```
Use Case: "Monitor mergers, acquisitions, and major technology developments in AI and cloud computing sectors"
Current Quantexa: aql=(text:"acquisition" OR text:"merger" OR text:"AI breakthrough") AND entities:{{surface_forms:"Google" AND prominence:>=0.8}}
Keywords: "merger and acquisition, AI breakthrough, cloud computing, tech startup acquisition, IPO, venture capital funding, artificial intelligence"
Industries: "Technology, Software, AI/ML, Cloud Services"
Companies of Interest: "Google, Microsoft, Amazon, Meta, OpenAI, Anthropic"
Geographic Focus: "Silicon Valley, global tech hubs"
Special Requirements: "Focus on strategic deals over $100M, exclude routine product updates"
```

**Generated Output**: [05-tech-ma-innovation-queries.md](../docs/use-cases/05-tech-ma-innovation-queries.md)

---

## Input Format Template

Use this structure for your own conversion requests:

```
Use Case: "[Brief description of what you want to monitor]"
Current Quantexa: [Your existing AQL query, or "None provided"]
Keywords: "[Key terms separated by commas]"
Industries: "[Target industries]"
Companies of Interest: "[Specific companies to track]" (optional)
Languages: "[Target languages]" (optional)
Geographic Focus: "[Countries/regions of interest]"
Special Requirements: "[Any specific filtering or exclusion needs]" (optional)
```

## How to Use These Inputs

### Step 1: Set Up Your AI Assistant

1. Load the system prompt: [tools/query-converter-prompt.md](../tools/query-converter-prompt.md)
2. Attach the API comparison: [reference/quantexa-newscatcher-api-comparison.md](../reference/quantexa-newscatcher-api-comparison.md)
3. (Optional) Add relevant Quantexa API docs from [docs/quantexa-tutorial/](../docs/quantexa-tutorial/)

### Step 2: Copy and Modify

1. Choose the test case most similar to your needs
2. Modify the input parameters to match your requirements
3. Paste into your AI assistant conversation

### Step 3: Validate Results

1. Review the generated NewsCatcher queries
2. Check JSON syntax and entity parameter formatting
3. Test with NewsCatcher API before production use

## Why These Examples Work

### ✅ **Complete Context**

- Clear use case description
- Specific industry focus
- Defined geographic scope
- Explicit filtering requirements

### ✅ **Business Value**

- Each addresses real business problems
- Regulatory compliance and risk management focus
- Competitive intelligence applications

### ✅ **Technical Complexity**

- Range from simple keyword monitoring to complex entity analysis
- Various sentiment analysis requirements
- Different geographic and temporal scopes

### ✅ **Proven Results**

- All generated working NewsCatcher v3 implementations
- Proper JSON escaping and entity handling
- Production-ready configuration examples
