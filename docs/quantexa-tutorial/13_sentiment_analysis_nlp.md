# Quantexa News API v6.1.0: Sentiment Analysis & NLP Features

## Overview

Quantexa News API v6.1.0 (powered by AYLIEN technology) provides multi-level sentiment analysis with document-level and entity-specific sentiment scoring. The system analyzes emotional tone using machine learning models optimized for news content.

**Sentiment Capabilities:**
- Document-level sentiment classification (title and body)
- Entity-Level Sentiment Analysis (ELSA)
- Confidence scoring for all predictions
- Multi-language sentiment processing
- Temporal sentiment trend analysis

## Sentiment Structure (Verified from Official Documentation)

### Document-Level Sentiment (Verified)
```json
{
  "sentiment": {
    "body": {
      "polarity": "negative",
      "score": 0.96
    },
    "title": {
      "polarity": "positive",
      "score": 0.45
    }
  }
}
```

### Entity-Level Sentiment (ELSA) - V3.1 Model (Verified)
```json
{
  "entities": [
    {
      "id": "Q312",
      "links": {
        "wikidata": "https://www.wikidata.org/wiki/Q312",
        "wikipedia": "https://en.wikipedia.org/wiki/Apple_Inc."
      },
      "overall_sentiment": {
        "polarity": "neutral",
        "confidence": 0.63
      },
      "overall_prominence": 0.98,
      "overall_frequency": 6,
      "body": {
        "sentiment": {
          "polarity": "neutral",
          "confidence": 0.75
        },
        "surface_forms": [
          {
            "text": "Apple",
            "frequency": 5,
            "mentions": [
              {
                "index": {
                  "start": 0,
                  "end": 5
                },
                "sentiment": {
                  "polarity": "positive",
                  "confidence": 0.77
                }
              }
            ]
          }
        ]
      }
    }
  ]
}
```

### Key Fields (Verified)
- **`polarity`**: positive, negative, or neutral classification
- **`score`** (document): Confidence score (0-1, higher = more confident)
- **`confidence`** (entity): Confidence score for entity sentiment
- **`overall_sentiment`**: Aggregated entity sentiment across all mentions

## Sentiment Calculation Method (From Official Documentation)

### Entity-Level Sentiment Algorithm
1. **Individual Predictions**: Model performs sentiment prediction for each entity mention
2. **Confidence Averaging**: Average confidence score calculated for each polarity
3. **Overall Selection**: Polarity with highest score selected as overall sentiment
4. **Tie-Breaking**: Positive > Negative > Neutral when scores are tied

## Sentiment Filtering (Verified Parameter Syntax)

### Document Sentiment Queries
```bash
# Positive articles only (verified parameter)
sentiment.body.polarity=positive

# High-confidence negative sentiment using AQL
aql=sentiment.body.polarity:negative AND sentiment.body.score:[0.8 TO 1.0]

# Multiple sentiment values
sentiment.body.polarity=neutral&sentiment.body.polarity=positive

# Title sentiment filtering (verified parameter)
sentiment.title.polarity=positive
```

### Entity Sentiment Queries (Verified Syntax)
```bash
# Positive sentiment about specific entity (verified from docs)
aql=entities:{{surface_forms:"Tesla" AND sentiment:positive}}

# Negative coverage of prominent entities  
aql=entities:{{sentiment:negative AND overall_prominence:>=0.7}}

# Entity with specific element and sentiment
aql=entities:{{surface_forms:"Apple" AND element:body AND sentiment:positive}}
```

### Confidence-Based Filtering
```bash
# High-confidence document sentiment only
aql=sentiment.body.score:[0.7 TO 1.0]

# Medium to high confidence range
aql=sentiment.body.score:[0.5 TO 1.0]
```

## Implementation Examples

