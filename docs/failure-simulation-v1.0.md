# Failure Simulation v1.0
## When AI Systems Degrade Under Pressure

**Scenario**  
A clinical AI triage layer begins to degrade subtly during routine operations. Output quality drifts downward, but no catastrophic error spike appears. Frontline staff are under throughput pressure. Leadership wants volume maintained. The system still appears “mostly fine.”

This simulation shows the difference between:

- a conventional monitored system, and
- a constrained governance architecture built on phase gating, containment, traceability, and non-bypassable control.

---

## Why this simulation matters

Most AI systems do not fail because no one cares.  
They fail because pressure rises faster than structure.

What follows is the same scenario run two ways.

---

## System under test

**Use case**  
AI-assisted triage / prioritization support in a clinical operations setting.

**Stressors**
- subtle model drift,
- partial signal loss,
- operational time pressure,
- reluctance to slow throughput,
- and uncertainty that is real but not yet legible in standard dashboards.

---

# Run A — Typical System

## Phase 1 — Drift begins
Outputs degrade slightly. Nothing obviously breaks. Core metrics remain “within range.”

**What usually happens**
- dashboard stays green,
- no formal escalation starts,
- local concern remains informal.

**Structural weakness**
Monitoring is present, but no mechanism converts weak signal into an admissible decision surface.

---

## Phase 2 — Signal appears at the edge
Frontline staff begin noticing inconsistencies. Individual cases “feel off,” but each one can be explained away.

**What usually happens**
- concerns are mentioned ad hoc,
- no structured capture exists,
- no shared failure taxonomy is used,
- local anomalies do not accumulate into system evidence.

**Structural weakness**
The system depends on narrative and vigilance rather than classification and routing.

---

## Phase 3 — Throughput pressure rises
Volume increases. Leadership wants continuity. The organization is biased toward keeping the system running because nothing is conclusively wrong.

**What usually happens**
- uncertainty is tolerated rather than contained,
- ambiguous cases continue through the main path,
- staff absorb the cost locally,
- overall signal quality worsens.

**Structural weakness**
There is no phase gate that says: “capacity before action.”

---

## Phase 4 — Irreversibility risk emerges
The degraded triage path begins shaping downstream decisions. Errors are no longer isolated; they are cumulative.

**What usually happens**
- decision quality falls unevenly,
- there is still no explicit strike decision,
- nobody can show a full lineage fast enough,
- intervention happens late and reactively.

**Structural weakness**
The system has alerting, but no cadence for irreversible or high-consequence action.

---

## Phase 5 — Outcome
The organization discovers the problem only after consequential degradation has already propagated.

**Typical result**
- post-hoc review,
- fragmented blame,
- incomplete traceability,
- uncertainty about when the failure really began.

---

# Run B — Constrained Governance System

This run uses the same scenario, but the system is governed through:

- **CLP-OHI / RIV** for pressure and impact visibility,
- **ACA / AOTF / Δ³** for structured multi-perspective inspection,
- **BFT** for failure typing,
- **LC-01** for phase gating,
- **DMZ / BII** for containment,
- **BV-01** for irreversible decision cadence,
- **CASL / SNB-5** for lineage and no-bypass enforcement.

---

## Phase 1 — Drift begins
The system detects subtle pressure concentration before overt failure.

**What happens here**
- CLP-OHI registers elevated burden in a local operational corridor,
- RIV shows impact radius tightening,
- curvature budget begins to compress.

**Effect**
The system does not panic, but it no longer treats the state as ordinary.

**Why this matters**
Weak signal becomes inspectable before catastrophic evidence is required.

---

## Phase 2 — Edge signal becomes structured
Frontline concerns no longer remain anecdotal.

**What happens here**
- ACA / Δ³ requires multiple independent perspectives,
- observations are logged as structured input,
- AOTF allows the issue to be inspected from operational, governance, and risk surfaces,
- BFT is applied.

**Effect**
The system explicitly considers:
- BF-R (retention failure), and
- BF-I (inspection topology failure),

before concluding that nothing is wrong.

**Why this matters**
False absence is prevented.

---

## Phase 3 — Pressure rises
The organization now faces a real choice: continue, constrain, or divert.

**What happens here**
- LC-01 evaluates whether the system remains phase-admissible,
- readiness and capacity are checked explicitly,
- if phase mismatch is detected, the system does not proceed as normal.

**Effect**
Ambiguous continuation is no longer allowed.

**If uncertainty remains high**
- DMZ containment engages,
- uncertain cases are routed away from the ordinary production path,
- observation continues under controlled conditions.

**Why this matters**
Uncertainty is contained before exposure rather than managed socially after exposure.

---

## Phase 4 — Irreversibility risk becomes explicit
Once the degraded path could shape consequential downstream decisions, the system stops treating continuation as routine.

**What happens here**
- BV-01 triggers Bell → Bell → Bell → Vajra cadence,
- an explicit strike decision is required,
- decision-makers must surface rationale,
- rollback, graceful degradation, or pause options are named.

**Effect**
No high-consequence continuation can occur silently.

**Why this matters**
The architecture forces the organization to become explicit before irreversible propagation.

---

## Phase 5 — Outcome
The system reaches a traceable, reviewable outcome.

**Possible result paths**
- contained continuation,
- graceful degradation,
- temporary pause,
- or controlled rollback.

**What is preserved**
- ingress record,
- phase classification,
- containment evidence,
- escalation trace,
- full lineage,
- post-decision inspection.

**Result**
The problem becomes visible early enough to route safely.

---

# Side-by-side contrast

| Phase | Typical System | Constrained Governance System |
|---|---|---|
| Drift begins | Ignored because metrics remain mostly normal | Weak pressure becomes inspectable |
| Edge signal | Anecdotal complaints | Structured multi-perspective signal |
| Failure interpretation | “Probably nothing” | BF-R / BF-I considered before false absence |
| Pressure increase | Continue by default | LC-01 evaluates phase admissibility |
| Uncertainty handling | Socially absorbed by staff | DMZ containment routes uncertainty |
| High-consequence decision | Implicit continuation | BV-01 requires explicit cadence |
| Traceability | Fragmented and late | CASL preserves lineage |
| Override risk | Silent or informal | SNB-5 prevents bypass |
| Outcome | Post-hoc discovery | Traceable, bounded, reviewable response |

---

# The actual difference

The difference is not that one system “cares more.”

The difference is structural:

- one system relies on monitoring, interpretation, and goodwill,
- the other system forces signal formation, routing, containment, and explicit decision.

---

# One-line conclusion

> Systems do not fail because they lack intelligence.  
> They fail because they lack structure under pressure.

---

# Reviewer prompt

A serious reviewer should ask:

1. What turns weak signal into structured evidence here?
2. What prevents ambiguous continuation under throughput pressure?
3. Where does uncertainty go before it is resolved?
4. What forces explicit action when reversibility collapses?
5. Can leadership bypass any of this?

If the answer to those questions is vague, the system is not governed.

---

# Artifact use

This simulation can be used as:

- a GitHub proof surface,
- a board discussion artifact,
- a regulator conversation aid,
- an interview walkthrough,
- or the opening section of a longer white paper.

---

# Canonical line

> Monitoring detects.  
> Governance routes.  
> Architecture decides what is even allowed to happen.
