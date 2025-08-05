# Quantexa News API v6.1.0: Time-Based Analysis & Workflows

## Overview

The Time Series endpoint (`/v6/news/time_series`) aggregates story data over time periods, enabling trend analysis, volume tracking, and temporal pattern detection. It works with the same query parameters as the Stories endpoint but returns aggregated counts instead of individual articles.

**Base URL:** `https://api.aylien.com/v6/news/time_series`
**Methods:** GET, POST
**Use Cases:** Volume tracking, trend analysis, impact measurement, seasonal pattern detection

## Date Math Syntax (Verified)

### Basic Expressions
Date math uses `NOW` as the current time with arithmetic operations:

```bash
# Basic arithmetic
NOW-1DAY          # 24 hours ago
NOW-7DAYS         # 1 week ago
NOW-1MONTH        # 1 month ago
NOW+2HOURS        # 2 hours from now

# Range expressions
[NOW-7DAYS TO NOW]           # Last 7 days
[NOW-1MONTH TO NOW-1WEEK]    # 1 month ago to 1 week ago
[2024-01-01T00:00:00Z TO NOW] # Specific start date to now
```

### Time Units (Verified from Official Docs)
- **SECOND/SECONDS**: For precise timing
- **MINUTE/MINUTES**: Short-term analysis
- **HOUR/HOURS**: Hourly patterns
- **DAY/DAYS**: Daily trends
- **WEEK/WEEKS**: Weekly cycles  
- **MONTH/MONTHS**: Monthly patterns
- **YEAR/YEARS**: Long-term analysis

### Rounding Operations (Verified)
```bash
# Round to time boundaries
NOW/DAY           # Start of today
NOW-1WEEK/WEEK    # Start of last week
NOW/MONTH         # Start of current month

# Combined operations
NOW-1DAY/HOUR     # Start of hour, 1 day ago
NOW-7DAYS/DAY     # Start of day, 7 days ago
```

## Time Series Parameters (Verified)

### Core Parameters
```bash
# Time range (required)
published_at=[NOW-30DAYS TO NOW]

# Aggregation period (verified from OpenAPI spec)
period=+1DAY    # Daily buckets (default)
period=+1HOUR   # Hourly buckets
period=+1WEEK   # Weekly buckets

# All Stories endpoint filters work
text=artificial intelligence
language=en
sentiment.body.polarity=positive
```

### Aggregation Periods (Verified from OpenAPI Spec)
- **+1HOUR**: Hourly data points
- **+1DAY**: Daily aggregation (default)
- **+1WEEK**: Weekly summaries
- **+1MONTH**: Monthly totals
- **+6HOURS**: 6-hour intervals
- **+15MINUTES**: Fine-grained analysis

## Response Structure (Verified from OpenAPI Spec)

```json
{
  "time_series": [
    {
      "published_at": "2024-01-15T00:00:00Z",
      "count": 245,
      "sentiment": {
        "positive": 120,
        "neutral": 80,
        "negative": 45
      }
    },
    {
      "published_at": "2024-01-16T00:00:00Z", 
      "count": 189,
      "sentiment": {
        "positive": 95,
        "neutral": 70,
        "negative": 24
      }
    }
  ],
  "period": "+1DAY",
  "published_at.start": "2024-01-15T00:00:00Z",
  "published_at.end": "2024-01-31T23:59:59Z"
}
```

### Response Fields (Verified)
- **`published_at`**: Time bucket start (ISO 8601 format)
- **`count`**: Number of stories in this time period
- **`sentiment`**: Aggregated sentiment counts (positive/neutral/negative)
- **`period`**: Aggregation interval used

## Implementation Examples

