# ROI and Risk Assessment
## PaceCoach — AI-Assisted Cycling Coaching Platform

**Prepared by:** Szilard Pap  
**Date:** April 2026

---

## Part 1 — ROI Analysis

### 1.1 Baseline: Current State

Coach Hans currently spends an estimated **5–6 hours per week** on coaching administration:
- Drafting personalised 7-day training plans per member
- Writing route recommendations for individual members
- Composing coaching messages and replies

At **€40/hour** (coach hourly rate), this represents:

| Period | Hours | Cost |
|---|---|---|
| Per week | 5.5 hrs (mid-point) | €220 |
| Per month | ~22 hrs | €880 |
| Per year | ~264 hrs | €10,560 |

---

### 1.2 Cost Estimate — Upfront

| Item | Cost | Notes |
|---|---|---|
| Development time (Szilard Pap) | €0 | Bootcamp project — no external contractor cost |
| Anthropic API (Claude Sonnet) | Pay-per-use | ~€0.003/1K input tokens, ~€0.015/1K output tokens |
| OpenRouteService API | €0 | Free tier sufficient for 20 members |
| Server infrastructure | €0–€5/month | Railway free/hobby tier during pilot |
| ChromaDB | €0 | Runs locally, no external cost |
| n8n | €0 | Self-hosted open-source |
| **Total upfront** | **~€0** | Project already built as MVP |

---

### 1.3 Cost Estimate — Ongoing (Monthly)

| Item | Estimated Monthly Cost | Notes |
|---|---|---|
| Anthropic API usage | €15–€40 | 20 members × ~3 AI calls/week × 4 weeks |
| Railway hosting | €5 | Hobby plan |
| OpenRouteService | €0 | Free tier |
| Maintenance (developer time) | €0 | Assumed self-maintained |
| **Total ongoing** | **€20–€45/month** | Conservative: €45/month |

---

### 1.4 Business Value Estimate

PaceCoach reduces Coach Hans's admin time from ~5.5 hrs/week to an estimated **~1.5 hrs/week** (review and approval of AI drafts only) — a **73% reduction**.

| Scenario | Hours saved/week | Value/month | Value/year |
|---|---|---|---|
| Conservative (60% reduction) | 3.3 hrs | €528 | €6,336 |
| Base case (73% reduction) | 4.0 hrs | €640 | €7,680 |
| Optimistic (75% reduction) | 4.1 hrs | €656 | €7,872 |

---

### 1.5 ROI Calculation

**Formula:** `ROI = (Net Benefit / Total Cost) × 100`

Using the **base case** at 12 months:

```
Total cost (year 1) = €45/month × 12 = €540
Net benefit (year 1) = €7,680 - €540 = €7,140
ROI (year 1) = (€7,140 / €540) × 100 = 1,322%
```

| Scenario | Year 1 ROI | Year 3 ROI | Break-even |
|---|---|---|---|
| Conservative | 1,073% | 3,219% | < 1 month |
| Base case | 1,322% | 3,967% | < 1 month |
| Optimistic | 1,349% | 4,048% | < 1 month |

---

### 1.6 Break-Even Point

Monthly ongoing cost: ~€45  
Monthly value generated: ~€640 (base case)  
**Break-even: Day 1 of operation** — the system pays for itself within the first month of use.

---

### 1.7 Assumptions Table

| Assumption | Value | Justification |
|---|---|---|
| Coach hourly rate | €40/hour | Stated project parameter |
| Current weekly admin hours | 5.5 hrs/week | Mid-point of 5–6 hrs stated in project brief |
| Post-deployment admin hours | 1.5 hrs/week | Estimated review-only time (approve/edit/reject) |
| Time reduction | 73% | Based on replacing drafting with review |
| Active members | 20 | Current club size |
| API cost per member/month | €2 | ~3 AI calls/week × 4 weeks × avg token cost |
| Hosting cost | €5/month | Railway hobby tier |
| Development cost | €0 | Already built |

*All financial estimates are projections. Actual ROI would be validated during the 60-day pilot phase.*

---

## Part 2 — Risk Assessment Matrix

### Risk scoring methodology

Risk Level = Likelihood × Impact  
Scale: 1 (very low) to 5 (very high)

---

### Risk 1 — AI Hallucination in Training Plans

