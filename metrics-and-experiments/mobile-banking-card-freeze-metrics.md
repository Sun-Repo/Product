# Metrics & Experiments: Mobile Banking Feature – Instant Card Freeze

## Objective
Enable users to freeze/unfreeze debit cards instantly, reduce fraud, and increase trust.

---

## Primary Metrics
| Metric | Type | Why it matters |
|--------|------|----------------|
| Feature adoption | Primary | Measures usage uptake |
| Fraud incidents | Primary | Direct business impact |
| Support calls | Secondary | Reduces operational load |
| App crash rate | Guardrail | Maintains stability |

---

## Experiment Design
**Hypothesis:** Instant in-app card freeze will reduce fraud and support calls.

**Test:**  
- **Variant:** In-app freeze/unfreeze  
- **Control:** Existing manual support process  
- **Duration:** 30 days (phase 2 rollout)  
- **Sample Size:** 50,000 users  
- **Analysis:** Compare adoption, fraud incidents, and support calls

---

## Results (Assumed)
| Metric | Control | Variant | Change |
|--------|--------|---------|--------|
| Feature adoption | N/A | 40% | N/A |
| Fraud incidents | 500 | 350 | −30% |
| Support calls | 1,000 | 780 | −22% |
| App crash rate | 0.4% | 0.45% | +0.05% |

---

## Learnings
- Phase-wise rollout mitigates risk in sensitive financial features  
- Clear UI and confirmation screens increase adoption  
- Data-driven metrics help prioritize future improvements (credit card support, push notifications)
