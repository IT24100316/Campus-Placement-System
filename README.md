# 🎓 CampusAI — AI-Driven Campus Placement & Recruitment Platform

[![Backend CI](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/backend-test.yml/badge.svg)](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/backend-test.yml)
[![React Frontend CI](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/react-ci.yml/badge.svg)](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/react-ci.yml)
[![AI Service CI](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/ai-service-ci.yml/badge.svg)](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/ai-service-ci.yml)
[![Flutter CI](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/flutter-ci.yml/badge.svg)](https://github.com/IT24100316/Campus-Placement-System/actions/workflows/flutter-ci.yml)

An end-to-end, multi-service campus recruitment platform connecting **university students**, **institutional placement staff**, and **corporate HR teams**. CampusAI combines deterministic hard-constraint filtering, cached semantic skill matching, LLM-powered CV & GitHub evaluation, hallucination validation, and human-in-the-loop governance with automated interview scheduling.

> **🌐 Live Web Portal:** [CampusAI | AI-Driven Candidate Matching & Placement Automation](https://campus-placement-system-rouge.vercel.app/)

---

## 🏗️ System Architecture

CampusAI is built as a decoupled, event-driven distributed system across four core modules:

```mermaid
flowchart LR
    Flutter["📱 Flutter Mobile App<br/>(Students)"] -->|REST + JWT| DotNet["⚙️ ASP.NET Core 8 API<br/>(System of Record & Auth)"]
    React["💻 React 19 Web Portal<br/>(Admin, Company HR, Staff)"] -->|REST + JWT| DotNet

    DotNet <-->|EF Core 8| Postgres[("🐘 Supabase PostgreSQL<br/>& Private Storage")]
    DotNet -->|Brevo API + .ics| Email["✉️ Transactional Email<br/>& Calendar Invites"]

    DotNet -->|"POST /analyze<br/>(Job Created / Reposted)"| AI["🤖 Python FastAPI + LangGraph<br/>(Multi-Agent AI Service)"]
    AI <-->|psycopg2| Postgres
    AI -->|Gemini & Groq| LLMs["🧠 LLM Inference"]
    AI -->|"Webhook Callback<br/>(x-webhook-secret)"| DotNet
    DotNet -->|"POST /resume<br/>(HITL Approval)"| AI
```

| Module | Technology | Responsibility |
| :--- | :--- | :--- |
| **[`backend-dotnet/`](backend-dotnet/)** | ASP.NET Core 8, EF Core 8, PostgreSQL, Polly | Core business logic, JWT authentication, role-based workflows, Supabase private storage, Brevo `.ics` notifications, background deadline enforcement |
| **[`ai-service-python/`](ai-service-python/)** | Python FastAPI, LangGraph, Gemini, Groq, `pypdf` | Multi-agent candidate pipeline: SQL Tier-1 filtering, cached semantic skill equivalence, 60/40 deterministic scoring, CV/GitHub analysis, hallucination validation |
| **[`frontend-react/`](frontend-react/)** | React 19, TypeScript, Vite, Tailwind CSS | Web portal for **Institutional Admins**, **Company HR**, and **Placement Staff** (approvals, job management, AI evaluation review, internal memos, interview scheduling) |
| **[`frontend_flutter/`](frontend_flutter/)** | Flutter (Dart 3), Material 3 | Cross-platform **Student** application (onboarding & Campus ID upload, readiness dashboard, job feed & filtering, CV upload, offer/interview tracking, notifications) |
| **[`backend-dotnet.Tests/`](backend-dotnet.Tests/)** | xUnit, Moq, EF Core InMemory | Automated unit tests for authentication, JWT issuance, student profile validation, CV upload rules, Supabase storage auth, and email services |

---

## ✨ Key Capabilities

### 🤖 Explainable Multi-Agent AI Pipeline (`ai-service-python`)
- **Tier-1 Hard Constraint Filter (`sql_filter_tool.py`)**: Evaluates candidate eligibility directly in PostgreSQL (`IsLookingForInternship`, `GPA >= MinimumGPA`, `CurrentYearOfStudy`, `InternshipType`, and `TargetDomain`) before invoking any LLM.
- **Tier-2 Semantic Skill Equivalence & 60/40 Scoring (`analysis_service.py`)**:
  - Matches `MandatorySkills` (60% weight) and `NiceToHaveSkills` (40% weight) using exact normalization, a shared PostgreSQL **`SkillEquivalences` cache**, and batched LLM inference (`ChatGroq` — `openai/gpt-oss-20b`) only on cache misses.
  - Enforces a **deterministic 60% minimum threshold** in Python code so unqualified candidates cannot pass via LLM hallucination.
- **CV & GitHub Synthesis (`action_service.py`, `cv_tool.py`, `github_tool.py`)**: Extracts CV text and hyperlinks via `pypdf`, inspects public GitHub repositories (languages, stars, README presence, single-commit flags), and generates a structured `AdminEvaluationSummary` via `ChatGoogleGenerativeAI` (`gemini-3.5-flash-lite`).
- **Grounding / Hallucination Validation (`validation_service.py`)**: Cross-checks generated summary terms against the candidate's raw CV text and reports confidence metrics alongside supported/unsupported terms.
- **Human-in-the-Loop (HITL) Governance (`main.py`)**: LangGraph pauses after validation (`interrupt_after=["validation"]`), notifies `.NET` via secured webhook, and resumes email dispatch only after staff/admin verification.

### 🏢 Corporate HR & Job Management (`frontend-react` + `backend-dotnet`)
- **Structured Job Posting**: Multi-step job creation backed by 20 seeded target domains and curated job title references (`JobReferenceSeeder`), hard GPA/year requirements, skill tags, and stipend metadata.
- **Placement Drive Control**: Update, delete, or repost active drives (`POST /api/jobs/{id}/repost`) to trigger fresh AI candidate screening.
- **Shortlist & Interview Scheduling**: Filter screened candidates by competency, GPA, and status; inspect CVs; and dispatch **Brevo** interview invitations with RFC 5545 **`.ics` calendar attachments** (`SendInterviewScheduledAsync`).

### 🛡️ Institutional Admin & Staff Oversight (`frontend-react` + `backend-dotnet`)
- **Document-Backed Account Approvals**: Admins review Business Registration (BR) files and student Campus IDs stored in private Supabase buckets (`verification-docs`) and provision internal staff accounts.
- **AI Evaluation & Internal Memos**: Staff inspect AI match breakdowns, GitHub insights, and hallucination checks, and collaborate via **internal memos** (`MemosController`) that block approval until resolved.
- **Automated Deadline Enforcement**: Background hosted service (`AutoDeclineBackgroundService`) expires `Admin_Approved` offers past their 3-day `DecisionDeadline` and notifies students when their 7-day CV replacement cooldown ends.

### 📱 Student Mobile Experience (`frontend_flutter`)
- **Onboarding & Resume Hub**: Student registration with Campus ID photo upload, draft-capable academic/career profile editor, and PDF CV upload (`%PDF-` signature validation, 10 MB limit, private `student-cvs` bucket, 7-day replacement cooldown).
- **Job Feed & Multi-Criteria Filtering**: Paginated job discovery with search, sorting (newest, closing soon, company A–Z), work arrangement chips (`OnSite`, `Hybrid`, `Remote`), minimum GPA range slider, and eligible year filters.
- **Application & Interview Tracking**: Actionable tabs (`Action Req.`, `Pending`, `History`) enabling students to accept/decline approved offers, acknowledge scheduled interviews, and track real-time notifications.

---

## 🔄 End-to-End Application Lifecycle

```text
Job Posted / Reposted ──▶ Tier-1 SQL Filter & AI Pipeline ──▶ Agent_Evaluated (Webhook)
                                                                     │
  ┌──────────────────────────────────────────────────────────────────┘
  ▼
Staff Review & Memos (HITL Gate) ──▶ Admin_Approved (3-day deadline)
                                           │
                                           ▼
  Company_Scheduled (.ics Invite) ◀── Student_Accepted (Flutter App)
          │
          ▼
  Interview_Acknowledged
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | C#, .NET 8, ASP.NET Core Web API, Entity Framework Core 8, Npgsql, JWT Bearer, Polly, Swagger/OpenAPI |
| **AI & Orchestration** | Python 3.10+, FastAPI, LangGraph, LangChain, Google Gemini (`gemini-3.5-flash-lite`), Groq (`openai/gpt-oss-20b`), `pypdf`, `psycopg2` |
| **Web Frontend** | React 19, TypeScript, Vite, Tailwind CSS, Lucide Icons |
| **Mobile App** | Flutter, Dart 3, Material 3, `http`, `file_picker` |
| **Data & Storage** | PostgreSQL (Supabase), Supabase Private Storage (`verification-docs`, `student-cvs`) |
| **Email & Calendar** | Brevo Transactional SMTP API, RFC 5545 `.ics` Calendar Generation |
| **CI/CD & Testing** | GitHub Actions (`.NET`, `Python`, `React`, `Flutter`), xUnit, PyTest, Flutter Test, ESLint |

---

## 🔑 Demo & Test Credentials

Use the live portal at **[campus-placement-system-rouge.vercel.app](https://campus-placement-system-rouge.vercel.app/)** with the role-specific accounts below:

| Role | Email | Password | Destination / Access |
| :--- | :--- | :--- | :--- |
| **Company Staff** | `<STAFF_EMAIL>` | `<STAFF_PASSWORD>` | **Staff Dashboard** (Students Directory, Jobs Directory & AI Approvals) |
| **Company HR** | `<COMPANY_HR_EMAIL>` | `<COMPANY_HR_PASSWORD>` | **Company HR Dashboard** (Job Drives, Shortlisted Cohort & Interview Scheduling) |
| **Admin** | `<ADMIN_EMAIL>` | `<ADMIN_PASSWORD>` | **Admin Approvals Dashboard** (Pending Registrations & Staff Provisioning) |
| **Institutional Admin (Seeded)** | `admin@campusai.edu` | `Admin@2025` | Default startup-seeded admin account (`Program.cs`) |
| **Pending Recruiter (HR)** | `c.vance@acmeglobal.tech` | `Vanguard#2024Secure!` | Example pending HR account routed to **Pending Approval Screen** |

---

## 🚀 Local Development & Verification

> For full environment variable and Supabase setup instructions, see [SETUP_GUIDE.md](SETUP_GUIDE.md).

### 1. Backend API (`backend-dotnet`)
```bash
cd backend-dotnet
dotnet restore
dotnet ef database update
dotnet run
```
Swagger UI: `http://localhost:5168/swagger` (or `https://localhost:7198/swagger`)

### 2. AI Microservice (`ai-service-python`)
```bash
cd ai-service-python
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1 | macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
OpenAPI Docs: `http://127.0.0.1:8000/docs`

### 3. Web Portal (`frontend-react`)
```bash
cd frontend-react
npm install
npm run dev
```
Web App: `http://localhost:5173`

### 4. Student Mobile App (`frontend_flutter`)
```bash
cd frontend_flutter
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:5168/api
```

### 🧪 Running Tests & Checks
```bash
# .NET Unit Tests
dotnet test backend-dotnet.Tests/backend-dotnet.Tests.csproj

# Python AI Agent Tests
cd ai-service-python && pytest -q

# React Type-check & Production Build
cd frontend-react && npm run build

# Flutter Static Analysis & Widget Tests
cd frontend_flutter && flutter analyze && flutter test
```

---

## 📁 Repository Structure

```text
Campus-Placement-System/
├── .github/workflows/      # CI pipelines (.NET, Python, React, Flutter)
├── backend-dotnet/         # ASP.NET Core 8 Web API, EF Core models, migrations & services
├── backend-dotnet.Tests/   # xUnit unit tests for backend services & controllers
├── ai-service-python/      # FastAPI + LangGraph multi-agent evaluation microservice
├── frontend-react/         # React 19 + TypeScript web portal (Admin, HR, Staff)
├── frontend_flutter/       # Flutter mobile application (Student portal)
├── SETUP_GUIDE.md          # Developer environment & Supabase configuration guide
└── README.md
```

---

## 👥 Collaboration

Developed as a 4-member software engineering team project spanning distributed backend APIs, multi-agent AI orchestration, web administration dashboards, and cross-platform mobile development.
