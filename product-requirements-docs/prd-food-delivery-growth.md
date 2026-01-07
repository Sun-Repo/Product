# PRD: Free Delivery Incentives for Tier-2 Cities

## 1. Objective
Increase monthly active users (MAU) in tier-2 cities by 20% over 3 months.

## 2. Background
User growth plateaued in tier-2 cities. Analysis shows high cart abandonment due to delivery fees.

## 3. Goals
- Increase MAU by 20%
- Improve first-order conversion
- Reduce CAC while maintaining delivery success

## 4. Non-Goals
- Redesign app
- Loyalty program expansion

## 5. User Stories
- As a new user, I want free delivery on my first 3 orders, so I try the app.
- As a returning user, I want delivery cost clearly communicated, so I can decide quickly.

## 6. Functional Requirements
- Flag eligible users based on city and order history
- Apply free delivery to first 3 orders
- Display in-app notification/banner

## 7. Success Metrics
| Metric | Type |
|------|------|
| MAU | Primary |
| First-order conversion | Secondary |
| CAC | Guardrail |

## 8. Edge Cases
- Users uninstall and reinstall
- Orders split between eligible and ineligible items
- Promo code conflicts

## 9. Dependencies
- Backend: delivery pricing logic
- Analytics: track MAU and order conversion
- Frontend: banners and notifications
