1️⃣ PRD: prd-food-delivery-growth.md
1. Problem & Goal Focus

Q: How did you identify that tier-2 cities needed targeted interventions?

Why: They want to see data-driven problem identification.

Tip: Reference funnel analysis, MAU stagnation, and cart abandonment.

Q: Why did you choose free delivery over other growth initiatives?

Why: They are assessing prioritization and trade-off skills.

Tip: Explain RICE framework or reach-impact-effort analysis.

2. User Stories & Functional Requirements

Q: How did you ensure the feature was valuable to the target users?

Why: They test user-centric thinking.

Tip: Reference persona “Ananya” and cart abandonment insights.

Q: What edge cases did you consider, and why are they important?

Why: Assess your attention to detail and thinking about real-world usage.

Tip: Talk about uninstall/reinstall, promo code conflicts, and mixed order eligibility.

3. Metrics & Success

Q: How did you define the success metrics for this PRD?

Why: Measures your ability to tie product decisions to business goals.

Tip: MAU primary, first-order conversion secondary, CAC guardrail.

Q: If MAU increased but CAC went up, how would you respond?

Why: Tests your ability to balance metrics and make trade-offs.

Tip: Show a data-driven iterative approach.

📁 2️⃣ PRD: prd-saas-user-retention.md
1. Problem & Goal

Q: How did you determine that onboarding friction was the main cause of churn?

Why: Evaluates analytical reasoning and use of user behavior data.

Tip: Funnel analysis, time-to-first-value, and drop-off patterns.

Q: Why didn’t you just add features to reduce churn?

Why: Checks whether you understand product adoption vs feature creep.

Tip: Explain the insight that users churned before reaching features.

2. Functional Requirements & MVP

Q: How did you decide what to include in the MVP onboarding?

Why: Assesses prioritization and resource management.

Tip: Focus on guided checklist, sample templates, and progress bar; leave advanced features out of scope.

Q: How did you handle users skipping steps or abandoning onboarding?

Why: Tests problem-solving and edge-case awareness.

Tip: Mention progress tracking and adaptive prompts.

3. Metrics & Experimentation

Q: Which metrics would you track to ensure this PRD succeeded?

Why: Data-driven thinking.

Tip: 14-day retention primary, activation secondary, support tickets guardrail.

Q: If retention improved but support tickets increased, what would you do?

Why: Tests balancing trade-offs.

Tip: Investigate why checklist caused confusion, iterate UX.

📁 3️⃣ PRD: prd-mobile-banking-card-freeze.md
1. Problem & Goal

Q: Why is instant card freeze critical for user trust?

Why: Evaluates understanding of high-stakes user impact.

Tip: Reference fraud reduction, support call volume, and regulatory requirements.

Q: Why did you choose in-app freeze over SMS or support-only options?

Why: Tests trade-off and risk management skills.

Tip: Highlight security, compliance, and scalability.

2. Functional Requirements & Edge Cases

Q: How did you decide which edge cases to include in the PRD?

Why: Checks completeness and foresight.

Tip: Offline usage, backend latency, partial failures, and MFA handling.

Q: How would you ensure this feature doesn’t break compliance regulations?

Why: Assesses awareness of regulatory risk and PM responsibility.

Tip: Mention legal review, audit logs, MFA, and phased rollout.

3. Metrics & Success

Q: How would you measure the impact of the card freeze feature?

Why: Data-driven decision-making.

Tip: Adoption rate, fraud incidents, support call reduction, app stability.

Q: How would you iterate if adoption was low after launch?

Why: Evaluates iterative PM thinking.

Tip: Suggest usability testing, clearer messaging, push notifications.


1️⃣ How do you prioritize features when multiple stakeholders have different goals?

Situation:
While working on the Food Delivery App growth PRD, marketing wanted referral incentives, engineering preferred local restaurant expansion, and finance was concerned about delivery costs.

Task:
I needed to prioritize features that maximize user growth while staying within engineering capacity and cost constraints.

