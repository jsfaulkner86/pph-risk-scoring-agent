# Disclaimer

**PPH Risk Scoring Agent**
The Faulkner Group | Version 1.0.0

---

## Not a Medical Device

This software is a **reference implementation and architectural demonstration** of an AI-assisted postpartum hemorrhage risk scoring workflow. It is not a cleared or approved medical device under FDA 21 CFR Part 820, ISO 13485, or any other medical device regulatory framework. It has not been reviewed by the U.S. Food and Drug Administration or any other regulatory authority.

The risk scoring logic, tier assignment, and intervention recommendations in this repository are for architectural and educational purposes only. They are not validated clinical decision support tools and are not intended for use in actual patient care without independent clinical validation, regulatory review, and organizational change management approval.

---

## Not Legal or Compliance Advice

All references to HIPAA, AWHONN, ACOG, JCAHO (NPSG.16.01.03), or other regulatory frameworks are for **architectural and informational reference only**. Consult qualified legal counsel, your CMIO, and patient safety committee before deploying in any regulated clinical environment.

---

## PHI and HIPAA

This codebase is designed with HIPAA-aligned patterns (`patient_id` as de-identified token, append-only audit log), but **does not by itself make any system HIPAA-compliant**. Organizations deploying systems that process Protected Health Information must:

- Conduct an independent HIPAA Security Rule risk analysis
- Execute Business Associate Agreements (BAAs) with OpenAI and all applicable vendors
- Set `HIPAA_MODE=true` in all production deployments
- Never log raw MRN, patient name, date of birth, or delivery encounter identifiers in the `pph_risk_audit_log`
- Confirm de-identification approach meets the Safe Harbor or Expert Determination standard

The Faulkner Group assumes no liability for PHI exposure, data breaches, or regulatory violations arising from the use of this codebase.

---

## Clinical Safety — Maternal Risk Scoring

This agent computes a cumulative PPH risk score using AWHONN/ACOG-aligned criteria. LLMs can misinterpret clinical context, produce inconsistent reasoning, and are not validated diagnostic instruments. The `HIGH` tier alert and intervention recommendation produced by this agent are **decision support outputs**, not clinical orders.

- This system must operate alongside — not in replacement of — trained obstetric clinical staff and institutional PPH protocols
- Clinician override is a first-class event (`score_overridden_by_clinician`) and must be respected by any downstream automation
- A high override rate is a signal to retrain or adjust weights, not to suppress the override capability

---

## Epic Integration

All Epic FHIR R4 integration patterns in this codebase are reference implementations. Production Epic integration requires:

- Patient Safety Committee and CMIO sign-off before any live deployment that augments or replaces Epic's native PPH scoring
- Coordination with the Epic build team to avoid parallel conflicting scores
- Completion of Epic's App Orchard registration and review process
- A signed agreement with the deploying health system and applicable BAAs

---

## No Warranty

This software is provided **"as is"**, without warranty of any kind. In no event shall the authors or The Faulkner Group be liable for any claim, damages, or other liability — including but not limited to patient harm, missed risk escalation, delayed intervention, PHI exposure, or regulatory penalties — arising from the use of this software.

See [LICENSE](./LICENSE) for full terms.

---

*The Faulkner Group provides healthcare IT architecture advisory services. For production deployment guidance, contact [john@thefaulknergroupadvisors.com](mailto:john@thefaulknergroupadvisors.com).*
