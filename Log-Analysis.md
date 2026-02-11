# Log Analysis for DDoS Detection

## Apache Log Format
```
10.10.10.100 - - [23/Jul/2025:14:30:10] "GET /login.php HTTP/1.1" 200 1234 "-" "curl/7.68.0"
│              │ │                        │                          │   │              │
└─ Client IP   │ └─ Timestamp             └─ Request                 │   └─ User-Agent
               └─ (empty fields)          Status Code───────────────┘
                                          Response Size
```

## Attack Signature in Logs

```
14:30:10 10.10.10.100 GET /login.php 200
14:30:10 10.10.10.100 GET /login.php 200
14:30:10 10.10.10.100 GET /login.php 200  ← Multiple requests same second
14:30:10 10.10.10.100 GET /login.php 200
14:30:10 10.10.10.100 GET /login.php 200
...repeated 1000 times in 1 second...
14:30:11 10.10.10.101 GET /login.php 503  ← Server overwhelmed
14:30:11 10.10.10.102 GET /index.php 503
14:30:11 normal_user GET /about.php 503   ← Legitimate users affected
```

## Analysis Commands

```bash
# Requests per IP per second
awk '{print $4, $1}' access.log | cut -d: -f4 | sort | uniq -c | awk '$1 > 100'

# Top 10 IPs
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Requests to /login
grep "/login" access.log | wc -l

# User-Agent distribution
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn

# Response code distribution
awk '{print $9}' access.log | sort | uniq -c

# Requests over time
awk '{print $4}' access.log | cut -d: -f1-3 | sort | uniq -c
```

## Normal vs Attack

```
NORMAL:
- Few requests per second (< 10)
- Mix of pages (/index, /about, /products)
- Mix of user-agents (Chrome, Firefox, Safari)
- 200/404/301 responses
- Spread across multiple IPs in 2-3 regions

ATTACK:
- 1000+ requests per second
- Single page (/login, /api, /search)
- Same user-agent (curl, wget)
- 200 then 503 responses
- Single IP or same botnet range
```

