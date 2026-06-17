# Manual Review Cases
## RFM Segmentation — Ambiguous Customer Decisions
**D2C Personal-Care Brand | Snapshot: 2025-09-30**

---

These 10 customers were identified because **automated segment rules alone produce a
misleading or incomplete picture**. Each case requires human judgement.

---

## Case 1 — CUST00071 (Assigned: New Customer)

| Signal | Value |
|:-------|------:|
| Days since signup | 39 days |
| Orders (180d) | 1 |
| Spend (180d) | **₹2,062** |
| Avg rating | 4.0 |
| Tickets | 1 |
| Neg. sentiment rate | **100%** |
| Campaign clicks | 2 |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
CUST00071 is only 39 days old and has placed just 1 order — so the rule correctly assigns them
to *New Customer*. However, they spent ₹2,062 in a single order (nearly 3× the segment average of
₹722), clicked 2 campaigns, and rated the product 4/5. This looks like a high-potential customer.
The **conflict**: their only support ticket carried 100% negative sentiment, and the churn
label says they *did* churn within 60 days.

**Decision:**
Despite the positive signals, the negative support ticket is a red flag for a 39-day-old customer.
**Do not treat as a standard new customer.** Escalate immediately to service recovery —
reach out within 48 hours of the ticket close date to acknowledge the issue.
Offer a personalised "here's what went wrong and here's a gift" message, not a generic discount.
The ₹2,062 spend signals genuine interest; this customer is recoverable if the experience issue
is addressed directly.

---

## Case 2 — CUST00156 (Assigned: High-Value Unhappy)

| Signal | Value |
|:-------|------:|
| Recency | 34 days |
| Orders (180d) | 2 |
| Spend (180d) | **₹4,242** |
| Avg rating | 2.5 |
| Tickets | 1 |
| Ticket sentiment | **+0.43 (positive)** |
| Web engagement | 62.5 |
| Return rate | **50%** |
| Churn label (60d) | **0 (not churned)** |

**Why it is ambiguous:**
The rule correctly flags this as High-Value Unhappy due to the low rating (2.5) and 50% return
rate. But the support ticket was *positively* resolved (sentiment +0.43), and the customer did
**not** churn in the next 60 days. Their web engagement is high (62.5), suggesting active browsing.

**Decision:**
This customer is likely in the process of **self-resolving** their unhappiness through returns
and support contact. The return rate of 50% is concerning — they're returning 1 in 2 items —
which suggests product-fit issues, not brand rejection. **Recommend a product consultation
interaction**: send a "Help us get it right for you" quiz or personalised recommendation
tool. Focus the retention effort on improving product fit rather than offering discounts.
A well-matched recommendation could convert this into a loyal buyer.

---

## Case 3 — CUST00167 (Assigned: Dormant)

| Signal | Value |
|:-------|------:|
| Recency | 219 days |
| Orders (180d) | 0 |
| Spend (180d) | ₹0 |
| Web engagement | 3.0 |
| Campaign clicks | **1** |
| Rating | 3.5 |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
This customer is clearly dormant — 219 days since last order, zero spend, barely any web activity.
The rule is correct. But they clicked **1 campaign** recently, which is the smallest possible
signal of awareness.

**Decision:**
The single campaign click is too weak to justify upgrading this customer out of Dormant treatment.
The churn label confirms they did not return. **Proceed with the low-cost win-back email** as per
the Dormant playbook. If they click that email, immediately queue them into the At-Risk
re-engagement sequence. The campaign click is a *monitoring flag*, not a retention trigger —
do not invest proactive resources until a stronger behavioural signal appears.

---

## Case 4 — CUST00284 (Assigned: Dormant)

| Signal | Value |
|:-------|------:|
| Recency | 291 days |
| Orders (180d) | 0 |
| Web engagement | 8.0 |
| Campaign clicks | **1** |
| Days since signup | 311 |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
Almost identical to Case 3, but with a higher web_eng_score (8.0 vs 3.0) and a 291-day recency
gap. The web engagement suggests some recent browsing despite having been inactive for nearly
10 months.

**Decision:**
This is a cleaner case than CUST00167. **291-day recency with 0 orders is too far gone.**
The web_eng_score of 8.0 is driven by session browsing, not purchase intent. The churn label
confirms the outcome. Apply the standard Dormant win-back email with the ₹100 store credit
offer. **Set an explicit suppression rule**: if they don't respond within 14 days, archive from
all active campaign lists. Spending more than ₹63 (the budget-per-customer for Dormant) on
this customer is not justified by the data.

---

## Case 5 — CUST00800 (Assigned: Champion)

| Signal | Value |
|:-------|------:|
| Recency | 12 days |
| Orders (180d) | 5 |
| Spend (180d) | **₹5,041** |
| **Tickets** | **4** |
| Avg rating | **3.0** |
| Ticket sentiment | -0.07 |
| Web engagement | 32.5 |
| Churn label (60d) | **0 (not churned)** |

