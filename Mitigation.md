# DDoS Mitigation Strategies

## Application Level

### Input Validation
```
Limit search query to 50 chars
Limit results to 100 items max
Validate all user input
```

### CAPTCHA Challenges
- Human-only verification
- Blocks bots automatically
- JavaScript challenges (silent)

---

## Infrastructure Level

### Content Delivery Network (CDN)
**How it helps:**
- Cache content at edge servers
- Absorb attack traffic
- Load balancing
- DDoS filtering built-in

**Example:** 16 TB attack absorbed by Cloudflare

### Web Application Firewall (WAF)
```
Rule: /login.php max 5 requests/minute
If exceeded: BLOCK IP for 1 hour
Or: Challenge with CAPTCHA
```

### Rate Limiting
```
Per IP:        5 requests/sec
Per endpoint:  100 requests/min
Per user:      10 requests/sec
```

---

## Attack Evasion Techniques

### Bypassing Rate Limiting
- Random query parameters: `/products?a=123`
- Rotating IPs from botnet
- Distributed timing (not all at once)
- Varied user-agents

### Cache Bypass
Normal: `/products` (cached)
Attack: `/products?cache_bypass=rand123` (forces origin)

---

## Defense Layers

```
Layer 1: CDN (absorb traffic)
Layer 2: WAF (filter malicious)
Layer 3: Rate limiting (per IP/user)
Layer 4: CAPTCHA (verify human)
Layer 5: App validation (secure code)
```

---

## Case Studies

**Google:** Mitigated 398M req/sec (2023)
**Cloudflare:** Mitigated 11.5 Tbps attack (largest ever)
**Microsoft:** Responded to Azure DDoS with 2023 attack