### Python Time Series Analysis
```python
import requests
from datetime import datetime, timedelta

class QuantexaTimeSeriesAnalyzer:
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
    
    def get_volume_trend(self, query_params, days=30, period='+1DAY'):
        """Get story volume over time"""
        headers = self.get_headers()
        
        params = query_params.copy()
        params.update({
            'published_at': f'[NOW-{days}DAYS TO NOW]',
            'period': period
        })
        
        response = requests.post(
            f'{self.base_url}/time_series',
            headers=headers,
            data=params
        )
        
        if response.status_code == 200:
            return response.json()['time_series']
        return None
    
    def compare_entity_trends(self, entities, days=30):
        """Compare volume trends for multiple entities using correct syntax"""
        results = {}
        
        for entity in entities:
            # Use verified entity syntax
            entity_query = f'{{{{surface_forms:"{entity}" AND overall_prominence:>=0.6}}}}'
            trend_data = self.get_volume_trend({'entities': entity_query}, days=days)
            results[entity] = trend_data
        
        return results
    
    def detect_volume_spikes(self, query_params, threshold_multiplier=3.0, days=7):
        """Detect unusual volume spikes"""
        trend_data = self.get_volume_trend(query_params, days=days, period='+1HOUR')
        
        if not trend_data or len(trend_data) < 24:  # Need at least 24 hours of data
            return []
        
        # Calculate baseline (average of first 24 hours)
        baseline = sum(point['count'] for point in trend_data[:24]) / 24
        threshold = baseline * threshold_multiplier
        
        spikes = []
        for point in trend_data[24:]:
            if point['count'] > threshold:
                spikes.append({
                    'timestamp': point['published_at'],
                    'count': point['count'],
                    'baseline': baseline,
                    'multiplier': point['count'] / baseline
                })
        
        return spikes
    
    def get_sentiment_trends(self, query_params, days=14):
        """Track sentiment changes over time"""
        sentiments = ['positive', 'negative', 'neutral']
        results = {}
        
        for sentiment in sentiments:
            params = query_params.copy()
            params['sentiment.body.polarity'] = sentiment
            
            trend_data = self.get_volume_trend(params, days=days)
            results[sentiment] = trend_data
        
        return results

# Usage
analyzer = QuantexaTimeSeriesAnalyzer('username', 'password', 'app_id')
volume_data = analyzer.get_volume_trend({'text': 'artificial intelligence'})
entity_comparison = analyzer.compare_entity_trends(['Apple Inc.', 'Tesla'])
```

### JavaScript Temporal Analysis
```javascript
class QuantexaTemporalAnalyzer {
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
    
    async getTimeSeries(params, days = 30, period = '+1DAY') {
        const headers = await this.getHeaders();
        
        const timeSeriesParams = new URLSearchParams({
            ...params,
            published_at: `[NOW-${days}DAYS TO NOW]`,
            period: period
        });
        
        const response = await fetch(`${this.baseURL}/time_series`, {
            method: 'POST',
            headers,
            body: timeSeriesParams
        });
        
        if (response.ok) {
            const data = await response.json();
            return data.time_series;
        }
        return null;
    }
    
    async compareTopicTrends(topics, days = 30) {
        const results = {};
        
        for (const topic of topics) {
            const timeSeries = await this.getTimeSeries({
                text: topic
            }, days);
            
            results[topic] = timeSeries;
        }
        
        return results;
    }
    
    async getHourlyPattern(queryParams, days = 7) {
        const timeSeries = await this.getTimeSeries(queryParams, days, '+1HOUR');
        if (!timeSeries) return null;
        
        const hourlyTotals = new Array(24).fill(0);
        const hourlyCounts = new Array(24).fill(0);
        
        timeSeries.forEach(point => {
            const hour = new Date(point.published_at).getUTCHours();
            hourlyTotals[hour] += point.count;
            hourlyCounts[hour]++;
        });
        
        // Calculate average for each hour
        return hourlyTotals.map((total, hour) => ({
            hour: hour,
            average: hourlyCounts[hour] > 0 ? total / hourlyCounts[hour] : 0
        }));
    }
    
    calculateTrendDirection(timeSeriesData, periods = 7) {
        if (!timeSeriesData || timeSeriesData.length < periods * 2) return null;
        
        const recent = timeSeriesData.slice(-periods);
        const previous = timeSeriesData.slice(-(periods * 2), -periods);
        
        const recentAvg = recent.reduce((sum, point) => sum + point.count, 0) / periods;
        const previousAvg = previous.reduce((sum, point) => sum + point.count, 0) / periods;
        
        const change = ((recentAvg - previousAvg) / previousAvg) * 100;
        
        return {
            direction: change > 5 ? 'increasing' : change < -5 ? 'decreasing' : 'stable',
            change_percent: change,
            recent_average: recentAvg,
            previous_average: previousAvg
        };
    }
}

// Usage
const analyzer = new QuantexaTemporalAnalyzer('username', 'password', 'app_id');
const trends = await analyzer.compareTopicTrends(['AI', 'machine learning']);
```

## Common Analysis Patterns (Updated with Correct Syntax)

### Volume Trend Analysis
```bash
# Daily volume for brand mentions using verified entity syntax
entities={{surface_forms:"Tesla" AND overall_prominence:>=0.65}}&published_at=[NOW-30DAYS TO NOW]&period=+1DAY
```

### Sentiment Trend Tracking
```bash
# Positive sentiment trend for topic
text=artificial intelligence&sentiment.body.polarity=positive&published_at=[NOW-14DAYS TO NOW]&period=+1DAY
```