**Why it is ambiguous:**
CUST00800 has the purchasing profile of an elite Champion (₹5,041, 5 orders, 12-day recency)
but has raised **4 support tickets in 90 days** — the highest in the reviewed set.
Their average rating is only 3.0. They didn't churn, but the pattern of buying frequently
while complaining frequently is unstable.

**Decision:**
Do not treat this as a straightforward Champion. This customer is a **power user with unresolved
experience friction**. The high ticket count + low rating combination means they are buying
*despite* the poor experience, not because of a good one. They may simply lack better
alternatives right now.
**Immediate action:** assign a personal CX account manager, review all 4 ticket issue types to
find if there's a single recurring problem. If tickets are about the same SKU, flag it for
the product team. Offer VIP Champion perks *and* proactively solve the service issues — do
not assume loyalty is secure. Loss of this customer would cost ₹5,041 per 6-month period.

---

## Case 6 — CUST01579 (Assigned: High-Value Unhappy)

| Signal | Value |
|:-------|------:|
| Recency | 45 days |
| Orders (180d) | 5 |
| Spend (180d) | **₹4,218** |
| Tickets | 1 |
| Avg rating | 2.8 |
| Ticket sentiment | **+0.30 (positive)** |
| Web engagement | 40.5 |
| Neg. sentiment rate | 0% |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
This customer fits the High-Value Unhappy profile (M≥3, rating 2.8) but their one support
ticket was **resolved positively** (sentiment +0.30), and they have 0% negative sentiment rate.
Despite this, they churned within 60 days. The low rating might reflect product quality
disappointment, not service failure.

**Decision:**
This is a product-fit problem, not a service recovery problem. Sending a "we fixed your issue"
message will miss the mark. **The right intervention** is a product recommendation overhaul:
reach out with "Based on your purchase history, our product formulation specialist has
handpicked 3 alternatives for you" — implicitly acknowledging the low rating without
dwelling on it. If the customer's preferred_category had a reformulation or quality issue
recently, this should be flagged to the product team. The high spend + 5 orders indicates
genuine brand engagement before whatever caused the satisfaction drop.

---

## Case 7 — CUST01664 (Assigned: At-Risk)

| Signal | Value |
|:-------|------:|
| Recency | 75 days |
| Orders (180d) | 1 |
| Spend (180d) | ₹889 |
| Tickets | 1 |
| Avg sentiment | **-0.84 (very negative)** |
| Web engagement | **89.5** |
| Discount applied | **46%** |
| Campaign clicks | 1 |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
The automated rule assigns this customer to At-Risk (R≤2, M≥2), but there are two
contradictory signals: the web engagement score is very high (89.5 — top 10% of all customers),
suggesting they are actively browsing. But their only ticket had extremely negative sentiment
(-0.84), they rely heavily on discounts (46%), and they still churned.

**Decision:**
The high web engagement is misleading here — the customer is **window shopping**, not buying.
The very negative ticket sentiment (-0.84) combined with 75-day recency suggests the bad
experience caused the disengagement. Do not apply a standard At-Risk email sequence.
**Priority action:** service recovery first (acknowledge the negative experience), then
a personalised offer. Given the 46% discount dependency, test a **value-add offer** (free
gift, not % off) to break the discount-only purchase pattern. The churn label confirms
standard treatment didn't work — this case needs a differentiated approach.

---

## Case 8 — CUST01973 (Assigned: At-Risk)

| Signal | Value |
|:-------|------:|
| Recency | 89 days |
| Orders (180d) | 1 |
| Spend (180d) | ₹1,195 |
| Tickets | 0 |
| Avg rating | **5.0** |
| Web engagement | **103.0** (highest reviewed) |
| Campaign clicks | 2 |
| Days since signup | 561 |
| Churn label (60d) | **0 (not churned)** |

**Why it is ambiguous:**
This is an At-Risk customer by recency (89 days, R=2), but every other signal is *positive*:
5-star rating, zero complaints, the **highest web engagement score in this review set (103.0)**,
2 campaign clicks, and they did NOT churn. They have been a customer for 561 days.

**Decision:**
This customer should be **reclassified upward** to Loyal Customer treatment, at minimum.
The At-Risk label is driven entirely by recency, but the engagement data strongly suggests
they are in a **purchase consideration phase** rather than drifting away. They are browsing
extensively and clicking campaigns — they may be comparing products or waiting for a specific
restock. **Trigger a personalised "You viewed this" or cart-completion nudge immediately.**
Do not send the generic re-engagement "we miss you" sequence — it will feel tone-deaf to a
customer who is actively engaged. This is a near-certain conversion opportunity.

---

## Case 9 — CUST01984 (Assigned: High-Value Unhappy)

| Signal | Value |
|:-------|------:|
| Recency | 21 days |
| Orders (180d) | 6 |
| Spend (180d) | **₹3,973** |
| Tickets | 2 |
| Avg rating | 3.67 |
| Ticket sentiment | **+0.02 (near neutral)** |
| Neg. sentiment rate | 50% |
| Web engagement | 48.5 |
| Discount | 36% |
| Churn label (60d) | **0 (not churned)** |

