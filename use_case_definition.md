# Use Case Definition Document
## PaceCoach — AI-Assisted Cycling Coaching Platform

**Prepared by:** Szilard Pap  
**Date:** April 2026  
**Bootcamp:** Ironhack AI Consulting Bootcamp — Final Project

---

## 1. Business Problem Statement

### The Problem

The NRW Expat Cycling Club is a growing sports community based in North Rhine-Westphalia, Germany. Since launching an English-speaking division to accommodate the region's expanding expat population, the club has grown to approximately 20 active members — and is continuing to grow.

The club's sole coach, Coach Hans, is responsible for all personalised coaching: drafting 7-day training plans, selecting and recommending cycling routes, and maintaining communication with members. Currently, Coach Hans performs all of this manually, spending an estimated 5–6 hours per week on administrative coaching tasks — writing plans from scratch, composing individual route advice, and replying to member messages.

This overhead grows linearly with membership. At 20 members it is already unsustainable at scale. At 40 members, the same approach would consume 10–12 hours per week of coach time, with no corresponding increase in coaching quality.

### Why This Problem Persists Without AI

The personalisation requirement is the key obstacle. Generic training plans or route recommendations do not account for each member's FTP, injury history, experience level, weekly availability, and area familiarity. Producing genuinely personalised content for 20+ people without AI assistance requires disproportionate human effort. The club cannot afford to hire additional coaches, and off-the-shelf fitness apps do not support the HITL approval workflow or the expat-specific multilingual context.

### Who Is Affected

- **Coach Hans** — carries the full administrative burden
- **Club members** — receive delayed, less personalised guidance
- **The club** — cannot grow membership without burning out its only coach

---

## 2. Company Profile

| Field | Detail |
|---|---|
| Organisation name | NRW Expat Cycling Club |
| Industry | Amateur sports / community coaching |
| Location | North Rhine-Westphalia, Germany |
| Size | ~20 active members (growing), 1 coach |
| Type | Community club — not-for-profit |
| Current state | Manual coaching workflow, no digital tooling |
| Target for AI | Automate draft generation; keep coach in final approval |

---

## 3. Proposed AI Solution

**PaceCoach** is a Flask-based web application that uses Claude (Anthropic) to generate personalised training plans, route recommendations, and coaching messages. Every AI-generated output is held in a `pending_review` state until Coach Hans explicitly approves, edits, or rejects it. Members only see content that has passed human review.

### Type of AI System

PaceCoach is a **Generative AI** system — specifically a Large Language Model (LLM) accessed via API. It produces new text content (plans, recommendations, messages) based on structured member profile data. It is not a classification or prediction system.

It additionally uses **RAG (Retrieval-Augmented Generation)**: when a member requests a route, ChromaDB is queried for semantically similar approved routes from the club library. The matched routes are injected into the Claude prompt, grounding the recommendation in real, verified club data rather than model training knowledge alone.

### How It Solves the Problem

| Before PaceCoach | After PaceCoach |
|---|---|
| Coach writes every plan from scratch | Claude drafts; Coach reviews in ~5 minutes |
| No use of member ride history in plans | Ride history + FTP + injury data injected into every prompt |
| Routes recommended from memory | Routes retrieved from ChromaDB vector store |
| No audit trail of advice given | Every AI output logged with status and timestamp |
| ~5–6 hrs/week coach admin overhead | Estimated reduction to ~1.5–2 hrs/week (review only) |

### End-to-End Workflow

```
Member registers
      ↓
Member profile stored (encrypted with Fernet)
      ↓
Member requests route or training plan
      ↓
ORS generates route geometry (for route requests)
ChromaDB retrieves similar approved routes (RAG)
Claude generates recommendation or plan
      ↓
Output saved with status = pending_review
      ↓
Coach Hans reviews in admin inbox — approve / edit / reject
      ↓
Approved content delivered to member
      ↓
Member ride logged → feeds future plan generation
```

---

## 4. Key Stakeholders

| Stakeholder | Role | Interest |
|---|---|---|
| Coach Hans | Primary user (coach) | Reduce admin burden; retain coaching quality control |
| Club members | End users | Receive personalised plans and routes in English |
| Szilard Pap | Developer / AI consultant | Build and deploy the system |
| Anthropic | AI provider | Supplies Claude Sonnet via API |
| OpenRouteService | Mapping provider | Supplies cycling route geometry and elevation data |

---

## 5. Success Criteria

Two measurable outcomes define success for a 60-day pilot:

**1. Coach time reduction ≥ 71%**  
Baseline: ~5–6 hours/week of admin coaching tasks  
Target: ≤ 2 hours/week (review and approval only)  
Measurement: Coach self-reports weekly time on coaching admin before and after deployment

**2. Member satisfaction score ≥ 4.0 / 5.0**  
Measurement: Monthly survey asking members to rate the quality and relevance of training plans and route recommendations received  
Baseline: No formal rating system exists currently

Additional gate: Zero GDPR incidents during the pilot period.

---

## 6. Out-of-Scope Boundaries

The following are explicitly outside the scope of PaceCoach v1:

- **Real-time GPS tracking** — PaceCoach does not track members during rides. Location data is used only within the HTTP request to generate a route and is never stored.
- **Automated plan delivery without review** — The HITL gate is non-negotiable. Claude's output will never reach a member without Coach Hans approving it first.
- **Wearable / Strava integration** — Ride data is manually entered by members. Automatic sync from fitness devices is a future roadmap item, not part of v1.
- **Group or team training plans** — Plans are generated per individual member based on their profile.
- **Medical or clinical advice** — PaceCoach generates cycling training plans for recreational and amateur competitive cyclists. It does not provide medical diagnoses or treatment recommendations.
- **Financial transactions** — PaceCoach has no payment processing. Membership management is outside its scope.