### Python Sentiment Analysis (Updated Authentication)
```python
import requests
from datetime import datetime, timedelta

class QuantexaSentimentAnalyzer:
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
    
    def analyze_brand_sentiment(self, brand_name, days=30, prominence_threshold=0.6):
        """Analyze sentiment toward specific brand using verified entity syntax"""
        headers = self.get_headers()
        
        # Use verified entity syntax with sentiment
        aql = f'entities:{{surface_forms:"{brand_name}" AND overall_prominence:>={prominence_threshold}}}'
        
        response = requests.post(f'{self.base_url}/stories',
            headers=headers,
            data={
                'aql': aql,
                'published_at': f'[NOW-{days}DAYS TO NOW]',
                'per_page': 100
            }
        )
        
        if response.status_code != 200:
            self.handle_api_error(response)
            return {}
        
        stories = response.json()['stories']
        
        sentiment_stats = {
            'positive': {'count': 0, 'scores': [], 'entity_count': 0},
            'negative': {'count': 0, 'scores': [], 'entity_count': 0},
            'neutral': {'count': 0, 'scores': [], 'entity_count': 0}
        }
        
        for story in stories:
            # Document-level sentiment
            doc_sentiment = story.get('sentiment', {}).get('body', {})
            if doc_sentiment:
                polarity = doc_sentiment.get('polarity', 'neutral')
                score = doc_sentiment.get('score', 0)
                sentiment_stats[polarity]['count'] += 1
                sentiment_stats[polarity]['scores'].append(score)
            
            # Entity-level sentiment (V3.1 structure)
            for entity in story.get('entities', []):
                # Check if this entity matches our brand
                for surface_form in entity.get('body', {}).get('surface_forms', []):
                    if surface_form.get('text', '').lower() == brand_name.lower():
                        entity_sentiment = entity.get('overall_sentiment', {})
                        polarity = entity_sentiment.get('polarity', 'neutral')
                        confidence = entity_sentiment.get('confidence', 0)
                        sentiment_stats[polarity]['entity_count'] += 1
                        sentiment_stats[polarity]['scores'].append(confidence)
        
        # Calculate averages
        for sentiment in sentiment_stats:
            scores = sentiment_stats[sentiment]['scores']
            sentiment_stats[sentiment]['avg_confidence'] = sum(scores) / len(scores) if scores else 0
        
        return sentiment_stats
    
    def track_sentiment_trends(self, query_params, days=30, period='+1DAY'):
        """Track sentiment changes over time"""
        headers = self.get_headers()
        sentiments = ['positive', 'negative', 'neutral']
        trends = {}
        
        for sentiment in sentiments:
            data = query_params.copy()
            
            # Add sentiment filter using verified parameter syntax
            if 'aql' in data:
                data['aql'] = f"({data['aql']}) AND sentiment.body.polarity:{sentiment}"
            else:
                data['sentiment.body.polarity'] = sentiment
            
            data.update({
                'published_at': f'[NOW-{days}DAYS TO NOW]',
                'period': period
            })
            
            response = requests.post(f'{self.base_url}/time_series',
                headers=headers, data=data)
            
            if response.status_code == 200:
                trends[sentiment] = response.json()['time_series']
            else:
                self.handle_api_error(response)
                trends[sentiment] = []
        
        return trends
    
    def detect_sentiment_anomalies(self, entity_name, threshold_change=0.3, days=14):
        """Detect unusual sentiment changes"""
        # Get recent sentiment (last half of period)
        recent_sentiment = self.analyze_brand_sentiment(entity_name, days=days//2)
        
        # Get baseline sentiment (first half of period)
        headers = self.get_headers()
        baseline_data = {
            'aql': f'entities:{{surface_forms:"{entity_name}" AND overall_prominence:>=0.6}}',
            'published_at': f'[NOW-{days}DAYS TO NOW-{days//2}DAYS]',
            'per_page': 100
        }
        
        baseline_response = requests.post(f'{self.base_url}/stories',
            headers=headers, data=baseline_data)
        
        if baseline_response.status_code != 200:
            self.handle_api_error(baseline_response)
            return []
        
        # Process baseline data similar to recent sentiment
        baseline_stories = baseline_response.json()['stories']
        baseline_sentiment = self._process_sentiment_data(baseline_stories, entity_name)
        
        anomalies = []
        total_recent = sum(s['count'] for s in recent_sentiment.values())
        total_baseline = sum(s['count'] for s in baseline_sentiment.values())
        
        if total_recent > 0 and total_baseline > 0:
            for sentiment_type in ['positive', 'negative']:
                recent_ratio = recent_sentiment[sentiment_type]['count'] / total_recent
                baseline_ratio = baseline_sentiment[sentiment_type]['count'] / total_baseline
                
                change = recent_ratio - baseline_ratio
                
                if abs(change) > threshold_change:
                    anomalies.append({
                        'sentiment_type': sentiment_type,
                        'change': change,
                        'recent_ratio': recent_ratio,
                        'baseline_ratio': baseline_ratio,
                        'severity': 'high' if abs(change) > 0.5 else 'medium'
                    })
        
        return anomalies
    
    def _process_sentiment_data(self, stories, entity_name):
        """Process stories for sentiment data"""
        sentiment_stats = {
            'positive': {'count': 0},
            'negative': {'count': 0},
            'neutral': {'count': 0}
        }
        
        for story in stories:
            for entity in story.get('entities', []):
                for surface_form in entity.get('body', {}).get('surface_forms', []):
                    if surface_form.get('text', '').lower() == entity_name.lower():
                        entity_sentiment = entity.get('overall_sentiment', {})
                        polarity = entity_sentiment.get('polarity', 'neutral')
                        sentiment_stats[polarity]['count'] += 1
        
        return sentiment_stats
    
    def compare_entity_sentiment(self, entities, days=30):
        """Compare sentiment across multiple entities"""
        results = {}
        
        for entity in entities:
            sentiment_data = self.analyze_brand_sentiment(entity, days=days)
            
            total_mentions = sum(s['entity_count'] for s in sentiment_data.values())
            
            if total_mentions > 0:
                results[entity] = {
                    'total_mentions': total_mentions,
                    'positive_ratio': sentiment_data['positive']['entity_count'] / total_mentions,
                    'negative_ratio': sentiment_data['negative']['entity_count'] / total_mentions,
                    'sentiment_score': self._calculate_sentiment_score(sentiment_data)
                }
        
        return sorted(results.items(), key=lambda x: x[1]['sentiment_score'], reverse=True)
    
    def _calculate_sentiment_score(self, sentiment_data):
        """Calculate overall sentiment score (-1 to 1)"""
        total = sum(s['entity_count'] for s in sentiment_data.values())
        if total == 0:
            return 0
        
        positive_ratio = sentiment_data['positive']['entity_count'] / total
        negative_ratio = sentiment_data['negative']['entity_count'] / total
        
        return positive_ratio - negative_ratio
    
    def handle_api_error(self, response):
        """Handle API errors properly"""
        if response.status_code == 400:
            error_data = response.json()
            error_detail = error_data.get('errors', [{}])[0].get('detail', 'Bad request')
            raise ValueError(f"Bad request: {error_detail}")
        elif response.status_code == 401:
            raise ValueError("Authentication failed - refresh token or check credentials")
        elif response.status_code == 403:
            raise PermissionError("Feature not available on subscription plan")
        elif response.status_code == 422:
            error_data = response.json()
            error_detail = error_data.get('errors', [{}])[0].get('detail', 'Invalid parameters')
            raise ValueError(f"Parameter validation error: {error_detail}")
        elif response.status_code == 429:
            reset_time = response.headers.get('x-ratelimit-hit-reset', '0')
            raise Exception(f"Rate limit exceeded - retry after {reset_time}")
        elif response.status_code >= 500:
            raise Exception(f"Server error ({response.status_code}) - implement exponential backoff retry")
        else:
            raise Exception(f"Unexpected API error: {response.status_code}")

# Usage
analyzer = QuantexaSentimentAnalyzer('username', 'password', 'app_id')
brand_sentiment = analyzer.analyze_brand_sentiment('Tesla', days=30)
sentiment_trends = analyzer.track_sentiment_trends({'text': 'artificial intelligence'})
entity_comparison = analyzer.compare_entity_sentiment(['Apple Inc.', 'Microsoft', 'Google'])
```

