# 🚀 SkillStack AI

> **One platform for engineering students** — academic tracking, interview prep, coding analytics, and AI tutoring, unified under a multi-provider AI engine.

SkillStack AI bridges the gap between fragmented student tools by consolidating CGPA management, mock interviews with biometric proctoring, competitive programming dashboards, and resume building into a single intelligent ecosystem.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────┐
│           Frontend (HTML5 + Tailwind CSS)    │
│   MediaPipe FaceMesh (client-side, 0ms lag) │
└───────────────────┬─────────────────────────┘
                    │ REST API
┌───────────────────▼─────────────────────────┐
│         Flask Backend (Blueprints)           │
│  /academic  /interview  /coding  /resume     │
└──────┬──────────────────────────┬────────────┘
       │                          │
┌──────▼──────┐         ┌────────▼────────────┐
│  MongoDB    │         │    AI Provider Chain │
│  Atlas      │         │  Gemini 1.5 Flash    │
│  (6 colls.) │         │    → OpenAI (fallback│
└─────────────┘         │    → NVIDIA NIM      │
                        └─────────────────────┘
```

**Key architectural decisions:**
- **Multi-AI fallback chain** with exponential backoff — Gemini → OpenAI → NVIDIA NIM, ensuring zero downtime on rate limits
- **Blueprint-based modular Flask** — separate blueprints for academic, interview, coding, and resume domains
- **MediaPipe FaceMesh over TensorFlow.js** — chosen for real-time client-side inference with no server round-trip latency
- **MongoDB caching** for coding platform stats to reduce third-party API latency

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3 (Tailwind CSS), JavaScript (ES6+) |
| **Backend** | Python 3.x, Flask (Blueprint architecture) |
| **Database** | MongoDB Atlas (Cloud) |
| **AI Engine** | Google Gemini 1.5 Flash → OpenAI → NVIDIA NIM (fallback chain) |
| **Computer Vision** | MediaPipe Face Mesh (client-side, real-time) |
| **Data Viz** | Chart.js |
| **Scrapers** | BeautifulSoup4 (CodeChef, GFG, HackerRank), LeetCode GraphQL API |
| **Utilities** | jsPDF, html2canvas, PyPDF2, werkzeug |

---

## 💎 Core Modules

### 1. 📊 Academic Dashboard
- **CGPA Visualizer** — Weighted average calculation across semesters with Chart.js graphs
- **Target Goal Tracking** — Set a target CGPA stored in MongoDB; tracks delta each semester
- **Semester Log** — Structured entry for GPA, subjects, and credits per semester
- **Certificates Vault** — Upload and categorize achievement certificates (PDF/Image)
- **Gamified Badges** — Dynamic badge system: Bronze / Silver / Gold based on CGPA thresholds (e.g., Gold for CGPA > 9.0)

### 2. 📚 Virtual Study Room
- **AI Strategic Roadmap** — Upload syllabus PDF → Gemini generates a day-by-day study plan
- **Exam Prep Hub** — Extracts and organizes questions from uploaded Question Banks by unit
- **Oral Mock Exam** — AI-driven Q&A with voice input support
- **AI Chat Tutor** — Markdown-supported chat with YouTube reference links for complex topics

### 3. 🥋 Interview Prep (The Dojo)
The most technically advanced module — a full-stack proctored interview simulator.

- **Biometric Telemetry** via MediaPipe FaceMesh:
  - Eye blink detection (edge-triggered anxiety indicator)
  - Head pose / gaze violation tracking
- **Voice-to-Text** — Real-time Web Speech API transcription
- **AI Evaluation** — 5-axis scoring: Confidence, Anxiety, Fluency, Communication, Accuracy
- **ATS Resume Analyzer** — Resume vs. JD matching with gap analysis and skill recommendations
- **AI Resume Creator** — Multi-template resume generation (Modern, Tech, Creative)
- **JD Decoder** — Summarizes JDs and translates into regional languages (Hindi, Telugu, Tamil, etc.)

### 4. 💻 Coding Master Dashboard
- **Multi-platform aggregation** — LeetCode (GraphQL API), Codeforces, CodeChef, GFG, HackerRank
- **Live Rating Graph** — Historical contest performance via Chart.js
- **MongoDB Caching** — Platform snapshots cached to reduce API call frequency
- **AI Code Analyst** — Paste code → get Big-O complexity analysis and bug detection

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/login` | User authentication |
| `POST` | `/register` | New user registration |
| `GET` | `/dashboard` | Academic dashboard |
| `GET/POST` | `/cgpa` | CGPA tracker and visualizer |
| `POST` | `/upload-certificate` | Certificate vault upload |
| `POST` | `/roadmap` | AI study roadmap generation |
| `POST` | `/ats` | ATS resume scoring vs. JD |
| `POST` | `/resume-create` | AI resume generation |
| `GET` | `/coding` | Coding dashboard aggregator |
| `POST` | `/coding/analyze` | AI code complexity analyzer |
| `GET` | `/interview` | Interview Dojo launcher |
| `POST` | `/api/chat` | AI tutor chat (with fallback chain) |
| `GET` | `/api/config` | Serves client-safe Firebase config |

---

## 📂 Database Schema (MongoDB)

| Collection | Contents |
|---|---|
| `users` | Auth data, hashed passwords (SHA-256), profile info |
| `academic_stats` | User target CGPA, badge progress |
| `semester_stats` | Per-semester GPA, subjects, credits |
| `certificates` | Metadata for uploaded award files |
| `handbooks` | Google Drive links and synced PDF resources |
| `coding_profiles` | Cached LeetCode/Codeforces/CodeChef snapshots |

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/skillstack-ai.git
cd skillstack-ai
```

### 2. Configure environment variables
Create a `.env` file in the root:
```env
FLASK_SECRET_KEY=your_secret_key
MONGO_URI=your_mongodb_atlas_uri
GOOGLE_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_key
NVIDIA_API_KEY=your_nvidia_nim_key
DRIVE_LINK=optional_global_resources_folder_link
```

> ⚠️ **Never hardcode API keys.** Firebase config is served securely via `/api/config` — never exposed in client-side JS.

### 3. Install dependencies
```bash
pip install flask flask-cors pymongo google-generativeai pypdf2 \
  docx2txt beautifulsoup4 requests certifi reportlab python-docx python-dotenv
```

### 4. Run the application
```bash
python app.py
```
App runs at `http://localhost:5000`

---

## 🧪 Testing

```bash
pytest tests/ -v
```

Test coverage includes:
- AI provider fallback chain (Gemini → OpenAI → NVIDIA NIM) with mocked responses
- MongoDB connection and CRUD operations with `mongomock`
- Route response codes for all major endpoints
- File upload security (`secure_filename` validation)

---

## 🔒 Security

| Concern | Implementation |
|---|---|
| Password storage | SHA-256 hashing via `hashlib` |
| File uploads | `werkzeug.utils.secure_filename` prevents path traversal |
| Firebase config | Served via `/api/config` Flask endpoint — never in client JS |
| API keys | All keys in `.env`, loaded via `python-dotenv` |
| Session guard | IIFE in `index.html` validates `localStorage` token on load |

---

## 📈 Future Roadmap

| Feature | Status | Notes |
|---|---|---|
| **MuseTalk Lip-Sync Avatar** | 🔧 In Progress | Server scaffold in `musetalk_local_server.py`; model deployment pending GPU resources |
| **Admin Panel** | 📋 Planned | Usage analytics, user management, flagged session review |
| **Aptitude & Reasoning Module** | 📋 Planned | Timed quizzes with topic-wise performance tracking |
| **Codeforces Live Contest Sync** | 📋 Planned | Migrate from scraping to official Codeforces API |
| **Full Google Drive SDK** | 🔧 Partial | Drive link sync implemented; full SDK integration planned |
| **Real-time Study Rooms** | 📋 Planned | Socket.io collaborative sessions |
| **GitHub Profile Sync** | 📋 Planned | Auto-pull project data into Coding Master profile |
| **DeepFake Detection in Dojo** | 📋 Planned | Detect external aid usage during mock interviews |

---

## 👥 Team

**PS-112 · SkillUp Coder** — Project Street Hackathon, May 2026

| Name |
|---|
| Manju Mukesh Dannina |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
