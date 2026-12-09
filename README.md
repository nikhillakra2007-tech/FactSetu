# FACTSETU (फैक्टसेतु) — Bridge to Trustworthy Information
> **Evidence-First Fact Verification Platform for Rural & Multilingual Communities**  
> *Problem Statement 06: Trustworthy Digital Information Verification for Rural Communities (Social Impact)*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-fact--setu.vercel.app-166534?style=for-the-badge&logo=vercel)](https://fact-setu.vercel.app/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Mirror-22C55E?style=for-the-badge&logo=githubpages)](https://nikhillakra2007-tech.github.io/FactSetu/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-nikhillakra2007--tech%2FFactSetu-1E40AF?style=for-the-badge&logo=github)](https://github.com/nikhillakra2007-tech/FactSetu)
[![CI/CD Deployment](https://img.shields.io/github/actions/workflow/status/nikhillakra2007-tech/FactSetu/deploy.yml?branch=main&style=for-the-badge&label=CI%2FCD%20Deploy)](https://github.com/nikhillakra2007-tech/FactSetu/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

---

## 🌐 Live Deployment & Links
- **🚀 Primary Live Web App (Vercel)**: **[https://fact-setu.vercel.app/](https://fact-setu.vercel.app/)**
- **⚡ Secondary Mirror (GitHub Pages)**: **[https://nikhillakra2007-tech.github.io/FactSetu/](https://nikhillakra2007-tech.github.io/FactSetu/)**
- **📂 GitHub Repository**: **[https://github.com/nikhillakra2007-tech/FactSetu](https://github.com/nikhillakra2007-tech/FactSetu)**
- **⚡ Status**: The web app is live on Vercel (global edge CDN, auto-deployed from `main`). See [What runs live](#-what-runs-live-and-what-needs-the-backend) below for what the public demo actually verifies and what needs the backend + a Gemini API key.

---

## 🎯 The Problem & Challenge
In rural and low-digital-literacy communities, citizens frequently receive viral WhatsApp messages, SMS alerts, and social media flyers regarding government schemes, banking rules, and medical advisories. Without easy access to official gazettes, rural citizens often fall victim to financial frauds, phishing links, and rumors.

**FACTSETU** bridges this digital divide by providing an accessible, bilingual, evidence-grounded verification platform that checks claims against official government portals with full transparency, voice support, and low-bandwidth optimization.

---

## ✨ Key Features & Capabilities

### 1. 🔍 Multimodal Claim Verification
- **Text Queries**: Paste any viral forward or news message in English or Hindi.
- **Screenshot & Photo OCR**: Upload smartphone screenshots, newspaper clippings, or pamphlets. Automatically extracts verbatim text using Google Gemini Vision.
- **Voice-First Input**: Tap the microphone to speak naturally in Hindi or English using Web Speech recognition — no typing required for elderly or low-literacy citizens.

### 2. ⚡ 2G Data-Saver & Ultra-Low Bandwidth Mode
- **Under 15 KB Total Payload**: Automatically detects slow 2G/3G connections or toggles via the `⚡ 2G Lite` header switch.
- **On-Device Canvas Compression**: Rescales multi-megapixel phone camera photos (8MB–12MB) on the device's CPU down to ~100KB in under 150ms *before upload*, preventing network timeouts on spotty rural 2G connections.
- **GPU & Battery Friendly**: Strips heavy CSS blurs and ambient animations for smooth 60fps rendering in direct sunlight on budget smartphones.

### 3. 🔊 Pure Hindi Audio Narration ("सुनें / Listen")
- Uses native browser speech hardware (`hi-IN`, `Google हिन्दी`, `Kalpana`, `Hemant`) with **zero network audio transfer**.
- Translates verdict labels into natural, conversational Hindi (*"सत्यापन परिणाम: यह दावा असत्य और खंडित है। कारण: ..."*).

### 4. 👥 Community Misinformation Radar & 1-Tap Scam Reporting
- Real-time radar of rumors circulating across Indian states (e.g., *₹5,000 festive relief scam, electricity disconnection SMS fraud, Ayushman Bharat ₹5 lakh cover*).
- **1-Tap Community Defense**: Citizens tap *"मुझे भी यह मिला / I received this too"* to report viral messages and protect neighboring villagers.

### 5. 🏛️ Authoritative Source Trust Hierarchy (Level 1–5)
- Grounded in official regulatory bodies and portals:
  - **Level 5**: Press Information Bureau (PIB Fact Check), Reserve Bank of India (RBI), National Payments Corporation of India (NPCI), UIDAI Aadhaar, National Health Authority (NHA PM-JAY), ISRO.
  - **Level 4**: World Health Organization (WHO), Election Commission of India (ECI), Ministry Portals (`gov.in` / `nic.in`).

### 6. 🧠 Transparent 5-Step AI Reasoning Trail & Provenance Flow
- Visual step-by-step audit log:
  1. Claim Extraction & Entity Normalization
  2. Registry Index Lookup
  3. Context Retrieval & Cross-Examination
  4. Evidence Conflict & Support Mapping
  5. Verdict Synthesis with Plain-Language "Why?" Explanation

---

## 🏗️ System Architecture & Workflow

```mermaid
graph TD
    A[Citizen Input: Text / Photo / Voice] --> B{Network Detection}
    B -->|2G / Low Bandwidth| C[On-Device Canvas Compressor ~100KB]
    B -->|4G / WiFi| D[Standard Multipart Stream]
    C --> E[FastAPI Verification Gateway]
    D --> E
    E --> F[Gemini Multimodal Intelligence]
    F --> G[(Authoritative Registries: PIB / RBI / UIDAI)]
    G --> H[Evidence Conflict & Support Evaluator]
    H --> I[Verdict Formulation: VERIFIED / CONTRADICTED / UNCERTAIN]
    I --> J[Plain-Language Explanation in Hindi & English]
    J --> K[Web Speech Zero-Data Audio Narration]
    J --> L[Community Defense Radar]
```

---

## 🛠️ Technology Stack

| Component | Technologies Used |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS / Vanilla CSS, Lucide Icons, Lenis Smooth Scroll |
| **Speech & Audio** | Native Web Speech API (`SpeechSynthesisUtterance` + `SpeechRecognition`) |
| **Backend** | Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy, Alembic |
| **AI & Multimodal Vision** | Google Gemini (default `gemini-3.5-flash-lite`, configurable via `GEMINI_MODEL`), multimodal image input |
| **Deployment & CI/CD** | Vercel (Edge CDN), GitHub Actions (`deploy.yml`), Netlify |

---

## 🚀 Quickstart & Local Setup

### Prerequisites
- **Node.js**: v18+ (Node 20+ recommended)
- **Python**: 3.10+
- **Google Gemini API Key** (optional for live backend LLM queries; offline fallback included)

### 1. Clone the Repository
```bash
git clone https://github.com/nikhillakra2007-tech/FactSetu.git
cd FactSetu
```

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Open **`http://localhost:5173`** in your browser.

### 3. Backend Setup (Optional for Local API)
```bash
cd ../backend
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

---

## 🧪 Illustrative Verdicts (bundled demo records)

These are the example verdicts shipped with the offline demo engine. They illustrate the output format; they are not a substitute for a live check of the official portals.

| Example claim | Demo verdict | Confidence | Grounding |
| :--- | :---: | :---: | :--- |
| UPI payments banned after 10 PM | **CONTRADICTED** | HIGH | RBI / NPCI UPI operations |
| PM-KISAN: enrollment is fully automatic | **CONTRADICTED** | HIGH | PM-KISAN guidelines (e-KYC + land seeding required) |
| Ayushman Bharat ₹5 lakh cover | **VERIFIED** | HIGH | National Health Authority (PM-JAY) |
| ISRO Chandrayaan-3 south-pole landing | **VERIFIED** | HIGH | ISRO mission records |
| WhatsApp ₹10,000 recharge gift | **CONTRADICTED** | HIGH | PIB Fact Check advisories |

## 🧪 Tests

```bash
cd backend
pip install -r requirements.txt
python -m pytest tests -q      # 30 tests: models, auth, ingestion, verification engine
```

The backend suite creates its own SQLite schema, so it runs on a clean clone and in CI (`.github/workflows/backend-tests.yml`).

## 🌐 What runs live, and what needs the backend

- **Live on Vercel / GitHub Pages**: the React app only. With no API behind `/api`, every verification is answered by the bundled offline demo engine (`simulateVerification` in `frontend/src/services/api.ts`) and the result screen labels it as an **offline demo** result.
- **Real, evidence-backed verification** needs the FastAPI backend running (`uvicorn app.main:app`, SQLite by default) plus a `GEMINI_API_KEY`. In that mode results come from retrieved evidence and Gemini's comparison, and the UI marks them as live backend results.
- **No result is ever presented as fact-checked when it came from the demo engine.**

---

## 👥 Contributors & Acknowledgements
- **Developed by**: [Nikhil Lakra](https://github.com/nikhillakra2007-tech)
- **Problem Statement**: PS 06 — Trustworthy Digital Information Verification for Rural Communities (Social Impact)
- **Dedicated to**: Making trustworthy digital information universally accessible to every citizen in India.
