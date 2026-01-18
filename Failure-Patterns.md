# Failure Patterns

Failure patterns are recurring ways systems break — across companies, stacks, and decades.

This section documents those patterns so failures can be recognized **before** they happen again.

Each pattern should link to multiple real cases.

---

## Common Patterns

### Configuration Drift
Small configuration changes accumulate until the system behaves unpredictably.

**Signals**
- Manual config changes
- No config diff visibility
- Inconsistent environments

---

### Single Point of Failure
A component whose failure brings down the entire system.

**Signals**
- No redundancy
- No failover testing
- “This never goes down” assumptions

---

### Inadequate Observability
Failures last longer because teams can’t see what’s happening.

**Signals**
- Missing metrics
- No alerts or noisy alerts
- Slow root cause identification

---

### Incentive Misalignment
Systems fail because people are rewarded for the wrong outcomes.

**Signals**
- Shipping speed over safety
- Cost cutting over resilience
- KPIs disconnected from user impact

---

### Automation Without Oversight
Automated systems act without sufficient human control.

**Signals**
- No manual kill switch
- Blind trust in models or scripts
- No rollback strategy

---

### Scaling Assumptions
Systems designed for small scale collapse under growth.

**Signals**
- Hardcoded limits
- Linear assumptions
- Cost explosions

---

## Adding New Patterns
- Patterns must appear in **multiple cases**
- Give them clear names
- Describe early warning signs
- Link supporting cases

Related:
- [[Failure Taxonomy]]
- [[How to Write a Good Case]]

