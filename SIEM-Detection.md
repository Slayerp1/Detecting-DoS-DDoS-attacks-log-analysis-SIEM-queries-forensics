# SIEM-Based DDoS Detection

## Splunk Queries

### Request Rate by IP
```spl
index=main
| stats count by clientip
| where count > 1000
| table clientip, count
```

### 503 Errors Timeline
```spl
index=main status=503
| timechart count span=1m
```

### Top Pages Under Attack
```spl
index=main status=503 OR status=500
| stats count by uri
| sort - count
```

### Geographic Distribution
```spl
index=main
| iplocation clientip
| stats count by Country
| where count > 100
```

### HTTP Flood Detection
```spl
index=main method=GET
| stats count as req_count by clientip, uri
| where req_count > 500 AND uri="/login.php"
```

### Slowloris Detection
```spl
index=main
| stats avg(response_time) as avg_time by clientip
| where avg_time > 30000
```

### Cache Bypass Pattern
```spl
index=main uri LIKE "/products?%"
| stats dc(uri) as unique_params by clientip
| where unique_params > 100
```

## ELK Stack Queries

### High Request Rate
```json
GET /logs/_search
{
  "query": {
    "range": { "@timestamp": {"gte": "now-5m"} }
  },
  "aggs": {
    "top_ips": {
      "terms": { "field": "source_ip", "size": 10 }
    }
  }
}
```

### Error Spike Detection
```json
GET /logs/_search
{
  "query": { "match": { "http_status": 503 } },
  "aggs": {
    "errors_over_time": {
      "date_histogram": { "field": "@timestamp", "interval": "1m" }
    }
  }
}
```

## Alert Rules

**Rule 1: High Request Rate**
```
Condition: IP sends > 1000 requests/min
Action: Alert severity HIGH
```

**Rule 2: 503 Error Spike**
```
Condition: 503 errors > 50% of requests
Action: Alert severity CRITICAL
```

**Rule 3: Suspicious User-Agent Flood**
```
Condition: curl user-agent > 500 requests/min
Action: Alert severity MEDIUM
```