### JavaScript Sentiment Tracking (Updated Authentication)
```javascript
class QuantexaSentimentTracker {
    constructor(username, password, appId) {
        this.username = username;
        this.password = password;
        this.appId = appId;
        this.baseURL = 'https://api.aylien.com/v6/news';
        this.authURL = 'https://api.aylien.com/v1/oauth/token';
        this.accessToken = null;
        this.tokenExpires = null;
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
            } else {
                throw new Error(`Authentication failed: ${response.status}`);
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
    
    async analyzeSentimentDistribution(queryParams, days = 30) {
        const sentiments = ['positive', 'negative', 'neutral'];
        const results = {};
        
        for (const sentiment of sentiments) {
            const headers = await this.getHeaders();
            
            const formData = new URLSearchParams({
                ...queryParams,
                'sentiment.body.polarity': sentiment,
                published_at: `[NOW-${days}DAYS TO NOW]`,
                per_page: 100
            });
            
            const response = await fetch(`${this.baseURL}/stories`, {
                method: 'POST',
                headers,
                body: formData
            });
            
            if (response.ok) {
                const data = await response.json();
                results[sentiment] = data.stories.length;
            } else {
                await this.handleApiError(response);
                results[sentiment] = 0;
            }
        }
        
        const total = Object.values(results).reduce((sum, count) => sum + count, 0);
        
        return {
            raw_counts: results,
            percentages: {
                positive: total > 0 ? (results.positive / total) * 100 : 0,
                negative: total > 0 ? (results.negative / total) * 100 : 0,
                neutral: total > 0 ? (results.neutral / total) * 100 : 0
            },
            sentiment_score: total > 0 ? (results.positive - results.negative) / total : 0
        };
    }
    
    async trackEntitySentiment(entityName, days = 30, interval = '+1DAY') {
        const sentiments = ['positive', 'negative', 'neutral'];
        const trends = {};
        
        for (const sentiment of sentiments) {
            const headers = await this.getHeaders();
            
            // Use verified entity sentiment syntax
            const aql = `entities:{{surface_forms:"${entityName}" AND sentiment:${sentiment}}}`;
            
            const formData = new URLSearchParams({
                aql: aql,
                published_at: `[NOW-${days}DAYS TO NOW]`,
                period: interval
            });
            
            const response = await fetch(`${this.baseURL}/time_series`, {
                method: 'POST',
                headers,
                body: formData
            });
            
            if (response.ok) {
                const data = await response.json();
                trends[sentiment] = data.time_series;
            } else {
                await this.handleApiError(response);
                trends[sentiment] = [];
            }
        }
        
        return this.calculateSentimentTrends(trends);
    }
    
    calculateSentimentTrends(sentimentData) {
        // Get all unique timestamps
        const allTimestamps = new Set();
        Object.values(sentimentData).forEach(series => {
            series.forEach(point => allTimestamps.add(point.published_at));
        });
        
        return Array.from(allTimestamps).sort().map(timestamp => {
            const positive = sentimentData.positive.find(p => p.published_at === timestamp)?.count || 0;
            const negative = sentimentData.negative.find(p => p.published_at === timestamp)?.count || 0;
            const neutral = sentimentData.neutral.find(p => p.published_at === timestamp)?.count || 0;
            
            const total = positive + negative + neutral;
            
            return {
                timestamp: timestamp,
                positive_count: positive,
                negative_count: negative,
                neutral_count: neutral,
                sentiment_score: total > 0 ? (positive - negative) / total : 0,
                total_volume: total
            };
        });
    }
    
    async detectSentimentSpikes(entityName, threshold = 2.0, days = 7) {
        const trends = await this.trackEntitySentiment(entityName, days, '+1HOUR');
        
        // Calculate baseline sentiment scores
        const sentimentScores = trends.map(point => point.sentiment_score);
        const avgSentiment = sentimentScores.reduce((sum, score) => sum + score, 0) / sentimentScores.length;
        const variance = sentimentScores.reduce((sum, score) => sum + Math.pow(score - avgSentiment, 2), 0) / sentimentScores.length;
        const stdDev = Math.sqrt(variance);
        
        if (stdDev === 0) return [];
        
        const spikes = trends.filter(point => {
            const zScore = Math.abs(point.sentiment_score - avgSentiment) / stdDev;
            return zScore > threshold && point.total_volume > 0;
        });
        
        return spikes.map(spike => ({
            timestamp: spike.timestamp,
            sentiment_score: spike.sentiment_score,
            volume: spike.total_volume,
            deviation: Math.abs(spike.sentiment_score - avgSentiment) / stdDev,
            type: spike.sentiment_score > avgSentiment ? 'positive_spike' : 'negative_spike'
        }));
    }
    
    async handleApiError(response) {
        if (response.status === 400) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Bad request';
            throw new Error(`Bad request: ${errorDetail}`);
        } else if (response.status === 401) {
            throw new Error('Authentication failed - check credentials');
        } else if (response.status === 403) {
            throw new Error('Feature not available on subscription plan');
        } else if (response.status === 422) {
            const errorData = await response.json();
            const errorDetail = errorData.errors?.[0]?.detail || 'Invalid parameters';
            throw new Error(`Parameter validation error: ${errorDetail}`);
        } else if (response.status === 429) {
            const resetTime = response.headers.get('x-ratelimit-hit-reset');
            throw new Error(`Rate limit exceeded - retry after ${resetTime}`);
        } else if (response.status >= 500) {
            throw new Error(`Server error (${response.status}) - retry request`);
        } else {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
    }
}

// Usage
const sentimentTracker = new QuantexaSentimentTracker('username', 'password', 'app_id');
const distribution = await sentimentTracker.analyzeSentimentDistribution({text: 'technology'});
const entityTrends = await sentimentTracker.trackEntitySentiment('Tesla');
const spikes = await sentimentTracker.detectSentimentSpikes('Apple Inc.', 2.0);
```