| Field | Detail |
|---|---|
| Category | Technical |
| Description | Claude generates a training plan that is medically inappropriate — e.g. ignoring a stated injury, recommending excessive intensity for a beginner |
| Likelihood | 3 |
| Impact | 4 |
| Risk score | **12 — High** |
| Mitigation | Human-in-the-loop: every plan is held in `pending_review`. Coach Hans reviews every output before the member sees it. This is enforced at the database level — member-facing routes only query `status = 'approved'` records. |

---

### Risk 2 — Personal Data Breach (GDPR)

| Field | Detail |
|---|---|
| Category | Regulatory |
| Description | Member personal data (health-adjacent fitness fields, passwords) is exposed due to a security vulnerability |
| Likelihood | 2 |
| Impact | 5 |
| Risk score | **10 — High** |
| Mitigation | Fernet encryption (AES-128-CBC + HMAC) for all sensitive profile fields at rest. Bcrypt (cost factor 12) for passwords. GPS coordinates never persisted. GDPR deletion route (`/delete-account`) implemented and tested. |

---

### Risk 3 — Member Adoption Failure

| Field | Detail |
|---|---|
| Category | Operational |
| Description | Members do not engage with AI-generated plans and routes, rendering the system unused |
| Likelihood | 3 |
| Impact | 3 |
| Risk score | **9 — Medium** |
| Mitigation | Phased rollout: 10 members in 60-day pilot before full club deployment. Monthly satisfaction survey to detect dissatisfaction early. Coach retains full override — members can always request manual advice. |

---

### Risk 4 — API Provider Dependency (Anthropic / ORS)

| Field | Detail |
|---|---|
| Category | Technical |
| Description | Anthropic API or OpenRouteService becomes unavailable, degrading or halting the service |
| Likelihood | 2 |
| Impact | 4 |
| Risk score | **8 — Medium** |
| Mitigation | Application handles API errors gracefully with try/except on all external calls. ORS route results can be cached (roadmap). Anthropic has 99.9%+ uptime SLA for API. |

---

### Risk 5 — EU AI Act Non-Compliance

| Field | Detail |
|---|---|
| Category | Regulatory |
| Description | PaceCoach is misclassified or fails to meet transparency obligations under the EU AI Act |
| Likelihood | 1 |
| Impact | 4 |
| Risk score | **4 — Low** |
| Mitigation | System classified as Limited Risk (see EU AI Act compliance document). AI involvement is disclosed to members via the `/my-data` transparency dashboard. HITL workflow directly satisfies human oversight obligation. |

---

### Risk 6 — Bias in AI-Generated Plans

| Field | Detail |
|---|---|
| Category | Ethical |
| Description | Claude produces training plans that are systematically better or worse for members based on age, gender, or nationality — introducing unfair outcomes |
| Likelihood | 2 |
| Impact | 3 |
| Risk score | **6 — Medium** |
| Mitigation | Member profiles include fitness-specific fields (FTP, experience, injuries) not demographic attributes. Prompts are structured around cycling performance data. Coach reviews every output — human oversight catches systematic bias. No racial, gender, or nationality data is collected or used. |

---

### Risk 7 — Data Drift in Member Profiles

| Field | Detail |
|---|---|
| Category | Technical |
| Description | Member fitness data becomes stale (FTP recorded months ago, injury recovered, fitness improved) causing Claude to generate plans based on outdated context |
| Likelihood | 4 |
| Impact | 2 |
| Risk score | **8 — Medium** |
| Mitigation | Profile update route (`/save-profile`) allows members to update data at any time. Ride rating system (roadmap) would provide continuous signal. Coach is prompted to review profile currency before approving. |

---

### Risk Summary Table

| # | Risk | Category | Likelihood | Impact | Score | Level |
|---|---|---|---|---|---|---|
| 1 | AI hallucination | Technical | 3 | 4 | 12 | High |
| 2 | Personal data breach | Regulatory | 2 | 5 | 10 | High |
| 3 | Member adoption failure | Operational | 3 | 3 | 9 | Medium |
| 4 | API provider dependency | Technical | 2 | 4 | 8 | Medium |
| 5 | EU AI Act non-compliance | Regulatory | 1 | 4 | 4 | Low |
| 6 | Bias in AI-generated plans | Ethical | 2 | 3 | 6 | Medium |
| 7 | Data drift in member profiles | Technical | 4 | 2 | 8 | Medium |

All risks have active mitigations. Risks 1 and 2 are highest priority and both have architectural mitigations built into the current MVP.
