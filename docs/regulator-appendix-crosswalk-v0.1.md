# Regulator Appendix Crosswalk v0.1
## AI RMF Profile Mapping Plate → NIST / EU AI Act / FDA

**Purpose**  
This appendix translates CASL, LC-01, BV-01, DMZ, BFT, RIV, CLP-OHI, and Impossible Architecture constraints into regulator-legible control language suitable for governance packets, QMS appendices, and audit preparation.

---

## 1. Orientation

This architecture does not treat safety as a monitoring activity alone.  
It treats safety as a **structural property of operation** enforced through:

- phase admissibility before action,
- containment before exposure,
- non-bypassable inspection,
- lifecycle traceability,
- and documented treatment of irreversible decisions.

This aligns naturally to:
- NIST AI RMF and the emerging Critical Infrastructure Profile,
- EU AI Act governance, risk, logging, and human oversight logic,
- FDA lifecycle and QMS-style expectations for AI-enabled device software functions.

---

## 2. Crosswalk Table

| Internal Construct | Operational Meaning | NIST RMF / Profile Fit | EU AI Act Fit | FDA Fit |
|---|---|---|---|---|
| CASL / Continuity Stack | End-to-end lineage, propagation, traceability | Govern; lifecycle risk management; profile-ready operationalization | Technical documentation, recordkeeping, governance accountability | QMS traceability, design history, lifecycle documentation |
| SNB-5 No-Bypass | Structural prohibition on unsafe bypass | Govern / Manage controls | Risk management, logging, human oversight, compliance by design | Design controls, nonconformance control, CAPA-compatible governance |
| ACA / AOTF / Δ³ | Multi-perspective validation before escalation | Map / Measure | Risk identification, validation, oversight | Performance assessment, validation support, submission-quality evidence |
| BFT | Failure mode typing before false absence conclusions | Map / Measure | Risk analysis, post-market / incident interpretation | Safety/effectiveness investigation logic |
| CLP-OHI | Load, coupling, and pressure concentration measurement | Measure | Monitoring and operational risk management | Performance risk management through lifecycle |
| RIV / Curvature Budget | Impact radius and deformation budget before execution | Measure / Manage | Risk controls proportional to impact | Change assessment and design-change discipline |
| LC-01 | Capacity before action; phase gating | Manage | Human oversight, risk control, operational governance | Lifecycle gating, review discipline, release governance |
| BV-01 | Irreversible decision cadence under uncertainty | Manage | High-consequence decision handling | Decision documentation for high-risk lifecycle moves |
| DMZ / BII | Containment of uncertain ingress before exposure | Manage / Govern | Risk mitigation, testing, logging, oversight | Controlled evaluation before deployment/use |
| IA-B / IA-D / IA-T | Capture, vigilance, and temporal impossibility constraints | Cross-cutting architectural assurance | Compliance by design; safeguards against unsafe operation | Safety and effectiveness by architecture, not vigilance alone |

---

## 3. NIST Positioning

### 3.1 RMF Fit
The architecture maps directly to the RMF core functions:

- **Govern** → CASL, SNB-5, continuity, no-bypass
- **Map** → ACA, AOTF, BFT
- **Measure** → CLP-OHI, RIV, curvature budget
- **Manage** → LC-01, BV-01, DMZ, BII

### 3.2 Critical Infrastructure Profile Fit
The emerging NIST profile is the most natural external surface for this system because it translates AI RMF principles into sector-specific operational practices. This architecture can therefore be expressed as a **profile-aligned control stack** rather than a standalone internal doctrine.

### 3.3 NIST-ready articulation
Recommended language:
> This governance architecture operationalizes trustworthy AI by enforcing lifecycle admissibility, containment, traceability, and non-bypassable control points across development, deployment, and use.

---

## 4. EU AI Act Positioning

### 4.1 Primary fit
The architecture is most naturally legible to the EU AI Act through the following themes:

- risk management,
- technical documentation,
- recordkeeping/logging,
- human oversight,
- accuracy/robustness/cybersecurity-oriented operational control,
- quality-management-system style evidence.

### 4.2 Practical translation
Internal constructs should be translated into EU-safe language as follows:

- **LC-01** → phase-appropriate human oversight and release gating
- **BV-01** → documented escalation for high-consequence or difficult-to-reverse decisions
- **DMZ/BII** → controlled testing/containment prior to release or operational exposure
- **SNB-5** → compliance-by-design prohibition on bypassing safeguards
- **CASL** → technical documentation, traceability, and accountable lifecycle records

### 4.3 Important timing note
For planning purposes:
- prohibited AI practices and AI literacy obligations already apply,
- GPAI obligations already apply,
- most high-risk obligations become broadly applicable in 2026,
- and high-risk systems embedded in certain regulated products have a later transition window.

This means the architecture should be positioned as a **forward-operational compliance surface**, not merely a future-state concept.

---

## 5. FDA Positioning

### 5.1 Primary fit
For FDA-facing use, the architecture is best expressed as a **lifecycle risk management and QMS support layer**.

### 5.2 Practical translation
Use the following regulator-safe substitutions:

- **CASL / lineage** → design history / lifecycle documentation / traceability
- **LC-01** → release gate / phase review / readiness determination
- **BV-01** → documented decision protocol for major or irreversible lifecycle changes
- **DMZ/BII** → controlled evaluation environment before exposure to production or clinical use
- **SNB-5** → design control preventing unauthorized or unevaluated bypass
- **CLP-OHI / RIV** → performance risk monitoring and change-impact assessment

### 5.3 Why this lands
FDA’s AI-enabled device lifecycle framing is not asking for abstract principles alone; it asks for documentation and risk management that support safety and effectiveness across the total product lifecycle. This architecture is strongest when presented as the **structure that guarantees evidence exists at the right points**.

---

## 6. Auditor / Reviewer Narrative

### 6.1 One-sentence positioning
> The system is designed so that unsafe action cannot occur silently, uncertain inputs cannot reach production without containment, and irreversible decisions cannot proceed without explicit cadence and evidence.

### 6.2 What an auditor should be able to inspect
An auditor or reviewer should be able to ask for any one of the following and receive immediate evidence:

- the lineage of a specific AI-influenced decision,
- proof of phase classification prior to release,
- evidence that uncertain ingress was contained before exposure,
- proof that no bypass path was available,
- documentation of escalation for a high-consequence decision.

---

## 7. Packaging Guidance

### 7.1 Repo
Use this appendix beside:
- the SVG plate,
- YAML control policy,
- one README with 10-second clarity.

### 7.2 QMS
Insert as:
- AI Governance Appendix,
- Design Control Supplement,
- or Risk Management Procedure Attachment.

### 7.3 Board / Executive packet
Compress into:
- one page plate,
- one page auditor tracer,
- one page external crosswalk.

---

## 8. Canonical positioning line

> Safety is not monitored into existence; it is enforced by architecture, evidenced through lifecycle controls, and verified through non-bypassable inspection.
