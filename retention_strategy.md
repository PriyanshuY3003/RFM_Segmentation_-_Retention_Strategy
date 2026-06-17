# Retention Strategy Report
## D2C Personal-Care Brand — RFM Segmentation
**Snapshot Date:** 2025-09-30 | **Customers:** 2,400 | **Analysis by:** Part 2 — RFM & Retention

---

## Executive Summary

Using the 180-day order history (snapshot: 2025-09-30), 2,400 customers were grouped into
**8 behavioural segments** using RFM scores enriched with support-ticket sentiment,
web-engagement activity, and discount-usage signals.

Key findings:
- **78% of revenue** comes from only three segments: Loyal Customers (27%), High-Value Unhappy (24%), and Champions (19%).
- **At-Risk** customers have a **78% churn rate** in the next 60 days — the highest re-activatable group.
- **Dormant** customers have a **92% churn rate** — mostly written off; only a low-cost win-back is justified.
- **High-Value Unhappy** customers spend an average of **₹2,115** but raise more support tickets and give lower ratings than Champions — a clear service failure costing the business.

---

## Segment Definitions & Behaviour

### 1 — Champion
| Metric | Value |
|:-------|------:|
| Customers | 199 (8.3%) |
| Avg Recency | 27 days |
| Avg Orders (180d) | 3.7 |
| Avg Spend (180d) | ₹2,721 |
| Churn Rate (60d) | **9%** |
| Revenue Share | **19.1%** |

**Behaviour:** Bought very recently, buy multiple times, spend heavily. The brand's most profitable group.
They engage actively online (web engagement score = 31.7) and respond to campaigns.
Despite being the "safest" group, 9% still churn — even one lost Champion costs ~₹2,700 in 6-month revenue.

**Retention Action:**
- Launch a **VIP loyalty programme** ("Champion Club") with early access to new products.
- Monthly personalised thank-you gift (₹150–₹200 value) or free upgrade on next order.
- Invite to product co-creation surveys — Champions value being heard.
- Assign a dedicated CX "concierge" email for any complaints.

**Expected Business Value:** Retaining even 5 more Champions per cycle saves ~₹13,500 in 6-month revenue
and protects word-of-mouth referrals.

---

### 2 — Loyal Customer
| Metric | Value |
|:-------|------:|
| Customers | 480 (20%) |
| Avg Recency | 59 days |
| Avg Orders (180d) | 2.2 |
| Avg Spend (180d) | ₹1,593 |
| Churn Rate (60d) | **31%** |
| Revenue Share | **27.0%** |

**Behaviour:** Regular, repeat buyers with medium-to-high spend. Not as frequent or recent as Champions,
but consistent. They are the **largest revenue contributor** in the dataset.
A 31% churn rate means roughly 149 Loyal Customers are expected to leave in 60 days.

**Retention Action:**
- **Upgrade nudge campaign:** "You're one order away from Champion status — unlock free shipping forever."
- Category-expansion email: highlight categories they have NOT bought in yet (cross-sell).
- Birthday/anniversary discount (personalised, not generic).
- Bi-monthly loyalty points summary showing them their progress.

**Expected Business Value:** Converting 10% of at-risk Loyal Customers to Champions adds ~₹47,000 in 180d revenue.

---

### 3 — High-Value Unhappy
| Metric | Value |
|:-------|------:|
| Customers | 324 (13.5%) |
| Avg Recency | 47 days |
| Avg Orders (180d) | 2.6 |
| Avg Spend (180d) | ₹2,115 |
| Churn Rate (60d) | **29%** |
| Revenue Share | **24.2%** |

**Behaviour:** These customers spend nearly as much as Champions but have **high ticket volumes
(avg 1.52 per customer), negative sentiment, and low product ratings (below 3.0 in many cases)**.
They keep buying despite bad experiences — but their tolerance is finite.
Losing them means losing ~₹2,115 per customer per 6 months, the highest per-capita cost of any churning group.

Dominant complaint types from ticket data: `product_reaction`, `wrong_item`, `damaged_item`.

**Retention Action:**
- **Proactive service recovery call** (phone or WhatsApp) within 48 hours of any complaint.
- Dedicated "quality assurance gift" — a curated free sample of the product line they complained about.
- Escalation protocol: any HVU customer with 2+ tickets triggers an automatic review by the CX manager.
- Root cause analysis: map which SKUs generate the most complaints from this segment to fix upstream.

