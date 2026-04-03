# Strategic Deployment and Commercialisation Plan
## PaceCoach — AI-Assisted Cycling Coaching Platform

**Prepared by:** Szilard Pap  
**Date:** April 2026

---

## 1. Deployment Phases

### Phase 1 — POC (Current State)

**Status:** Complete  
**Duration:** Ironhack AI Consulting Bootcamp (Weeks 1–9)

What was delivered:
- Flask application with SQLite backend running locally
- Claude Sonnet integration for plan generation, route recommendations, and message drafting
- HITL approval workflow (admin inbox with approve / edit / reject)
- RAG with ChromaDB — approved GPX routes embedded and retrieved at query time
- OpenRouteService integration — cycling routes, elevation, GPX download
- Fernet encryption at rest for all sensitive profile fields
- GDPR data rights routes: `/my-data`, `/my-data/export`, `/delete-account`
- n8n webhook on member registration
- REST API for external automation

**What this phase proved:** The technical concept is viable. Claude generates useful, personalisable coaching content. The HITL gate functions as designed. The RAG pipeline retrieves routes and injects them into Claude's context.

---

### Phase 2 — Pilot

**Duration:** 60 days  
**Scope:** 10 members of the NRW Expat Cycling Club (volunteer early adopters)  
**Deployment:** Railway (cloud hosting) — local → cloud migration  

**What changes from POC to Pilot:**
- Railway deployment (online, accessible to members)
- Coach Hans password migrated from plaintext to bcrypt + environment variable
- Rate limiting added to `/login` and `/register`
- Formal AI disclosure text added to registration flow
- Member satisfaction survey system (simple monthly form)
- Coach time tracking (Coach Hans records weekly admin hours)

**Pilot success gates (go/no-go for Phase 3):**

| Metric | Target | Measurement |
|---|---|---|
| Coach admin time | ≤ 2 hrs/week | Coach self-report, weekly |
| Member satisfaction | ≥ 4.0 / 5.0 | Monthly survey |
| GDPR incidents | 0 | Incident log |
| System uptime | ≥ 95% | Railway dashboard |

**Timeline:**
- Week 1–2: Railway deployment, security fixes, pilot onboarding
- Week 3–8: Live operation with 10 members
- Week 9–10: Data collection, survey, coach time analysis
- Week 10: Go/no-go decision for Phase 3

---

### Phase 3 — Full Deployment

**Duration:** Month 4 onwards  
**Scope:** All 20 current club members + new joiners  
**Target:** Stable product serving the full NRW Expat Cycling Club

**What changes from Pilot to Full Deployment:**
- All 20 members onboarded
- Ride rating system active (members rate perceived effort post-session → feeds future plan generation)
- Strava / Garmin import explored (if pilot data shows manual entry is a friction point)
- Monthly AI transparency report generated for GDPR accountability
- LangSmith tracing already active from MVP — monthly review of trace data for quality monitoring.

**Commercialisation at this stage:** Internal tool — no external clients yet. The club benefits from the system. Revenue is indirect (coach time saved, club growth enabled).

---

### Phase 4 — Scale / Expansion (Optional)

**Timeline:** Month 7+  
**Model:** SaaS — sell to other expat or amateur cycling clubs in Germany and the Netherlands

**What this requires:**
- Multi-tenancy (each club has its own coach account, member pool, route library)
- Subscription billing (Stripe integration)
- White-label branding option
- GDPR-compliant data isolation between clubs

**Pricing model:** €49/club/month (flat rate, unlimited members up to 50)  
**Target segment:** Amateur cycling clubs with 10–50 members and a single coach or club captain

---

## 2. Timeline Overview

| Phase | Start | End | Key Milestone |
|---|---|---|---|
| POC | Week 1 | Week 9 | MVP built and demonstrated |
| Pilot prep | Week 10 | Week 11 | Railway deploy + security fixes |
| Pilot | Week 12 | Week 20 | 60-day live operation |
| Go/no-go decision | Week 20 | — | Pilot data reviewed |
| Full club deployment | Month 5 | Ongoing | All 20 members onboarded |
| SaaS exploration | Month 7 | Month 10 | First external club pilot |

---

## 3. Go-to-Market Strategy

**Phase 2–3 (Internal):**  
No sales motion required. Coach Hans is the sole decision-maker. The value proposition is purely coach time saved.

**Phase 4 (SaaS):**

| Field | Detail |
|---|---|
| Target buyer | Club coach or club captain of amateur cycling clubs with 10–50 members |
| Geography | Germany and Netherlands (NRW region first) |
| Sales channel | Direct outreach to cycling clubs via Strava club pages, local cycling federation directories, and expat community groups |
| Pricing | €49/club/month — below the cost of one hour of coach time, removing the price objection |
| Key differentiator | The only cycling coaching tool built specifically for multi-lingual expat clubs with a human-in-the-loop approval workflow — AI assistance without removing the coach |

---

## 4. Stakeholder Communication Plan

| Stakeholder | What they need to know | Who communicates | When |
|---|---|---|---|
| Coach Hans | How to use the admin inbox; how to approve/edit/reject | Szilard Pap (direct training) | Before pilot launch |
| Club members | AI is used to generate plans; Coach Hans reviews everything; how to update their profile | Coach Hans (introduction message via PaceCoach messaging) | Week 1 of pilot |
| Club committee (if applicable) | System is GDPR-compliant; data is encrypted; members can delete their data | Szilard Pap (written summary) | Before pilot |
| Anthropic | No communication needed — API usage within standard terms | — | — |

---

## 5. KPIs Per Phase

### Phase 2 — Pilot

| KPI | Target | Measurement method |
|---|---|---|
| Coach admin time/week | ≤ 2 hrs | Weekly self-report |
| Member satisfaction | ≥ 4.0/5.0 | Monthly survey |
| HITL approval rate | > 80% approved (vs rejected) | Admin inbox data |
| GDPR incidents | 0 | Incident log |
| AI output quality (coach rating) | ≥ 3.5/5.0 | Coach scores each approved output |

### Phase 3 — Full Deployment

| KPI | Target | Measurement method |
|---|---|---|
| Coach admin time/week | ≤ 1.5 hrs | Weekly self-report |
| Member satisfaction | ≥ 4.2/5.0 | Monthly survey |
| Member retention | ≥ 90% | Monthly active members |
| Plans generated/week | ≥ 15 (of 20 members) | Database count |
| System uptime | ≥ 99% | Railway dashboard |

### Phase 4 — SaaS

| KPI | Target | Measurement method |
|---|---|---|
| Paying clubs | 5 by Month 10 | Billing records |
| Churn rate | < 10%/month | Subscription data |
| Support tickets/club/month | < 2 | Helpdesk log |

---

## 6. Commercialisation Model

**Current (Phases 1–3):** Internal tool. No external revenue. Value is realised through coach time saved (estimated €7,680/year at base case).

**Future (Phase 4):** SaaS product. Sold to amateur cycling clubs as a monthly subscription. The model is self-serve — a club captain can sign up, configure their club, and invite their coach and members without developer involvement.

**Justification for SaaS over one-off licence:**
- Ongoing API costs (Anthropic, ORS) require predictable recurring revenue
- Clubs benefit from continuous improvement (new features, compliance updates)
- Monthly pricing lowers the barrier to trial significantly versus a large upfront licence fee

**Why not consulting/service?** A service model would require Szilard Pap to be involved in every club onboarding — not scalable. The SaaS model is the only path to serving dozens of clubs without linear effort growth.
