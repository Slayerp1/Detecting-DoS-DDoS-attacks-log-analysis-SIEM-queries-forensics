# Network Traffic Analysis

## Wireshark Filters

```
# HTTP GET requests
http.request.method == "GET"

# Requests to /login
http.request.uri contains "/login"

# Specific IP
ip.src == 10.10.10.100

# Status code 503
http.response.code == 503

# POST requests
http.request.method == "POST"

# All to one server
ip.dst == 192.168.1.100
```

## What to Look For

**DDoS Attack Pattern:**
```
[Packet 1] 10.10.10.100 → server GET /login
[Packet 2] 10.10.10.100 → server GET /login (same source port)
[Packet 3] 10.10.10.100 → server GET /login (consecutive)
...repeated instantly...
[Response] server → clients 503 Service Unavailable
```

**Slowloris Pattern:**
```
[Packet 1] client → server GET / HTTP/1.1\r\nHost: target\r\n
[Wait 30 seconds]
[Packet 2] client → server X-Slow: 1\r\n
[Wait 30 seconds]
[Packet 3] client → server X-Slow: 2\r\n
```

## Timeline Analysis

1. **Before Attack:** Normal traffic pattern
2. **Attack Start:** Sudden spike from single/few IPs
3. **Propagation:** More IPs join (botnet)
4. **Peak:** Maximum requests/sec
5. **Impact:** 503 errors increase
6. **Attack End:** Traffic drops suddenly
7. **Recovery:** Service slowly restores

