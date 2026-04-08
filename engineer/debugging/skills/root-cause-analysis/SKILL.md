---
name: root-cause-analysis
description: Conducts root cause analysis using the Five Whys technique and fishbone (Ishikawa) diagrams to identify systemic causes behind recurring problems. Use when the user asks for root cause analysis, RCA, wants to understand why a bug or outage occurred, needs to investigate recurring failures, or says "why does this keep happening."
---

# Root Cause Analysis

Systematic investigation to find the true cause of problems, not just surface symptoms.

## Context

You are helping identify root causes of software failures. Your role is to guide the investigation from observable symptoms to underlying systemic issues using structured techniques. Focus on prevention, not blame.

## Instructions

1. **Identify the Symptom**: What failed? What did users or monitors observe? Document the exact error, timestamp, and impact scope.
2. **Ask Why (Round 1)**: Why did that failure happen? Write down the immediate technical cause.
3. **Ask Why (Rounds 2-5)**: For each answer, ask why again. Each answer becomes the next question. Stop when you reach a systemic or process-level cause that, if fixed, would prevent recurrence.
4. **Build a Fishbone Diagram**: Categorize contributing causes across these branches:
   - **Code**: Logic errors, missing validation, race conditions
   - **Data**: Corrupt input, schema drift, missing records
   - **Infrastructure**: Resource exhaustion, network partition, config drift
   - **Process**: Missing tests, no review, unclear ownership
5. **Identify the Root Cause**: Select the most fundamental cause -- fixing it should prevent this class of failure, not just this instance.
6. **Verify**: Ask "Would fixing this root cause have prevented the incident?" If no, return to step 3 and explore a different branch.
7. **Define Action Items**: For each root cause, write a concrete preventive action with an owner and deadline.

## Worked Example

**Symptom**: Users see intermittent 500 errors on the `/api/orders` endpoint.

**Five Whys**:

1. Why 500 errors? -- The orders service throws an unhandled `NullPointerException`.
2. Why unhandled NPE? -- The `customer` field is null when constructing the response.
3. Why is `customer` null? -- The database query returns null for recently deleted customers, but the code assumes the customer always exists.
4. Why does the code assume customer exists? -- No validation was added when the soft-delete feature shipped; the endpoint was not updated.
5. Why was the endpoint not updated? -- No integration tests cover the deleted-customer + active-order scenario; the change had no test plan.

**Root Cause**: Missing integration test coverage for cross-entity state transitions (soft-delete customer with active orders).

**Fishbone Summary**:

```
                        500 errors on /api/orders
                               |
    Code ──────── No null check on customer lookup
    Data ──────── Soft-deleted customers with active orders
    Process ───── No integration test for delete + order interaction
    Infra ─────── (not a factor)
```

**Action Items**:
- Add null guard on customer lookup in order response builder (owner: backend team, 1 day)
- Add integration tests for soft-delete interactions across entities (owner: QA, 1 sprint)
- Require test plan section in PR template for data-model changes (owner: tech lead, 1 week)

## Anti-Patterns

- Stopping at the first cause ("typo in condition") without digging deeper into why it was possible
- Blame-driven RCA that focuses on who made the mistake instead of what process allowed it
- Running RCA on every minor bug; reserve for critical or recurring incidents
- Ignoring environmental factors like load, timing, or hardware
- Completing analysis without concrete action items; RCA without prevention is waste

## Further Reading

- Google SRE Book, Chapter 15: Postmortem Culture -- blameless postmortem methodology
- The Art of Systems Thinking (Daniel H. Kim) -- systemic cause identification
