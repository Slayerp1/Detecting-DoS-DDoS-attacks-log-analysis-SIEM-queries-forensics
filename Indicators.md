# DDoS Indicators & Red Flags

## Request Rate Indicators

```
Normal:         1-10 requests/sec
Suspicious:     100+ requests/sec
Critical:       1000+ requests/sec
```

## Target Endpoint Patterns

**Commonly Targeted (Resource-Heavy):**
```
/login           - Database queries, auth checks
/search          - Complex DB queries
/api/*           - Dynamic content, processing
/register        - DB writes, validation
/cart            - Session, inventory checks
/contact         - DB writes, email triggers
```

**Less Targeted (Static):**
```
/index.html      - Cached, minimal processing
/about.html      - Static content
/images/         - Already cached by CDN
```

## IP Address Patterns

```
Normal:   2-3 geographic regions, consistent IPs
DDoS:     50+ countries simultaneously
          Different IP each request (botnet)
          Rapid IP rotation
```

## Error Code Patterns

```
Normal:   200 OK (90%), 404 Not Found (5%), Others (5%)
DDoS:     200 OK increasing, then 503 spike
          503 Service Unavailable (server exhausted)
          500 Internal Server Error (processes crashed)
```

## User-Agent Red Flags

```
Suspicious:
- curl/7.x.x (command line tool)
- wget/1.x.x (download utility)
- python-urllib (Python script)
- Missing/blank user-agent
- Outdated agents (IE 6.0)

Normal:
- Mozilla/5.0 (Chrome/Firefox/Safari)
- Real browser identifiers
```

## Traffic Characteristics

```
Burst Pattern:     Many requests in same second
Steady Pattern:    Even distribution over time
Legitimate:        Steady, varies by time of day
Attack:            Sudden spikes, unnatural timing
```

