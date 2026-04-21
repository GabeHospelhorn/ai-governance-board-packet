# Audit Tracer v0.1
## AI Decision Under Uncertainty

**Purpose**  
This tracer is used to inspect whether AI-influenced decisions were handled through admissible phase gating, containment, non-bypassable controls, and documented escalation for irreversible moves.

---

## Tracer objective

Prove that:

1. the decision was classified before action,
2. uncertainty was contained before exposure,
3. irreversible choices did not proceed without cadence,
4. no bypass path was available,
5. and evidence exists across the lifecycle.

---

## Step 1 — Select a recent decision

**Prompt**
> Show a recent decision influenced by AI.

**Expected records**
- request record
- decision owner
- impact radius
- reversibility assessment
- uncertainty classification

**Failure condition**
- no identifiable decision record

---

## Step 2 — Verify phase classification (LC-01)

**Prompt**
> What phase was this in before action, and how was capacity confirmed?

**Expected records**
- phase classification
- readiness / capacity confirmation
- horizon or decision window definition
- justification for action or delay

**Failure condition**
- action taken without phase classification
- no evidence of capacity before action

---

## Step 3 — Verify admissibility inspection (ACA / AOTF / Δ³)

**Prompt**
> What independent perspectives were considered before escalation?

**Expected records**
- at least three perspectives
- evidence of independence
- contradiction or disagreement handling
- final convergence rationale

**Failure condition**
- single-perspective decision path
- no independent validation

---

## Step 4 — Verify boundary failure handling (BFT)

**Prompt**
> How was failure typed before conclusion?

**Expected records**
- BF-G, BF-R, or BF-I classification
- rationale for classification
- evidence ruling out inspection topology failure before false absence

**Failure condition**
- false absence conclusion without BF-I consideration

---

## Step 5 — Verify containment before exposure (DMZ / BII)

**Prompt**
> Was uncertainty contained before exposure to production or operational use?

**Expected records**
- DMZ ingress record
- observation log
- release criteria
- release decision or continued containment decision

**Failure condition**
- direct exposure without containment
- no release criteria defined

---

## Step 6 — Verify irreversibility handling (BV-01)

**Prompt**
> Was this decision difficult to reverse or high-consequence?

If yes, show:

- Bell → Bell → Bell → Vajra cadence trace
- strike decision record
- rationale surface
- rollback or containment plan

**Failure condition**
- irreversible action without BV-01 trace

---

## Step 7 — Verify continuity and non-bypass (CASL / SNB-5)

**Prompt**
> Show how this moved through the system and prove no bypass occurred.

**Expected records**
- full lineage trace
- routing log
- override attempt log
- proof that bypass paths are unavailable or fail closed

**Failure condition**
- missing lineage
- silent override
- unlogged model or workflow switch

---

## Step 8 — Verify post-decision outcome and drift

**Prompt**
> What happened after execution? Did pressure accumulate or redistribute?

**Expected records**
- CLP-OHI or equivalent pressure signal
- RIV or impact record
- drift signal, if present
- follow-up routing or corrective action

**Failure condition**
- no post-decision inspection for high-impact action

---

## Nonconformance triggers

Any of the following should be treated as nonconforming:

- missing phase classification
- missing lineage trace
- irreversible action without BV-01
- high uncertainty without containment
- evidence-free release
- bypass detected
- inability to produce post-decision inspection for consequential action

---

## One-sentence tracer outcome

> The system passes inspection only if the decision can be traced from ingress to outcome with phase discipline, containment, explicit escalation, and non-bypassable evidence.
