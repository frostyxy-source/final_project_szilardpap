# PaceCoach

**AI-assisted cycling coaching for the NRW Expat Cycling Club**

PaceCoach is a full-stack Flask application that uses Claude (Anthropic) to generate personalised training plans, route recommendations, and coaching messages for club members. Every AI-generated output is held for human review by Coach Hans before members see it — Human-in-the-Loop enforced at the database level.

Built as the capstone project for the Ironhack AI Consulting Bootcamp by **Szilard Pap**, April 2026.

**Demo video + presentation:** https://drive.google.com/drive/folders/1_ohZNIBr-uFCbJ98xqrIA9aMx-biUyOu?usp=sharing

---

## What it does

- Members register, fill in their cycling profile (FTP, experience, injuries, goals), and request training plans and route recommendations
- Claude Sonnet generates personalised content based on the member profile and recent ride history
- ChromaDB (RAG) retrieves approved club routes and injects them into Claude's context before route recommendations
- OpenRouteService generates actual cycling route geometry and GPX files
- Every AI output is saved as `pending_review` — Coach Hans reviews, edits if needed, and approves in the admin inbox
- Only approved content reaches the member
- n8n automation fires on member registration — generates an onboarding plan and sends a welcome message automatically
- All sensitive profile fields encrypted at rest with Fernet (AES-128-CBC + HMAC)
- Full GDPR data rights: access, export as JSON, account deletion (cascade)
- LangSmith tracing on all Claude calls (EU endpoint: eu.smith.langchain.com)

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Flask 3.x, Python 3.11 |
| Database | SQLite (WAL mode) |
| AI | Claude Sonnet (claude-sonnet-4-20250514) via Anthropic API |
| RAG | ChromaDB + all-MiniLM-L6-v2 |
| Routing | OpenRouteService API |
| Encryption | Fernet (AES-128-CBC + HMAC) |
| Automation | n8n (self-hosted) |
| Observability | LangSmith (EU endpoint) |
| AI coding assistant | Claude Code |
| Deployment | Railway (Phase 2 — Procfile configured and ready) |

---

## Quick start

> **Important:** Always run from the project root, not from the `mvp/` subfolder.

```bash
# Install dependencies
pip install -r requirements.txt

# Copy environment template and fill in your keys
cp .env.example .env

# Run Flask
python app.py

# In a separate terminal — required for n8n webhook integration
ngrok http 5000
```

Flask runs on `http://localhost:5000`

See `mvp/mvp_documentation.md` for full setup instructions including environment variables and n8n configuration.

---

## Repository structure

```
final-project-szilard-pap/
├── README.md
├── .env.example                        # Environment variable template
├── Procfile                            # Railway deployment config
├── requirements.txt                    # Python dependencies
├── use_case_definition.md              # Business problem and AI solution definition
├── roi_risk_assessment.md              # Financial analysis and risk matrix
├── strategic_plan.md                   # Deployment roadmap and commercialisation plan
├── PaceCoach.pptx                      # Presentation slides
│
├── compliance/
│   ├── eu_ai_act_compliance.md         # EU AI Act classification and conformity assessment
│   └── gdpr_documentation.md          # GDPR data flows, DPIA, data subject rights
│
├── poc/
│   ├── poc_workflow.json               # n8n workflow export
│   └── poc_documentation.md           # POC tools, steps, limitations, demo link
│
└── mvp/
    ├── mvp_documentation.md            # Architecture, setup, known limitations
    ├── app.py                          # Flask application — all routes
    ├── db.py                           # SQLite operations, Fernet encryption
    ├── maps.py                         # OpenRouteService wrapper
    ├── rag.py                          # ChromaDB embed_route() and find_similar_routes()
    ├── requirements.txt                # Python dependencies
    └── templates/                      # Jinja2 HTML templates
        ├── admin/                      # Coach admin interface
        └── *.html                      # Member-facing pages
```

> Note: `.env`, `pacecoach.db`, and `chroma/` are excluded from the repository. Never commit real API keys or member data.

---

## Key routes

### Member
| Route | Description |
|---|---|
| `GET /register` | Registration form |
| `GET /profile` | Profile editor |
| `GET /route` | Route finder with map |
| `GET /plan` | Training plan request |
| `GET /plans` | Approved training plans |
| `GET /messages` | Member inbox |
| `GET /my-data` | GDPR transparency dashboard |
| `GET /my-data/export` | JSON data export |
| `POST /delete-account` | Account deletion (cascade) |

### Coach admin
| Route | Description |
|---|---|
| `GET /admin/dashboard` | Overview dashboard |
| `GET /admin/inbox` | Pending HITL approvals |
| `POST /admin/approve/<type>/<id>` | Approve plan/route/message |
| `POST /admin/edit/<type>/<id>` | Edit before approving |
| `POST /admin/reject/<type>/<id>` | Reject with notes |
| `GET /admin/members` | All members (decrypted) |

### API (X-API-Key required)
| Route | Description |
|---|---|
| `POST /api/v1/plans/generate/<id>` | Generate plan for member (n8n) |
| `POST /api/v1/messages/send` | Send message (n8n) |
| `GET /api/v1/health` | Health check |

---

## Environment variables

See `.env.example` for the full list. Key variables:

```
ANTHROPIC_API_KEY=
ORS_API_KEY=
FERNET_KEY=
FLASK_SECRET_KEY=
ADMIN_API_KEY=
LANGSMITH_API_KEY=
LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com
LANGSMITH_PROJECT=pacecoach
LANGCHAIN_TRACING_V2=true
N8N_WEBHOOK_URL=
```

Generate a Fernet key:
```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

---

## GDPR & compliance

- **Legal basis:** GDPR Art. 6(1)(b) — contractual necessity
- **EU AI Act classification:** Limited Risk
- **Data subject rights implemented:** access, portability, erasure
- **Encryption:** Fernet AES-128-CBC + HMAC on 11 sensitive profile fields
- **GPS:** never persisted — used only within the HTTP request lifetime
- **Anthropic API:** covered by Anthropic DPA — data not used for model training

---

## Known limitations before production

- Coach password is plaintext — must be migrated to bcrypt before Phase 2
- No rate limiting on `/login` or `/register` endpoints
- GDPR Right to Restriction (Art. 18) and Right to Object (Art. 21) not yet implemented
- ChromaDB vector store not purged on member account deletion
- Single-club architecture — multi-tenancy required for SaaS (Phase 4)

See `mvp/mvp_documentation.md` for the full limitations table.