# DDoS Attack Types

## HTTP Flood
Attacker sends massive legitimate-looking HTTP requests

```
GET /login.php HTTP/1.1
GET /login.php HTTP/1.1
GET /login.php HTTP/1.1
...1000 times in 1 second
```

**Detection:** Spike in GET/POST to resource-heavy endpoints
**Example:** 10,000 requests/sec to /login

---

## Slowloris
Send incomplete/partial HTTP requests slowly to exhaust connections

```
GET / HTTP/1.1
Host: target.com
... wait 30 seconds before sending more ...
... wait another 30 seconds ...
```

**Detection:** 
- Connection count spike
- Slow, incomplete requests
- Server timeout increase

---

## Cache Bypass
Append random query to bypass CDN caching

```
Normal (cached):   /products
Bypassed:          /products?a=random123
                   /products?b=xyz789
```

Forces origin server to process each request

**Detection:** Random query parameters on cached pages

---

## Oversized Query
Send massive, resource-intensive requests

```
GET /search?query=aaaaaa....(10MB)...aaaa
GET /products?limit=999999999
```

**Detection:** Abnormally large request sizes

---

## Login/Form Abuse
Flood authentication endpoints

```
POST /login 1000x/sec with random credentials
POST /reset-password 1000x/sec
POST /register 1000x/sec
```

**Detection:** Failed auth spike (401, 403 errors)

