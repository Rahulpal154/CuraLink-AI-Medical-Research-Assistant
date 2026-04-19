# 🔬 CuraLink — AI Medical Research Assistant

> A full-stack MERN application powered by open-source LLMs that retrieves, ranks, and synthesises peer-reviewed medical research and clinical trials into personalised, source-backed answers.

---

## ✨ Features

- **3-source parallel retrieval** — PubMed, OpenAlex, ClinicalTrials.gov simultaneously
- **Deep retrieval pool** — 200+ candidates fetched, filtered down to top 6–8 results
- **Multi-factor ranking** — relevance · recency · citation count · source credibility
- **Open-source LLM reasoning** — Ollama (Llama 3 / Mistral) or HuggingFace Inference API
- **Multi-turn conversations** — full context awareness across follow-up questions
- **Personalised responses** — patient name, condition, location all factor into answers
- **Structured output** — condition overview · insights · trials · sources · follow-up suggestions
- **MongoDB session storage** — conversations persisted across page reloads

---

## 🗂 Project Structure

```
curalink/
├── backend/
│   ├── server.js                  # Express app entry point
│   ├── models/Conversation.js     # MongoDB schema
│   ├── routes/
│   │   ├── chat.js                # Main chat endpoint
│   │   ├── research.js            # Standalone research endpoint
│   │   └── sessions.js            # Session management
│   └── services/
│       ├── openalexService.js     # OpenAlex API retrieval
│       ├── pubmedService.js       # PubMed (NCBI) retrieval
│       ├── clinicalTrialsService.js # ClinicalTrials.gov retrieval
│       ├── rankingService.js      # Multi-factor ranking engine
│       └── llmService.js          # Ollama + HuggingFace LLM
└── frontend/
    └── src/
        ├── App.jsx                # Root component + state
        ├── components/
        │   ├── OnboardingModal.jsx # Patient context form
        │   ├── Sidebar.jsx         # Stats + session info
        │   ├── ChatWindow.jsx      # Message list
        │   ├── MessageBubble.jsx   # Full response renderer
        │   ├── PublicationCard.jsx # Research paper card
        │   ├── TrialCard.jsx       # Clinical trial card
        │   ├── InputPanel.jsx      # Chat input + suggestions
        │   └── TypingIndicator.jsx # Loading animation
        └── index.css              # Global design tokens
```

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- MongoDB Atlas account (free tier is fine)
- **One of:** Ollama installed locally OR HuggingFace free account

### 1. Install dependencies

```bash
# Clone or extract the project, then:
cd curalink
npm run install:all
```

### 2. Configure environment

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env`:

```env
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster0.xxxxx.mongodb.net/curalink

# Choose your LLM provider:
LLM_PROVIDER=ollama          # or "huggingface"

# If using Ollama (recommended for demo):
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3

# If using HuggingFace (for cloud deployment):
HF_TOKEN=hf_xxxxxxxxxxxxxxxxxx
HF_MODEL=mistralai/Mistral-7B-Instruct-v0.2
```

### 3. Start Ollama (if using local LLM)

```bash
# Install Ollama from https://ollama.ai
ollama pull llama3      # ~4.7 GB download (one time)
ollama serve            # keeps running in background
```

### 4. Run the app

```bash
# From root curalink/ directory:
npm install             # installs concurrently
npm run dev             # starts both backend (5000) + frontend (5173)
```

Open **http://localhost:5173**

---

## 🔌 API Endpoints

### `POST /api/chat`
Main research + reasoning endpoint.

**Request body:**
```json
{
  "sessionId": "uuid-string",
  "message": "What are the latest treatments for Parkinson's?",
  "disease": "Parkinson's disease",
  "location": "Toronto, Canada",
  "patientName": "John Smith",
  "additionalContext": "Interested in Deep Brain Stimulation"
}
```

**Response:**
```json
{
  "sessionId": "...",
  "llm": {
    "conditionOverview": "...",
    "researchInsights": "... [PUB1] ... [PUB2] ...",
    "clinicalTrialsInsight": "... [TRIAL1] ...",
    "keyTakeaway": "...",
    "followUpSuggestions": ["...", "...", "..."],
    "disclaimer": "..."
  },
  "publications": [{ "title": "...", "abstract": "...", "authors": "...", "year": 2024, "url": "...", "source": "PubMed", "citationCount": 142 }],
  "trials": [{ "title": "...", "status": "RECRUITING", "phase": "Phase 3", "locations": "...", "contact": { "name": "...", "phone": "...", "email": "..." }, "url": "..." }],
  "stats": { "totalRetrieved": 187, "publicationsPool": 162, "trialsPool": 25, "retrievalMs": 2400, "llmMs": 8200 }
}
```

### `GET /api/research?query=...&disease=...&location=...`
Fast retrieval without LLM reasoning.

### `GET /api/sessions/:sessionId`
Load an existing conversation.

### `DELETE /api/sessions/:sessionId`
Clear a session.

### `GET /api/health`
Health check and config info.

---

## 🏗 AI Pipeline Architecture

```
User Input
    │
    ▼