### Event Impact Analysis
```bash
# Coverage around specific event
published_at=[2024-01-15T00:00:00Z TO 2024-01-17T23:59:59Z]&period=+1HOUR&text=product launch
```

### Competitive Monitoring
```bash
# Compare competitor coverage volumes using AQL
aql=(entities:{{surface_forms:"Apple Inc."}}) OR (entities:{{surface_forms:"Samsung"}})&published_at=[NOW-7DAYS TO NOW]&period=+1DAY
```

## Performance Optimization

### Query Efficiency
- **Limit Time Ranges**: Shorter periods improve response times
- **Appropriate Periods**: Match aggregation period to analysis needs
- **Combine Filters**: Use entity/category filters to reduce data volume
- **Use POST Method**: For complex queries with many parameters

### Data Processing
- **Client-Side Aggregation**: For custom time buckets, aggregate on client
- **Caching Strategy**: Cache time series data for frequently accessed trends
- **Batch Processing**: Use longer periods (+1WEEK) for historical analysis

## Advanced Workflows

### Anomaly Detection
```python
def detect_anomalies(time_series_data, threshold_stdev=2.0):
    """Detect statistical anomalies in time series"""
    import statistics
    
    if not time_series_data or len(time_series_data) < 2:
        return []
    
    counts = [point['count'] for point in time_series_data]
    mean_count = statistics.mean(counts)
    stdev_count = statistics.stdev(counts) if len(counts) > 1 else 0
    
    if stdev_count == 0:
        return []
    
    anomalies = []
    for point in time_series_data:
        z_score = (point['count'] - mean_count) / stdev_count
        if abs(z_score) > threshold_stdev:
            anomalies.append({
                'timestamp': point['published_at'],
                'count': point['count'],
                'z_score': z_score,
                'type': 'spike' if z_score > 0 else 'drop'
            })
    
    return anomalies
```

### Seasonal Pattern Analysis
```python
def analyze_weekly_patterns(time_series_data):
    """Identify day-of-week patterns"""
    from datetime import datetime
    
    if not time_series_data:
        return []
    
    daily_totals = [0] * 7  # Monday=0, Sunday=6
    daily_counts = [0] * 7
    
    for point in time_series_data:
        try:
            date_obj = datetime.fromisoformat(point['published_at'].replace('Z', '+00:00'))
            day_of_week = date_obj.weekday()
            daily_totals[day_of_week] += point['count']
            daily_counts[day_of_week] += 1
        except (ValueError, KeyError):
            continue
    
    return [{
        'day': ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'][i],
        'average': daily_totals[i] / daily_counts[i] if daily_counts[i] > 0 else 0
    } for i in range(7)]
```

## Time Zone Considerations

### API Time Zone
- All timestamps are in UTC (Coordinated Universal Time)
- Date math operations use UTC
- Client applications handle local time zone conversion

### Local Time Analysis
```javascript
// Convert UTC to local time for display
function convertToLocalTime(utcTimestamp) {
    return new Date(utcTimestamp).toLocaleString();
}

// Adjust for business hours analysis
function filterBusinessHours(timeSeriesData, timezone = 'America/New_York') {
    if (!timeSeriesData) return [];
    
    return timeSeriesData.filter(point => {
        try {
            const localTime = new Date(point.published_at).toLocaleString('en-US', {
                timeZone: timezone,
                hour12: false
            });
            const hour = parseInt(localTime.split(' ')[1].split(':')[0]);
            return hour >= 9 && hour <= 17; // 9 AM to 5 PM
        } catch (error) {
            return false;
        }
    });
}
```

## Error Handling

### Common Time Series Errors
```json
{
  "errors": [
    {
      "code": "KB422",
      "detail": "Invalid period format. Use format like +1DAY, +2HOURS",
      "id": "time_series_invalid_period",
      "status": 422,
      "title": "Unprocessable Entity"
    }
  ]
}
```

### Validation Checklist
- [ ] Verify period format: `+{number}{UNIT}` (e.g., +1DAY, +2HOURS)
- [ ] Check date math syntax: `NOW-7DAYS`, `[NOW-1WEEK TO NOW]`
- [ ] Ensure time ranges are reasonable (not too broad)
- [ ] Use POST method for complex queries
- [ ] Handle null/empty responses gracefully

## Next Steps

- **Advanced Analytics**: Multi-endpoint analytical workflows → [Document 10](10-advanced-analytics-endpoints.md)
- **Multi-Language Coverage**: Navigate international content → [Document 11](11-multilanguage-global-coverage.md)
- **Source Management**: Master publisher-based filtering → [Document 12](12-source-management-filtering.md)

---

*Part of the Quantexa News API v6.1.0 Tutorial Guide Series*