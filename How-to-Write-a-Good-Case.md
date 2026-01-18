# How to Write a Good Case

Each case should document a **specific, real-world failure** with enough detail that others can learn from it.

The goal is understanding systems and decisions — not blaming individuals.

---

## Required Sections

### Summary
A short, factual overview of what happened and why it matters.

---

### Timeline
Key events in chronological order.

- What triggered the incident
- Detection
- Mitigation
- Resolution

---

### Impact
What actually broke.

- Users affected
- Data or money lost
- Duration
- Secondary effects

---

### Root Cause
The underlying technical or organizational cause.

Avoid:
- Vague statements (“human error”)
- Restating symptoms

Prefer:
- Clear causal chains
- Missing safeguards
- Decision context

---

### Fix / Prevention
What was done (or should have been done) to prevent recurrence.

---

## Sources
Every **confirmed** case must include sources.

Good sources:
- Official postmortems
- Incident reports
- Engineering blogs
- Regulatory filings
- Reputable journalism

If sources are missing:
- Label the case as `reported` or `speculative`
- Explain what is unknown

---

## What to Avoid
- Opinions without evidence
- Dunking on people or companies
- Hindsight bias without context
- Generic “lessons learned” with no specifics

---

## Quality Checklist
Before opening a PR:
- One failure per file
- Clear timeline
- Impact described
- Sources included
- Speculation labeled

Related:
- [[Failure Taxonomy]]
- [[Severity Levels]]
