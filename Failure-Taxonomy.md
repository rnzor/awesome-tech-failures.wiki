# Failure Taxonomy

This project uses a shared taxonomy so failures can be compared, searched, and analyzed consistently.

A single incident may involve **multiple failure types**, but every case should clearly identify the *primary* one.

---

## Failure Types

### Outage
Loss of availability or severe degradation of a service.

**Includes**
- Full service downtime
- Partial regional outages
- Severe performance degradation

**Common causes**
- Configuration errors
- Capacity exhaustion
- Dependency failures
- Bad deploys

---

### Security Incident
Unauthorized access, data exposure, or abuse of systems.

**Includes**
- Data breaches
- Credential leaks
- Privilege escalation
- Supply-chain attacks

**Note**
A security incident may *also* cause an outage or data loss.

---

### Data Loss
Permanent or semi-permanent loss of data.

**Includes**
- Deleted production data
- Corrupted backups
- Irrecoverable storage failures

**Does NOT include**
- Temporary unavailability with full recovery

---

### Decision Failure
Failures primarily caused by **human or organizational decisions**, not technical bugs.

**Examples**
- Ignoring known risks
- Shipping under pressure
- Bad incentive structures
- Strategic misjudgments

Often visible only *after* the fact.

---

### Organizational Failure
Failures caused by team structure, communication, or culture.

**Includes**
- Broken ownership
- Lack of incident response process
- Poor handoffs
- Management pressure overriding safety

Usually invisible in dashboards, obvious in postmortems.

---

### Scaling Failure
Systems that worked at small scale but failed as usage grew.

**Includes**
- Cost explosions
- Latency collapse under load
- Unplanned infra limits

Often predictable in hindsight.

---

### AI Failure
Failures involving ML/AI systems behaving incorrectly or harmfully.

**Includes**
- Hallucinations causing real-world impact
- Automation without human oversight
- Training data leakage
- Misaligned incentives in AI deployment

---

## Tagging Rules
- Use **lowercase** tags
- Prefer existing tags over inventing new ones
- If unsure, discuss in **Taxonomy & Structure** before adding new categories

Related:
- [[Severity Levels]]
- [[Failure Patterns]]