Action:
I used the RICE framework:

Reach: Tier-2 cities affected

Impact: Expected MAU increase

Confidence: Data from funnel analysis

Effort: Engineering complexity
I scored free delivery, referral incentives, and restaurant onboarding, then aligned stakeholders using a clear matrix to show trade-offs.

Result / Metrics:

Free delivery for first 3 orders was prioritized.

MAU increased by 24% in tier-2 cities.

First-order conversion improved by 18%.

CAC decreased by 12%.

2️⃣ How do you decide what is in scope vs out of scope for an MVP?

Situation:
For the SaaS onboarding PRD, churn was high because users couldn’t complete setup.

Task:
Define the MVP to maximize early retention without overloading engineering.

Action:

Included step-by-step checklist, progress bar, and sample data templates.

Excluded: full UI redesign and advanced features.

I validated MVP scope with analytics and UX teams to ensure time-to-value was addressed.

Result / Metrics:

14-day retention improved from 70% → 85%.

Activation rate increased by 22%.

Support tickets decreased by 18%.

MVP launch was on schedule, validating scope decisions.

3️⃣ What are the key risks for this product and how would you mitigate them?

Situation:
In the Mobile Banking – Instant Card Freeze PRD, risks included security breaches, compliance violations, and technical failures.

Task:
Identify and mitigate risks before launch.

Action:

Required MFA for freeze/unfreeze.

Implemented audit logs for regulatory compliance.

Designed phased rollout: internal testing → 10% users → full launch.

Engaged legal and fraud teams to review edge cases.

Result / Metrics:

Post-launch, fraud transactions dropped by 30%.

Support calls decreased by 22%.

No compliance issues reported.

4️⃣ How do you measure success beyond just adoption?

Situation:
After launching instant card freeze, adoption alone didn’t guarantee product impact.

Task:
Measure real business and user outcomes.

Action:
Defined primary, secondary, and guardrail metrics:

Primary: Fraud incidents prevented, feature adoption

Secondary: Support call reduction

Guardrail: App stability / crash rate

Result / Metrics:

Feature adoption: 40% in 60 days

Fraud transactions: −30%

Support calls: −22%

App crash rate remained <0.5%

5️⃣ If the product metrics conflict, how would you decide what to optimize?

Situation:
During Food Delivery App growth, MAU increased after free delivery, but CAC rose slightly.

Task:
Decide whether to optimize for growth or cost efficiency.

Action:

Analyzed LTV:CAC ratio and incremental MAU value.

Modeled trade-offs using scenario analysis.

Decided to continue rollout with slightly higher CAC because LTV increased more than CAC impact.

Result / Metrics:

MAU increased by 24%

First-order conversion improved 18%

CAC increase offset by improved retention and order frequency

6️⃣ How do you handle trade-offs between user experience, engineering effort, and business goals?

Situation:
In Mobile Banking Card Freeze, SMS-based freeze was faster to implement but risked security; in-app solution required more engineering.

Task:
Select the solution balancing UX, security, and feasibility.

Action:

Chose in-app solution for better security and compliance.

Justified trade-off with data: fraud reduction, long-term scalability.

Phased launch minimized risk while allowing iterative improvements.

Result / Metrics:

Fraud reduced 30%

Support calls decreased 22%

Users trusted the app more (qualitative feedback)

7️⃣ Tell me about a time you worked with engineering, legal, or analytics teams to launch a feature.

Situation:
While launching instant card freeze, engineering, legal, fraud, and analytics teams had different priorities.

Task:
Align cross-functional stakeholders to launch safely and on time.

Action:

Held weekly cross-functional syncs.

Created a shared metrics dashboard: adoption, fraud, support calls.

Legal approved audit logging and MFA process.

Analytics team built dashboards to monitor adoption and edge cases.

Result / Metrics:

Feature launched on schedule with 0 compliance issues

Fraud decreased 30%, support calls −22%

Phase 2 rollout tracked adoption safely before scaling