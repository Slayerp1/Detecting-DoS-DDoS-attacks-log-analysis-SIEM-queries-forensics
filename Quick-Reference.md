# Web DDoS Detection - Quick Reference

## Detection Indicators

### High Request Rate
```
10.10.10.100 → 1000 GET /login
Indicator: Resource-heavy page flooded
Target: /login, /search, /api
Response: 503 Service Unavailable
```

### Burst Timestamps
```
50 requests in 1 second to same page
Pattern: All requests within same second
Tool: curl, wget, Python scripts
```

### Suspicious User-Agents
```
curl/7.6.88
wget/1.20.3
python-urllib/3.x
Indication: Automated/botnet traffic
```

### Geographic Anomalies
```
Requests from worldwide IPs simultaneously
Normal: 2-3 regions
DDoS: 50+ countries
Indication: Botnet attack
```

### Server Errors Spike
```
503 Service Unavailable spike
500 Internal Server Error increase
Indication: Resources exhausted
```

## Log Analysis Commands

```bash
# Count requests per IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# Find requests to /login
grep "/login" access.log | wc -l

# Count by User-Agent
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn

# Find 503 errors
grep " 503 " access.log | wc -l

# Requests per second
awk '{print $4}' access.log | cut -d: -f4 | sort | uniq -c

# Top requested pages
awk '{print $7}' access.log | sort | uniq -c | sort -rn

# IPs with 100+ requests
awk '{print $1}' access.log | sort | uniq -c | awk '$1 > 100'
```

## SIEM Queries

### Splunk - High Request Rate
```spl
index=main 
| stats count by clientip, uri 
| where count > 100
| table clientip, uri, count
```

### Splunk - 503 Errors
```spl
index=main status=503
| timechart count
```

### ELK - Geographic Anomaly
```json
GET /logs/_search
{
  "aggs": {
    "geo_dist": {
      "terms": { "field": "geoip.country_name" }
    }
  }
}
```

## Attack Pattern Recognition

| Pattern | Normal | DDoS |
|---------|--------|------|
| Requests/second | < 10 | > 1000 |
| Top page | /index | /login, /api |
| User-Agent | Firefox, Chrome | curl, wget |
| IPs | Few regions | Worldwide |
| Errors | < 1% | > 50% |

