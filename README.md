<div align="center">

# 🎙️ Intervau.AI

### *AI-Powered Mock Interview Platform with Real-Time Engagement Analysis*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-≥16.0-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.x-010101?logo=socket.io&logoColor=white)](https://socket.io/)

**Final Year Project — B.S. Computer Science | Sukkur IBA University | 2026**

*Developed by [Muhammad Rizwan Rajput](https://linkedin.com/in/rajput-rizwan)*

---

[📸 Demo](#-screenshotsdemo) · [🚀 Quick Start](#-installation--setup) · [📖 API Docs](#-api-documentation) · [🗺️ Roadmap](#️-future-improvements--roadmap)

</div>

---

## 📌 Overview

The modern hiring process is broken for candidates. Most people fail interviews not because they lack skills, but because they never had a safe, realistic environment to practice in.

**Intervau.AI** is a full-stack AI-powered interview preparation and simulation platform that changes this. It offers:

- **Candidates** — a realistic mock interview environment driven by large language models, with real-time computer vision–based engagement monitoring and automated performance feedback.
- **HR Professionals** — a complete interview management suite to create job positions, design interview templates, invite candidates via shareable links, and review structured AI-generated performance reports.

> A professor reading this README should understand the project within 30 seconds: it is an end-to-end platform where AI simulates a technical interviewer, watches the candidate's facial engagement through the webcam, evaluates answers intelligently, and produces a scored feedback report — all without a human interviewer present.

---

## ✨ Key Features

### 🤖 AI Interview Engine
- **AI Mock Interview Sessions** — Fully autonomous interview sessions powered by OpenRouter (supports GPT-4o-mini, Mistral, DeepSeek, Gemini, and Qwen models). The AI adapts follow-up questions based on candidate responses.
- **Dynamic Question Generation** — Position-aware question sets generated from job descriptions, with configurable difficulty (easy / medium / hard) and question count.
- **Intelligent Answer Evaluation** — Each candidate answer is scored using LLM-based classification; responses are checked for relevance, completeness, and quality before being accepted.

### 👁️ Real-Time Engagement Analysis (Computer Vision)
- **Facial Landmark Tracking** — Uses **MediaPipe Face Mesh** (468 landmarks) with a custom **PyTorch** model to predict candidate engagement level in real time from webcam frames.
- **Socket.IO Streaming** — Video frames are streamed from the browser, analyzed by a dedicated **FastAPI** microservice, and engagement scores are pushed back to the client in real time.
- **Engagement Metrics** — Per-session engagement timeline, attention score, and a final engagement summary appended to the interview report.

### 📄 Resume Analysis
- **Resume Parser** — Extracts structured sections (experience, education, skills) from uploaded PDF/DOCX resumes using `pdf-parse` and `mammoth`.
- **Skill Extraction** — Hybrid NLP + fuzzy-matching pipeline against a curated skill dictionary of 700+ technical and domain skills.
- **Job–Resume Match Scoring** — Calculates a percentage match score between the candidate's resume and the target job description, and identifies skill gaps.
- **Cloud Storage** — Resume files are uploaded to **Cloudinary** for persistent, secure storage.

### 🏢 HR Dashboard & Interview Management
- **Job Positions** — HR users create and manage open job positions with full descriptions.
- **Interview Templates** — HR designs structured question banks per role, with configurable settings and a shareable link for candidates.
- **Candidate Management** — View all applicants, track interview completion status, and access full session transcripts.
- **AI-Generated Reports** — Structured performance summaries with per-question scores, overall rating, and engagement analysis.

### 🔐 Authentication & Security
- **Role-Based Access Control** — Three roles: `candidate`, `hr`, `admin`, each with a dedicated dashboard.
- **JWT Authentication** — Access token (15 min) + refresh token (7 days) with secure HttpOnly cookie support.
- **Email Verification** — Users verify their email before account activation.
- **Device/Session Management** — Users can view and revoke active login sessions from any device.
- **Password Reset** — Full forgot-password → email OTP → reset flow.

### 🌐 Public Interview Links
- HR can share a unique public URL with a candidate for a one-time AI-conducted interview — no account required for the candidate.

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 (Vite + TypeScript) | SPA framework, component architecture |
| Tailwind CSS | Utility-first styling |
| Framer Motion | Animations and page transitions |
| Socket.IO Client | Real-time engagement data streaming |
| React Router DOM v7 | Client-side routing |
| html2canvas + jsPDF | Export interview reports as PDF |
| React Dropzone | Resume file upload |

### Backend — Node.js / Express.js
| Technology | Purpose |
|---|---|
| Node.js + Express.js (TypeScript) | Primary REST API server |
| Socket.IO | Real-time WebSocket server for engagement streaming |
| Mongoose + MongoDB Atlas | Database ORM and cloud database |
| JWT + bcryptjs | Authentication and password hashing |
| Multer + pdf-parse + Mammoth | Resume file handling and parsing |
| Cloudinary | Cloud file storage (resumes, avatars) |
| Nodemailer (SMTP/Gmail) | Transactional email (verification, password reset) |
| Winston | Structured logging |
| Helmet + CORS | Security middleware |
| Redis (optional) | Session caching |
| OpenRouter API | LLM routing (GPT-4o-mini, Mistral, DeepSeek, Gemini, Qwen) |

### AI / Python Services
| Technology | Purpose |
|---|---|
| FastAPI (Python 3.x) | Microservice wrapper for both AI services |
| PyTorch 2.x + TorchVision | Custom engagement prediction model (computer vision) |
| MediaPipe Face Mesh | 468-point facial landmark detection |
| OpenCV (cv2) | Frame capture and image preprocessing |
| NumPy + Pandas | Feature vector computation |
| spaCy / Fuzzy Matching | NLP pipeline for skill extraction in resume analyzer |

### Database & Storage
| Service | Role |
|---|---|
| MongoDB Atlas | Primary database (users, sessions, questions, reports) |
| Cloudinary | Resume and avatar cloud storage |
| Redis | Optional session/token caching |

### DevOps & Tooling
| Tool | Purpose |
|---|---|
| Docker + Docker Compose | Multi-service containerization |
| Nginx | Frontend reverse proxy (production) |
| Vite | Frontend build tool |
| Jest | Backend unit testing |
| ESLint + Prettier | Code quality and formatting |

---

## 🏗️ System Architecture

The system is composed of **three independently runnable services** that communicate over HTTP and WebSocket:

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                          │
│   React SPA (Vite) · Tailwind · Framer Motion · Socket.IO       │
└──────────┬─────────────────────────┬────────────────────────────┘
           │ REST (HTTP)             │ WebSocket (Socket.IO)
           ▼                         ▼
┌──────────────────────┐   ┌────────────────────────────────────┐
│  Node.js / Express   │   │     FastAPI Engagement Service     │
│  Backend (Port 5000) │   │     (Python · Port 8000)           │
│                      │   │                                    │
│  • Auth / JWT        │   │  • MediaPipe Face Mesh             │
│  • Interview Mgmt    │◄──┤  • PyTorch Engagement Model        │
│  • Mock Interviews   │   │  • OpenCV Frame Processing         │
│  • Resume Parsing    │   │  • REST: /analyze-frame            │
│  • AI via OpenRouter │   └────────────────────────────────────┘
│  • Socket.IO Server  │
└──────────┬───────────┘
           │
     ┌─────┴──────────────┐
     │                    │
     ▼                    ▼
┌─────────────┐   ┌──────────────┐
│ MongoDB     │   │  Cloudinary  │
│ Atlas       │   │  (Files)     │
└─────────────┘   └──────────────┘

Separate Python Microservice (Port 8001):
┌──────────────────────────┐
│ Resume Analyzer Service  │
│  • resume_parser.py      │
│  • skill_extractor.py    │
│  • job_matcher.py        │
│  POST /analyze           │
└──────────────────────────┘
```

> **Note:** A visual architecture diagram image will be added here once finalized.
> `![System Architecture](./assets/architecture.png)`

---

## 📸 Screenshots / Demo

> Replace the placeholders below with actual screenshots from your running application.

| Screen | Preview |
|---|---|
| Landing Page | `[ADD SCREENSHOT: Landing page]` |
| Candidate Dashboard | `[ADD SCREENSHOT: Candidate dashboard]` |
| Mock Interview Session | `[ADD SCREENSHOT: Live AI interview session]` |
| Engagement Analysis | `[ADD SCREENSHOT: Real-time engagement score overlay]` |
| Interview Report | `[ADD SCREENSHOT: AI-generated performance report]` |
| HR Dashboard | `[ADD SCREENSHOT: HR dashboard with candidates list]` |
| Resume Analysis | `[ADD SCREENSHOT: Resume skill match results]` |

**Demo Video**: `[ADD: Link to a screen recording or YouTube demo]`

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure the following are installed on your machine:

- [Node.js](https://nodejs.org/) `>= 16.0`
- [Python](https://www.python.org/) `3.9 – 3.11` (PyTorch compatibility)
- [MongoDB Atlas](https://www.mongodb.com/atlas) account (free tier works)
- [Cloudinary](https://cloudinary.com/) account (free tier works)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) *(optional, for containerized setup)*
- An [OpenRouter](https://openrouter.ai/) API key (free credits available)

---

### 1. Clone the Repository

```bash
git clone https://github.com/rajputrizwan/FYP_BSCS_22.git
cd FYP_BSCS_22
```

---

### 2. Backend Setup (Node.js / Express)

```bash
cd intervau-ai-backend
npm install
```

Create the environment file:

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

Edit `.env` and fill in the required values:

```env
# Server
PORT=5000
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?appName=interview-app
DB_NAME=intervau-ai

# JWT
JWT_SECRET=<your-random-256-bit-secret>
JWT_REFRESH_SECRET=<your-random-256-bit-secret>
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Email (Gmail SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=<your-gmail>@gmail.com
SMTP_PASSWORD=<your-gmail-app-password>
SMTP_FROM=<your-gmail>@gmail.com

# Cloudinary
CLOUDINARY_CLOUD_NAME=<your-cloud-name>
CLOUDINARY_API_KEY=<your-api-key>
CLOUDINARY_API_SECRET=<your-api-secret>

# AI (OpenRouter)
OPENROUTER_API_KEY=<your-openrouter-key>
OPENROUTER_MODEL=mistralai/mistral-small-3.1-24b-instruct:free

# Python Engagement Service URL
PYTHON_SERVICE_URL=http://localhost:8000

# Frontend
FRONTEND_URL=http://localhost:5173
```

Start the backend development server:

```bash
npm run dev
# Server runs on http://localhost:5000
```

---

### 3. Frontend Setup (React / Vite)

```bash
cd ../intervau-ai-frontend
npm install
```

Create the frontend environment file:

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

```env
VITE_API_URL=http://localhost:5000
VITE_PYTHON_SERVICE_URL=http://localhost:8000
```

Start the frontend development server:

```bash
npm run dev
# App runs on http://localhost:5173
```

---

### 4. Python Engagement Analysis Service (FastAPI)

```bash
cd ../engagement_analysis/fastapi_service
```

Create and activate a virtual environment:

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r ../../requirements.txt
```

> **Important:** PyTorch installation varies by platform and CUDA availability. If the above fails, install PyTorch manually from [pytorch.org](https://pytorch.org/get-started/locally/).

Start the FastAPI service:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
# Service runs on http://localhost:8000
```

---

### 5. Python Resume Analyzer Service

```bash
cd ../../resume_analyzer
pip install -r requirements_analyzer.txt
uvicorn main:app --host 0.0.0.0 --port 8001 --reload
# Service runs on http://localhost:8001
```

---

### 6. Docker — Full Stack (Recommended)

A `docker-compose.yml` is provided to run the entire stack with a single command:

```bash
# From the project root
docker-compose up --build
```

This starts:
- `frontend` → `http://localhost:5173`
- `backend` → `http://localhost:5000`
- `mongodb` → `localhost:27017`

---

## 🚀 Usage

### Running Locally (Windows — Batch Scripts)

Use the provided batch scripts on Windows to start services in order:

```bat
:: Step 1 – Start the Python engagement analysis service
START_1_PYTHON_SERVICE.bat

:: Step 2 – Start the Node.js backend
START_2_BACKEND.bat

:: Step 3 – Start the React frontend
START_3_FRONTEND.bat
```

### Running Manually (All Platforms)

Open three separate terminals:

```bash
# Terminal 1 — Backend
cd intervau-ai-backend
npm run dev

# Terminal 2 — Frontend
cd intervau-ai-frontend
npm run dev

# Terminal 3 — Python Engagement Service
cd engagement_analysis/fastapi_service
uvicorn main:app --port 8000 --reload
```

### Smoke Test

```powershell
# Run the full integration smoke test (PowerShell)
.\SMOKE_TEST_ENGAGEMENT.ps1
```

### Backend Tests

```bash
cd intervau-ai-backend
npm test
```

---

## 📂 Project Structure

```
FYP_BSCS_22/
│
├── 📁 intervau-ai-frontend/         # React + Vite + TypeScript SPA
│   ├── src/
│   │   ├── pages/                   # Route-level page components (35 pages)
│   │   │   ├── MockInterviewSession.tsx
│   │   │   ├── AIInterviewSession.tsx
│   │   │   ├── HRDashboard.tsx
│   │   │   ├── CandidateReview.tsx
│   │   │   ├── Resume.tsx
│   │   │   ├── InterviewReport.tsx
│   │   │   └── InterviewHistory.tsx
│   │   ├── components/              # Reusable UI components
│   │   ├── hooks/                   # Custom React hooks
│   │   ├── services/                # API client and service calls
│   │   ├── context/                 # React Context providers
│   │   ├── types/                   # TypeScript type definitions
│   │   └── utils/                   # Helper utilities
│   ├── Dockerfile
│   ├── nginx.conf                   # Production Nginx config
│   └── vite.config.ts
│
├── 📁 intervau-ai-backend/          # Node.js + Express.js REST API
│   ├── src/
│   │   ├── index.ts                 # Server entry point + Socket.IO setup
│   │   ├── routes/                  # API route definitions (12 route files)
│   │   │   ├── auth.ts
│   │   │   ├── mockInterview.ts
│   │   │   ├── interviewSession.ts
│   │   │   ├── interviewFeedback.ts
│   │   │   ├── candidates.ts
│   │   │   ├── positions.ts
│   │   │   └── dashboard.ts
│   │   ├── controllers/             # Route handler logic
│   │   ├── models/                  # Mongoose schemas (16 models)
│   │   ├── middleware/              # Auth, role, validation middleware
│   │   ├── services/                # AI service, email service
│   │   ├── sockets/                 # Socket.IO engagement event handlers
│   │   └── utils/                   # Validators, scoring, error handlers
│   └── Dockerfile
│
├── 📁 engagement_analysis/          # Computer Vision module (Python)
│   ├── fastapi_service/
│   │   └── main.py                  # FastAPI REST wrapper (port 8000)
│   ├── backend/
│   │   ├── Processing/
│   │   │   └── FaceFeatureExtractor.py
│   │   └── models/
│   │       ├── EngagementPredictor.py
│   │       └── best_model_v3.pth    # Trained PyTorch model weights
│   └── README.md
│
├── 📁 resume_analyzer/              # Resume NLP microservice (Python)
│   ├── main.py                      # FastAPI entry point (port 8001)
│   ├── resume_parser.py             # Section extraction (PDF/DOCX)
│   ├── skill_extractor.py           # Hybrid NLP + fuzzy skill tagging
│   ├── skill_dictionary.py          # 700+ curated skill definitions
│   └── job_matcher.py               # Resume-to-JD match scoring
│
├── docker-compose.yml               # Full-stack Docker orchestration
├── requirements.txt                 # Root Python dependencies
├── SETUP_AND_START_PYTHON.bat       # Windows setup helper
├── START_1_PYTHON_SERVICE.bat
├── START_2_BACKEND.bat
├── START_3_FRONTEND.bat
└── SMOKE_TEST_ENGAGEMENT.ps1        # Integration smoke test
```

---

## 📡 API Documentation

All backend API endpoints are prefixed with `/api`.
Authentication uses **Bearer JWT tokens** in the `Authorization` header, or via `accessToken` cookie.

### Auth — `/api/auth`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/register` | ❌ | Register a new user (`candidate` or `hr`) |
| `POST` | `/login` | ❌ | Login and receive access + refresh tokens |
| `POST` | `/logout` | ✅ | Invalidate session |
| `POST` | `/refresh-token` | ❌ | Exchange refresh token for a new access token |
| `GET` | `/me` | ✅ | Get current user profile |
| `PUT` | `/profile` | ✅ | Update profile (name, bio, avatar) |
| `POST` | `/forgot-password` | ❌ | Request password reset email |
| `POST` | `/reset-password` | ❌ | Reset password with emailed token |
| `GET` | `/verify-email` | ❌ | Verify email address (query param: `?token=`) |
| `GET` | `/sessions` | ✅ | List active login sessions |
| `POST` | `/sessions/:id/revoke` | ✅ | Revoke a specific device session |

### Mock Interviews — `/api/interviews/mock-interviews` *(Candidate only)*

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/sessions` | Create a new mock interview session |
| `GET` | `/sessions` | List all past mock interview sessions |
| `GET` | `/sessions/:id` | Get full session detail and transcript |
| `POST` | `/sessions/:id/answers` | Submit an answer for the current question |
| `POST` | `/sessions/:id/complete` | Complete the session and trigger AI summary |
| `DELETE` | `/sessions/:id` | Delete a session |
| `POST` | `/generate-questions` | AI-generate question set for a position |

### Interview Sessions (HR-assigned) — `/api/interview-sessions`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/public/:shareableLink` | Fetch interview by shareable link (public) |
| `POST` | `/start` | Start a candidate interview session |
| `POST` | `/:sessionId/answer` | Submit answer and receive AI follow-up |
| `POST` | `/:sessionId/complete` | Finalize and generate performance report |
| `GET` | `/:sessionId/status` | Check session status |

### HR — Positions, Candidates, Templates

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET/POST` | `/api/positions` | List / create job positions |
| `GET/PUT/DELETE` | `/api/positions/:id` | Manage a specific position |
| `GET` | `/api/candidates` | List all candidates (HR view) |
| `GET` | `/api/candidates/:id` | Get candidate profile + interview history |
| `GET/POST` | `/api/interview-templates` | List / create interview templates |
| `GET` | `/api/dashboard` | Dashboard statistics |

### Python — Engagement Service (`http://localhost:8000`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/analyze-frame` | Body: `{ frame: "<base64>" }` → returns `{ engagementScore, landmarks }` |
| `POST` | `/start-session` | Initialize an engagement tracking session |
| `POST` | `/end-session` | Finalize and return session-level engagement summary |
| `GET` | `/health` | Service health check |

### Python — Resume Analyzer Service (`http://localhost:8001`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/analyze` | Body: `{ resume_text, job_title, job_description }` → match score, skills, gaps |

---

## 🗺️ Future Improvements / Roadmap

- [ ] **Speech-to-Text Integration** — Transcribe verbal responses in real time using Web Speech API or OpenAI Whisper, eliminating typed answers for a more authentic interview feel.
- [ ] **Voice Interview Mode** — Full voice-in / voice-out interview using speech synthesis for AI questions.
- [ ] **Emotion & Sentiment Analysis** — Detect nervousness and confidence from both facial expressions and response text to enrich the feedback report.
- [ ] **Multi-language Support** — Extend beyond English to support Urdu and other regional languages.
- [ ] **Interview Scheduling** — Calendar integration for HR to schedule interviews with automated email reminders.
- [ ] **Candidate Progress Dashboard** — Score trends and improvement metrics across multiple practice sessions.
- [ ] **Admin Panel** — Platform management, user moderation, and usage analytics.
- [ ] **Mobile App** — React Native companion app for on-the-go interview practice.
- [ ] **LTI Integration** — Integration with university LMS platforms (e.g., Moodle) for academic deployment.
- [ ] **Cloud Deployment (CI/CD)** — Production deployment on AWS / GCP / Railway with automated CI/CD pipeline.

---

## 🤝 Contributing

This is an academic solo project developed as a Final Year Project at Sukkur IBA University. External contributions are not expected but are welcome for educational purposes.

If you would like to explore, adapt, or build upon this work:

1. **Fork** the repository.
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m 'feat: add some feature'`
4. **Push** to your branch: `git push origin feature/your-feature-name`
5. **Open a Pull Request** with a clear description of your changes.

> For major changes, please open an issue first to discuss the proposed change.

---

## 📜 License

This project is licensed under the **MIT License**.
See the [LICENSE](./engagement_analysis/LICENSE) file for full terms.

```
MIT License — Copyright (c) 2026 Muhammad Rizwan Rajput
```

---

## 📬 Contact

**Muhammad Rizwan Rajput**
B.S. Computer Science — Sukkur IBA University

| Platform | Link |
|----------|------|
| 🐙 GitHub | [@rajputrizwan](https://github.com/rajputrizwan) |
| 💼 LinkedIn | [linkedin.com/in/rajput-rizwan](https://linkedin.com/in/rajput-rizwan) |
| 📧 Email | mrizwan2702@gmail.com |

---

<div align="center">

*Built with ❤️ as a Final Year Project — Sukkur IBA University, 2026*

</div>