Query Expansion (query + disease context)
    │
    ├──────────────────────────────────────┐──────────────────────┐
    ▼                                      ▼                      ▼
OpenAlex API                          PubMed API         ClinicalTrials.gov
(up to 100 results)               (up to 100 results)    (up to 30 results)
    │                                      │                      │
    └──────────────────────────────────────┘──────────────────────┘
                                           │
                            Deduplication + Merge (~200 candidates)
                                           │
                                    Ranking Engine
                          (relevance · recency · citations · credibility)
                                           │
                               Top 6 publications + Top 4 trials
                                           │
                            LLM Prompt Construction
                       (context + history + ranked results)
                                           │
                          Open-source LLM (Ollama / HuggingFace)
                                           │
                           Structured JSON Response
                   (overview · insights · trials · takeaway · sources)
                                           │
                               MongoDB (session persisted)
                                           │
                              React Frontend (rendered)
```

---

## ☁️ Deployment

### Option A — Railway (backend) + Vercel (frontend)

**Backend on Railway:**
1. Push to GitHub
2. New Railway project → Deploy from GitHub
3. Add environment variables in Railway dashboard
4. Set `LLM_PROVIDER=huggingface` (Ollama won't work in cloud without GPU)
5. Railway gives you a URL like `https://curalink-backend.railway.app`

**Frontend on Vercel:**
1. Create `frontend/.env.production`:
   ```
   VITE_API_URL=https://curalink-backend.railway.app
   ```
2. Update `vite.config.js` proxy target or use axios baseURL
3. `vercel --prod` from the `frontend/` directory

### Option B — Render (free tier)

- Backend: New Web Service → Root Dir: `backend` → Start: `node server.js`
- Frontend: New Static Site → Root Dir: `frontend` → Build: `npm run build` → Publish: `dist`

### Option C — Ngrok (demo only)

```bash
# Great for hackathon demo with local Ollama
npm run dev                    # start both servers
ngrok http 5000                # expose backend
# Update frontend VITE_API_URL to the ngrok URL
```

---

## 🧠 LLM Configuration

### Ollama (recommended for local dev/demo)

```bash
ollama pull llama3        # best quality, ~4.7 GB
# or
ollama pull mistral       # faster, ~4 GB
# or
ollama pull llama3:8b     # balanced
```

Set in `.env`:
```
LLM_PROVIDER=ollama
OLLAMA_MODEL=llama3
```

### HuggingFace Inference API (for deployment)

1. Create account at [huggingface.co](https://huggingface.co)
2. Get token from Settings → Access Tokens
3. Set in `.env`:
```
LLM_PROVIDER=huggingface
HF_TOKEN=hf_xxxxxxxxxxxxxxxx
HF_MODEL=mistralai/Mistral-7B-Instruct-v0.2
```

**Note:** Free tier has rate limits — for demo use, Ollama locally is more reliable.

---

## 📊 Ranking Algorithm

The ranking engine scores each retrieved item on:

| Factor | Publications | Clinical Trials |
|--------|-------------|-----------------|
| Query keyword match in title | +20 pts | +20 pts |
| Query keyword match in abstract | +8 pts | +8 pts |
| Disease match in title | +15 pts | +18 pts |
| Publication year ≤ 1 year old | +25 pts | — |
| Recruiting status (RECRUITING) | — | +25 pts |
| Phase 3 trial | — | +15 pts |
| Citation count (log scale) | up to +25 | — |
| Has contact info | — | +13 pts |
| Source: PubMed | +8 pts | — |
| Content length (abstract > 200 chars) | +8 pts | — |

---

## 🎯 Demo Queries (for hackathon evaluation)

1. **"Latest treatment for lung cancer"**
2. **"Clinical trials for diabetes"** — with location: `United States`
3. **"Top researchers in Alzheimer's disease"**
4. **"Recent studies on heart disease"**
5. **"Deep Brain Stimulation"** — with disease: `Parkinson's Disease`

Then test multi-turn: after query 1, ask **"Can I take Vitamin D?"** — it should use lung cancer context.

---

## 📝 Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18 + Vite |
| Backend | Node.js + Express |
| Database | MongoDB + Mongoose |
| LLM | Ollama (Llama 3 / Mistral) or HuggingFace |
| Research APIs | PubMed (NCBI), OpenAlex, ClinicalTrials.gov |
| Deployment | Railway / Render / Vercel |

---

## ⚕️ Disclaimer

CuraLink is for **research and educational purposes only**. It does not provide medical advice. Always consult a licensed healthcare professional for medical decisions.

---

*Built for the CuraLink AI Medical Research Assistant Hackathon by Humanity Founders.*