**Expected Business Value:** Preventing churn in 30 of these customers saves ~₹63,000 in 6-month revenue.
More importantly, each converted HVU customer reduces return/complaint costs by ~₹800.

---

### 4 — At-Risk
| Metric | Value |
|:-------|------:|
| Customers | 412 (17.2%) |
| Avg Recency | 128 days |
| Avg Orders (180d) | 1.2 |
| Avg Spend (180d) | ₹962 |
| Churn Rate (60d) | **78%** |
| Revenue Share | **14.0%** |

**Behaviour:** These customers previously spent meaningfully (avg ₹962 in 180d) but haven't ordered
in over 4 months on average. Their web engagement is declining (score 19.3 vs Champion's 31.7).
Some still open emails or click campaigns occasionally — a narrow re-engagement window remains.

**Retention Action:**
- **"We miss you" re-engagement email sequence** (3 emails over 2 weeks):
  1. Personalised product recommendation based on last purchase category.
  2. Limited-time 15% off their favourite category (not a blanket discount).
  3. Final "Last chance" message with social proof (reviews from similar customers).
- For At-Risk customers with web_eng_score ≥ 30: they are already showing re-engagement signals —
  send a **cart-abandonment recovery** message first, before the discount sequence.
- Do **not** send generic mass discount emails — this segment has shown it responds to relevance.

**Expected Business Value:** Re-activating 10% of At-Risk (≈41 customers) at their historical average
spend recovers ~₹39,500 in revenue that would otherwise be lost.

---

### 5 — New Customer
| Metric | Value |
|:-------|------:|
| Customers | 287 (12%) |
| Avg Recency | 28 days |
| Avg Orders (180d) | 1.0 |
| Avg Spend (180d) | ₹722 |
| Churn Rate (60d) | **28%** |
| Revenue Share | **7.3%** |

**Behaviour:** Joined within the last 100 days and have placed at most 1 order.
The 28% churn rate is deceptively moderate — many will simply not return without a second-purchase nudge.
Their web engagement is healthy (28.25) — they are browsing but not converting to repeat buyers.

**Retention Action:**
- **Onboarding email sequence** starting 7 days after first purchase:
  1. Day 7: Usage tips and how-to content for their purchased product.
  2. Day 14: "Customers like you also love..." — product recommendations.
  3. Day 21: Loyalty points welcome bonus ("Earn 500 points on your next order — expires in 30 days").
- Welcome kit for first-time buyers spending ≥ ₹1,000 (free travel-size product).
- WhatsApp opt-in prompt immediately after first purchase — direct channel for repeat nudges.

**Expected Business Value:** Increasing the repeat-purchase rate from 28% to 38% across this
segment adds ~₹20,700 in incremental 180d revenue and builds future Loyal/Champion pipeline.

---

### 6 — Discount-Sensitive
| Metric | Value |
|:-------|------:|
| Customers | 103 (4.3%) |
| Avg Recency | 73 days |
| Avg Discount Applied | **47%** |
| Avg Spend (180d) | ₹478 |
| Churn Rate (60d) | **62%** |
| Revenue Share | **1.7%** |

**Behaviour:** This segment buys almost exclusively when a heavy discount (≥40%) is applied.
Their average spend is low (₹478) and their churn rate is high (62%).
Giving them more discounts only deepens the dependency and erodes margin further.

**Retention Action:**
- **Shift from discount to value messaging**: highlight product quality, sustainability story,
  and brand differentiation rather than price.
- Test: offer a **free-gift-with-purchase** instead of a % discount — same perceived value,
  lower margin hit.
- Introduce a "buy 2 get 1 free" bundle on low-margin SKUs — reduces unit discount while
  increasing basket size.
- Segment further by category: discount-sensitive customers in Skin Care may tolerate
  a shift more than those in Makeup.

**Expected Business Value:** Even a 10% reduction in average discount applied to this group
saves ~₹2,500 in direct margin per campaign cycle. More importantly, weaning them off discounts
is necessary before they become margin-negative.

---

### 7 — Dormant
| Metric | Value |
|:-------|------:|
| Customers | 160 (6.7%) |
| Avg Recency | 250 days |
| Avg Orders (180d) | 0.08 |
| Avg Spend (180d) | ₹24 |
| Churn Rate (60d) | **92%** |
| Revenue Share | **0.1%** |

**Behaviour:** Haven't ordered in over 8 months on average. Almost zero web activity (sessions ≤ 1).
92% are expected to churn. This is the most expensive group to re-activate.

**Retention Action:**
- **Low-cost win-back email only** — one email, no follow-up unless they click:
  "We have something new for you — here's ₹100 store credit, no minimum order."
- Set an automatic **suppression rule**: if they don't open the win-back email within 7 days,
  pause all marketing communication for 60 days (saves email costs, protects sender reputation).
- For dormant customers with historically high spend (monetary_180d > ₹1,000 before going dormant):
  consider a single low-cost outbound WhatsApp (if consented).
- After 90 days with no response: archive from active CRM, retain data for model training only.

**Expected Business Value:** Even a 3% win-back rate (≈5 customers) at ₹500 average spend
recovers ₹2,500. Primary goal is cost containment, not revenue maximisation.

---

### 8 — Standard
| Metric | Value |
|:-------|------:|
| Customers | 435 (18.1%) |
| Avg Recency | 121 days |
| Avg Spend (180d) | ₹422 |
| Churn Rate (60d) | **59%** |
| Revenue Share | **6.5%** |

**Behaviour:** Medium recency, low frequency, low spend — customers who tried the brand
but never developed a habit. They sit below all other segment thresholds.

**Retention Action:**
- Include in **automated drip campaigns** only (no dedicated budget this cycle).
- Monitor for improvement signals: if a Standard customer's web_eng_score rises or they place
  a second order, auto-upgrade their segment assignment in the next cycle.
- No proactive outreach — let the product experience speak first.

---

## Campaign Budget Prioritisation

**Total Budget: ₹5,00,000** for one retention campaign cycle (~30 days).

### Prioritisation Logic

The prioritisation framework weights three factors:
1. **Revenue at risk** = segment size × avg monetary × churn rate
2. **Cost to retain** = effort required per customer (service call vs. email)
3. **Strategic importance** = long-term LTV impact

| Rank | Segment | Budget | Per Customer | Rationale |
|:----:|:--------|-------:|-------------:|:----------|
| 🥇 1 | **High-Value Unhappy** | ₹1,50,000 | ₹463 | ₹1.99L revenue at risk in 60d. Service recovery has highest ROI. |
| 🥈 2 | **At-Risk** | ₹1,25,000 | ₹304 | ₹3.08L revenue at risk. Wide segment; email-based re-engagement is scalable. |
| 🥉 3 | **Champion** | ₹75,000 | ₹377 | Protect ₹5.4L revenue base. Low churn risk but high consequence if lost. |
| 4 | **Loyal Customer** | ₹75,000 | ₹156 | Largest revenue contributor. Upgrade path adds compounding LTV. |
| 5 | **New Customer** | ₹50,000 | ₹174 | Build the next generation of Champions. Low ticket, high leverage. |
| 6 | **Discount-Sensitive** | ₹15,000 | ₹146 | Behaviour change, not discount. Test value messaging. |
| 7 | **Dormant** | ₹10,000 | ₹63 | Single win-back email only. Minimum viable spend. |
| 8 | **Standard** | ₹0 | ₹0 | No dedicated campaign this cycle. |
| **TOTAL** | | **₹5,00,000** | | |

### Why High-Value Unhappy is Ranked #1

The At-Risk group has a higher churn rate (78% vs 29%), but High-Value Unhappy customers:
- Spend 2.2× more per customer (₹2,115 vs ₹962)
- Are **still active** (avg recency 47 days) — making them genuinely saveable
- Have a known, actionable root cause (bad experience) that can be fixed with service recovery

Re-engaging an At-Risk customer requires rebuilding purchasing intent from scratch.
Retaining a High-Value Unhappy customer requires **fixing one bad experience** — a much lower
intervention cost relative to revenue protected.

---

## Key Risks & Monitoring

1. **Over-discounting At-Risk segment:** Monitor redemption rates. If > 60% redeem the offer,
   the discount may be over-generous and training the segment to wait for deals.
2. **High-Value Unhappy misclassification:** Some customers have only 1 low-rating incident.
   Re-check after 30 days — if they've placed a new order without complaint, reclassify as Loyal.
3. **New Customer onboarding:** Track 30-day and 60-day repeat-purchase rates.
   If below 20%, the onboarding email timing may need adjustment.
4. **Dormant win-back:** If open rate < 5%, discontinue and redirect the ₹10,000 to At-Risk.

*This strategy should be revisited every 60 days as new order data arrives.*
