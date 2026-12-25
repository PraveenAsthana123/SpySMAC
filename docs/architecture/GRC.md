# Governance, risk and compliance

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Applicability (to be confirmed by the owner)

| Framework | Applies? | Basis | Status |
|---|---|---|---|
| PIPEDA / Alberta PIPA | not indicated | personal-data columns: none seen | NOT ASSESSED |
| NIST CSF / ISO 27001 | reference | general security governance | NOT ASSESSED |
| NIST AI RMF / ISO 42001 | not indicated | Ollama referenced: False | NOT ASSESSED |
| WCAG 2.2 AA | yes (web UI) | web pages present | NOT MEASURED |

No certification is claimed.

## RACI (proposed, owner to confirm)

| Activity | Responsible | Accountable |
|---|---|---|
| Releases | Developer | Owner |
| Security review | Security architect | Owner |
| Risk register | Owner | Owner |

## Risk register (seeded from detected gaps)

| ID | Risk | Source | Likelihood/Impact |
|---|---|---|---|
| R1 | No tests found | static scan | NOT RATED |
| R2 | No lockfile | static scan | NOT RATED |
| R3 | No CI workflow | static scan | NOT RATED |
| R4 | No security headers in next.config | static scan | NOT RATED |
| R5 | No auth/session code found | static scan | NOT RATED |
| R6 | No middleware route guard found | static scan | NOT RATED |

## Audit trail

History log / audit table: NOT FOUND
