# DoS/DDoS Fundamentals

## What is Denial-of-Service?

**DoS Attack:** Single attacker floods website causing unavailability

**DDoS Attack:** Multiple compromised machines (botnet) flood target

### Impact
- Website unavailable for hours
- Lost revenue from ecommerce
- Customer frustration & trust loss
- Reputational damage

## Attack Layers

**Layer 7 (Application):** HTTP flood, Slowloris, cache bypass
**Layer 4 (Transport):** SYN flood, UDP flood
**Layer 3 (Network):** ICMP flood, DNS amplification

**Focus:** Layer 7 (Application layer attacks)

## DoS vs DDoS

| Aspect | DoS | DDoS |
|--------|-----|------|
| Source | Single attacker | Multiple bots |
| Power | Limited by 1 PC | Scalable to millions |
| Detection | Single IP | Many IPs |
| Mitigation | IP block | Rate limiting, CDN |

## Attack Objectives

```
Financial Loss:    Disrupt e-commerce sales
Extortion:         Demand ransom to stop
Hacktivism:        Political/social protest
Distraction:       While conducting other attack
Competition:       Disrupt rival's service
Denial of Wallet:  Force AWS costs up
Reputation:        Damage customer trust
```

## Real Examples

**BBC 2015:** New Year's Eve DDoS, offline hours
**Microsoft 2023:** Azure/OneDrive/Outlook DDoS, Anonymous Sudan
**Google 2023:** 398 million req/sec attack mitigated
**Cloudflare:** 11.5 Tbps attack mitigated (largest ever)

