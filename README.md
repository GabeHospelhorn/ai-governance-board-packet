# AI Systems Fail the Same Way—Across Domains

A control architecture for AI systems that must survive audit, scale, and pressure.
Clinical systems. Frontier models. Enterprise copilots.
Different surfaces, same failure geometry.

---

## The invariant

Across domains, AI systems degrade under pressure in the same way:

> weak signal → fragmentation → pressure → ambiguous continuation → late discovery

This is not a domain problem.
It is a **structural problem**.

---

## What changes the outcome

This repository encodes a control architecture that alters that path:

> weak signal → structured evidence → phase gate → containment → explicit decision → traceable outcome

---

## See it directly

### 1. The pattern (start here)

* `docs/simulation-index-invariant-pattern-v1.0.md`
* `artifacts/simulation-index-invariant-pattern-v1.0.svg`

Three domains. One failure shape. One response.

---

### 2. The simulations

**Clinical / regulated operations**

* silent triage degradation under throughput pressure
  → `docs/failure-simulation-v1.0.md`

**Frontier model deployment**

* mixed evidence under launch pressure
  → `docs/failure-simulation-frontier-deployment-v1.1.md`

**Enterprise AI ops**

* silent quality erosion during rollout
  → `docs/failure-simulation-enterprise-ai-ops-v1.2.md`

---

### 3. The architecture that intervenes

* `artifacts/rmf-profile-mapping-plate-v0.1.svg`
* `governance/ai-rmf-profile-control-policy-v0.1.yaml`

Core controls:

* **LC-01** — no action outside admissible phase
* **BV-01** — no irreversible move without explicit cadence
* **DMZ / BII** — no uncertain input reaches production uncontained
* **SNB-5** — no bypass path exists
* **CASL** — every consequential action is traceable

---

### 4. The inspection layer

* `docs/audit-tracer-ai-decision-under-uncertainty-v0.1.md`

If a system cannot produce:

* phase classification
* containment record
* escalation trace
* lineage

…it is not governed.

---

### 5. The external mapping

* `docs/regulator-appendix-crosswalk-v0.1.md`

Aligned to:

* National Institute of Standards and Technology AI RMF / profiles
* EU AI Act
* Food and Drug Administration lifecycle/QMS expectations

---

## What this repo is

Not:

* a policy document
* a safety checklist
* or a conceptual framework

It is:

> a **governance operating surface** that survives pressure

---

## Who this is for

* AI infra and platform teams
* safety / policy / governance groups
* regulated environments
* organizations scaling AI under real operational load

---

## One line

> Pressure reveals structure.
> This system ensures the structure holds.