**Why it is ambiguous:**
The rule assigns High-Value Unhappy due to 2 tickets and 50% neg_sentiment_rate. But the
customer bought 6 times in 180 days (3× more than average HVU), has a 21-day recency,
and didn't churn. They are borderline between HVU and Champion.

**Decision:**
This customer has Champion purchasing behaviour (6 orders, ₹3,973) but Champion-disqualifying
experience friction (2 tickets, mixed sentiment, 36% discount dependency). They are a
**Champion-candidate** who is being held back by experience issues.
**Treat as Champions for the reward programme** (they deserve VIP recognition for 6 orders),
but simultaneously apply a HVU service-recovery intervention to address the 2 tickets.
If the tickets are resolved and satisfaction improves over the next 30 days, formally
move them to Champion segment. Track their rating in the next cycle — if it goes above 4.0,
the upgrade is confirmed.

---

## Case 10 — CUST02072 (Assigned: Champion)

| Signal | Value |
|:-------|------:|
| Recency | 35 days |
| Orders (180d) | **7** |
| Spend (180d) | **₹4,340** |
| Tickets | 1 |
| Avg rating | **3.43** |
| Ticket sentiment | **-0.50 (negative)** |
| Web engagement | 14.5 |
| Discount | **42%** |
| Churn label (60d) | **1 (churned)** |

**Why it is ambiguous:**
CUST02072 is a Champion by every RFM metric (7 orders, ₹4,340, 35-day recency) — one of
the highest-frequency buyers in the dataset. Yet they churned within 60 days.
Their average rating is only 3.43, their ticket has negative sentiment (-0.50), they rely
on a 42% discount for purchases, and their web engagement is surprisingly low (14.5) for
someone who orders 7 times.

**Decision:**
This is the most concerning case in the review set. A 7-order Champion churning suggests
one of two things: (a) they found a significantly better alternative, or (b) a single
catastrophic experience (the negative-sentiment ticket) broke loyalty that had been built
entirely on discounts rather than brand affinity.

The 42% discount dependency is the critical clue — this customer was never a brand loyalist;
they were a **deal loyalist**. When the deal conditions changed (or a competitor offered
better), they left.

**Immediate actions:**
1. Investigate the support ticket content — was it a product quality issue or pricing issue?
2. Run a win-back with the best available offer (highest justified discount), but simultaneously
   begin the discount-weaning strategy for future cycles.
3. Flag to the pricing team: customers with discount_pct > 40% AND 5+ orders need a structural
   loyalty mechanism (points, not % off) to reduce single-deal dependency.
4. This customer should be tagged as *High-Risk Champion* in future cycles — a separate micro-segment
   worth monitoring.

---

## Summary of Manual Review Findings

| Customer | Assigned Segment | Key Issue | Recommended Override |
|:---------|:----------------|:----------|:--------------------|
| CUST00071 | New Customer | High spend + 100% neg sentiment + churn | Service recovery escalation, not standard onboarding |
| CUST00156 | High-Value Unhappy | Positive ticket, 50% return rate, not churned | Product-fit consultation instead of discount |
| CUST00167 | Dormant | Clicked campaign once | Keep Dormant; monitor for stronger signal |
| CUST00284 | Dormant | Minor browsing despite 291-day gap | Standard win-back; archive if no response in 14d |
| CUST00800 | Champion | 4 tickets, rating 3.0 | Assign personal CX manager; treat as Champion + HVU |
| CUST01579 | High-Value Unhappy | Positive ticket but churned anyway | Product recommendation overhaul; not service recovery |
| CUST01664 | At-Risk | Very neg sentiment + high web engagement | Service recovery first; then value-add offer |
| CUST01973 | At-Risk | 5-star rating, eng=103, 2 clicks, did NOT churn | Reclassify to Loyal; send purchase trigger, not "we miss you" |
| CUST01984 | High-Value Unhappy | 6 orders, not churned — borderline Champion | Dual treatment: Champion rewards + HVU service recovery |
| CUST02072 | Champion | 7 orders but churned; 42% discount dependency | Win-back + flag as discount-loyalist for structural intervention |

**Overall pattern from manual review:**
Three recurring failure modes were identified:
1. **Discount dependency masking as loyalty** (CUST02072, CUST01664) — high spend driven by deals, not brand affinity.
2. **Product-fit problems that support tickets don't capture** (CUST01579, CUST00156) — low ratings with neutrally-resolved tickets.
3. **Engagement signals misread as intent** (CUST01973, CUST00167) — high browsing ≠ high purchase intent without purchase-history alignment.

These patterns suggest the automated segmentation should be enhanced in future cycles with:
- A **discount-dependency flag** on any customer with avg_discount > 35%
- A separate **product-rating alert** when rating < 3.5 regardless of ticket sentiment
- A **purchase-intent score** combining cart adds + wishlist + campaign clicks before using web engagement as a positive signal
