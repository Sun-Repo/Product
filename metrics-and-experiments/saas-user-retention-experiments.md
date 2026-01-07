# Metrics & Experiments: SaaS User Retention

## Objective
Reduce 14-day churn from 30% to <15% by improving onboarding experience.

---

## Primary Metrics
| Metric | Type | Why it matters |
|--------|------|----------------|
| 14-day retention | Primary | Measures early user stickiness |
| Activation rate | Secondary | Shows how many users reached first value |
| Support tickets | Guardrail | Monitors friction introduced by new onboarding |

---

## Experiment Design
**Hypothesis:** A guided onboarding checklist with sample templates will increase retention.

**Test:**  
- **Variant:** Guided onboarding checklist + progress bar + sample templates  
- **Control:** Existing onboarding flow  
- **Duration:** 14 days  
- **Sample Size:** 50,000 users  
- **Analysis:** Compare retention, activation, and support tickets

---

## Results (Assumed)
| Metric | Control | Variant | Change |
|--------|--------|---------|--------|
| 14-day retention | 70% | 85% | +16% |
| Activation rate | 60% | 73% | +22% |
| Support tickets | 1,500 | 1,230 | −18% |

---

## Learnings
- Reducing time-to-value is critical for early retention  
- Guided onboarding reduces support load and increases activation  
- MVP scope should focus on friction points, not additional features