## Sentiment Analysis Best Practices (Updated)

### Confidence Thresholds
- **High Confidence (≥0.8)**: Use for critical business decisions
- **Medium Confidence (0.5-0.7)**: Suitable for trend analysis
- **Low Confidence (<0.5)**: Use with caution, consider manual review

### Entity vs Document Sentiment
- **Entity Sentiment (ELSA)**: More specific, ideal for brand monitoring
- **Document Sentiment**: Broader context, useful for topic analysis
- **Combined Analysis**: Use both for comprehensive understanding

### Query Optimization
```bash
# Efficient sentiment filtering with verified syntax
aql=sentiment.body.polarity:negative AND sentiment.body.score:[0.7 TO 1.0] AND published_at:[NOW-7DAYS TO NOW]

# Entity sentiment with prominence filtering
aql=entities:{{sentiment:negative AND overall_prominence:>=0.7}}
```

## Common Analysis Patterns (Updated)

### Brand Crisis Detection
```python
def detect_brand_crisis(analyzer, brand_name, threshold=-0.3):
    """Detect potential brand crisis through sentiment analysis"""
    
    # Get recent sentiment
    recent_sentiment = analyzer.analyze_brand_sentiment(brand_name, days=1)
    sentiment_score = analyzer._calculate_sentiment_score(recent_sentiment)
    
    if sentiment_score < threshold:
        return {
            'crisis_detected': True,
            'sentiment_score': sentiment_score,
            'negative_mentions': recent_sentiment['negative']['entity_count'],
            'recommended_action': 'immediate_review'
        }
    
    return {'crisis_detected': False}
```

### Competitive Sentiment Analysis (Verified Syntax)
```bash
# Compare competitor sentiment using verified entity syntax
aql=entities:{{surface_forms:("Apple Inc." OR "Samsung") AND sentiment:negative AND overall_prominence:>=0.7}}
```

## Error Handling (V6.1.0 Compliant)
```python
def handle_sentiment_errors(response):
    """Handle sentiment analysis specific errors"""
    if response.status_code == 422:
        error_data = response.json()
        detail = error_data.get('errors', [{}])[0].get('detail', '')
        if 'sentiment' in detail.lower():
            raise ValueError(f"Invalid sentiment parameter: {detail}")
        elif 'entities' in detail.lower():
            raise ValueError(f"Invalid entity sentiment syntax: {detail}")
```

## Next Steps

- **Integration Patterns**: Enterprise production best practices → [Document 14](14-integration-patterns-best-practices.md)
- **Comparative Analysis**: Framework for vendor evaluation → [Document 15](15-comparative-analysis-framework.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*