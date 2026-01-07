# Case Study: Mobile Banking Feature Launch – Instant Card Freeze

## 1. Problem Statement
Customers who lose their debit card cannot instantly block transactions, leading to fraud risk and loss of trust.

---

## 2. Business Context
- 25% of support calls are card-related
- Fraud resolution takes days
- Regulatory expectation for fast mitigation

---

## 3. Goals & Success Metrics
### Primary Goal
Allow users to instantly freeze/unfreeze their debit card in-app.

### Metrics
| Metric | Type |
|------|-----|
| Card freeze adoption | Primary |
| Fraud incidents | Primary |
| Support calls | Secondary |
| App crash rate | Guardrail |

---

## 4. User Persona
**Name:** Raj  
**Profile:** Working professional  
**Pain:** Cannot wait for customer support  
**Goal:** Immediate financial control

---

## 5. Solution Options
| Option | Pros | Cons |
|------|------|------|
| In-app freeze | Secure, scalable | Engineering effort |
| Support-only | Low cost | Poor UX |
| SMS-based | Fast | Security risks |

---

## 6. Trade-offs & Decision
Selected **in-app freeze** despite longer development due to:
- Security
- Compliance
- Long-term scalability

---

## 7. MVP Scope
### In Scope
- Debit card freeze/unfreeze
- Confirmation UI
- Audit logging

### Out of Scope
- Credit cards
- Dispute handling

---

## 8. PRD Summary
### User Stories
- As a user, I want to freeze my card instantly
- As a user, I want confirmation of action

### Edge Cases
- Offline usage
- Backend delays

---

## 9. Risk & Compliance
- MFA required
- Legal and compliance approval
- Fraud monitoring dashboards

---

## 10. Launch Plan
- Phase 1: Internal testing
- Phase 2: 10% rollout
- Phase 3: Full rollout

---

## 11. Results (Assumed)
| Metric | Change |
|-----|------|
| Fraud cases | −30% |
| Support calls | −22% |
| Feature adoption | 40% in 60 days |

---

## 12. Learnings & Next Steps
### Learnings
- Speed builds trust
- Clear confirmations reduce anxiety

### Next Steps
- Push notifications
- Credit card support
