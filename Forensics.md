# DDoS Forensics & Timeline Reconstruction

## Evidence Collection

```bash
# Collect all logs during attack period
tail -n 50000 access.log > attack_period.log

# Extract IPs involved
grep "14:30" access.log | awk '{print $1}' | sort -u > attacker_ips.txt

# Calculate requests per second
awk '{print $4}' access.log | cut -d: -f4 | sort | uniq -c | sort -rn
```

## Timeline Creation

```
14:29:00 - Normal traffic (5 req/sec)
14:30:00 - First surge detected (100 req/sec)
14:30:05 - Multiple IPs joining attack
14:30:10 - Peak attack (5000 req/sec)
14:30:15 - Server starts returning 503
14:30:30 - Service unavailable
14:31:00 - Attack continues
14:32:00 - Attack ceases suddenly
14:32:15 - Service recovery begins
```

## Analysis Steps

1. **Identify Attack Window**
   - When did it start?
   - When did it end?
   - Duration?

2. **Extract Attacker IPs**
   - How many unique IPs?
   - Geographic distribution?
   - Botnet patterns?

3. **Target Endpoints**
   - Which pages attacked?
   - Why those pages?
   - Resource intensity?

4. **Request Characteristics**
   - User-agent patterns?
   - Request sizes?
   - Query parameters?

5. **Impact Assessment**
   - Downtime duration?
   - Legitimate users affected?
   - Lost revenue?

