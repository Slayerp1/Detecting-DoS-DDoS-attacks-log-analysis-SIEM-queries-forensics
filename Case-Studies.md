# Real-World DDoS Case Studies

## BBC 2015 DDoS Attack

**Date:** New Year's Eve 2015  
**Target:** BBC.co.uk  
**Attacker:** New World Hacking  
**Duration:** Several hours  
**Impact:** Website completely unavailable  

**Timeline:**
```
- BBC site took down for New Year's Eve broadcast coverage
- Users couldn't access news articles
- Readers received timeout/error messages
- Attacker claimed it was just testing their capabilities
```

**Lessons:**
- Major organizations vulnerable to DDoS
- Even well-resourced sites can go down
- Holiday events can be specific targets

---

## Microsoft Azure 2023 DDoS

**Date:** 2023  
**Targets:** Azure, OneDrive, Outlook  
**Attacker:** Anonymous Sudan (hacktivist)  
**Attack Methods:** HTTP flood, Slowloris  
**Impact:** Widespread outages  

**What Happened:**
```
Layer 7 DDoS targeting application level
HTTP flood on web services
Slowloris exhausting connections
Global impact on Microsoft services
Multiple services affected simultaneously
```

**Defense Response:**
```
Activated CDN protection
Deployed WAF rules
Rate limiting implemented
Distributed load across regions
```

**Lessons:**
- Even tech giants vulnerable
- Layer 7 attacks effective
- Multi-service coordination possible
- Motivation: hacktivism (political statement)

---

## Key Takeaways

Both attacks demonstrate:
- DDoS remains viable attack vector
- Well-organized attackers effective
- Detection through logs critical
- Mitigation infrastructure necessary
- Rapid response essential

