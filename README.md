<div align="center">

# Jugaad

### An AI powered bazaar for how Bharat actually shops.

Jugaad is a voice-first shopping app where buyers negotiate prices with an AI shopkeeper in their own language, and vendors control the negotiation through a hidden floor price and a chosen AI persona. 

[![Hackathon](https://img.shields.io/badge/Meesho-Scripted%20By%20Her%202026-7c3aed?style=for-the-badge)](https://jugaad-omega.vercel.app/)
[![Status](https://img.shields.io/badge/status-live%20in%20production-success?style=for-the-badge)](https://jugaad-omega.vercel.app/)
[![Languages](https://img.shields.io/badge/languages-13%20Indian%20languages-orange?style=for-the-badge)](#ai-integration)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](#tech-stack)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.11+-009688?logo=fastapi)](#tech-stack)
[![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.3%2070B-F55036)](#ai-integration)
[![Sarvam](https://img.shields.io/badge/Voice-Sarvam%20Saaras%20v3%20+%20Bulbul%20v3-blueviolet)](#ai-integration)
[![Qdrant](https://img.shields.io/badge/Search-Qdrant%20+%20Qwen3%20Embeddings-DC244C)](#ai-integration)
[![WebSocket](https://img.shields.io/badge/Realtime-WebSocket-1abc9c)](#architecture)

</div>

---

> *Jugaad (n.), the Indian art of the clever, frugal fix. A workaround that just... works.*


| Buy Now | Negotiate |
|---|---|
| Pay the listed price instantly | Open a live voice session with Jugaad, your AI shopkeeper |


---

## Live deployment

| Service | URL | Demo login | Password |
|---|---|---|---|
| Buyer app | https://jugaad-omega.vercel.app/ | `bhoomigundecha@gmail.com` | `bhoomi123` |
| Vendor app | https://jugaad-vendor.vercel.app/ | `rajesh@jugaad.com` | `jugaad123` |
| Backend API | https://jugaad-backend-qsa7.onrender.com | none needed | none needed |
| Demo video | https://youtu.be/eGE_AO2wWJk?si=lqKXHCTlozbf6HXv | | |
| Source code | https://github.com/bhoomigundecha/Jugaad | | |


---



```

---

## Running locally

### Step 0: Prerequisites

- Python 3.11+ and Node.js 20+
- Four API keys, all with free tiers: [Groq](https://console.groq.com), [Sarvam AI](https://www.sarvam.ai/), [Nebius AI Studio](https://studio.nebius.ai/), [Qdrant Cloud](https://cloud.qdrant.io/)

```bash
git clone https://github.com/bhoomigundecha/Jugaad.git
cd Jugaad
```

### Step 1: Backend (port 8000)

```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                               # then fill in your keys
uvicorn main:app --reload
```

`backend/.env`:

```env
GROQ_API_KEY=...
SARVAM_API_KEY=...
NEBIUS_API_KEY=...
QDRANT_ENDPOINT_URI=https://<cluster>.cloud.qdrant.io
QDRANT_API_KEY=...
DATABASE_URL=sqlite:///./jugaad.db
FRONTEND_URL=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

The database auto seeds all 936 products on first boot if empty. You can also seed manually with `python seed.py`. To build the vector search index once, run `python scripts/ingest_qdrant.py`.

### Step 2: Buyer app (port 3000)

```bash
cd frontend
npm install
npm run dev
```

Optional `frontend/.env.local` (defaults to localhost:8000):

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

### Step 3: Vendor app (port 5173)

```bash
cd vendor
npm install
npm run dev
```

Optional `vendor/.env` (defaults to localhost:8000 / localhost:3000):

```env
VITE_API_URL=http://localhost:8000
VITE_FRONTEND_URL=http://localhost:3000
```

### Step 4: Verify the build

1. **Catalog**: open http://localhost:3000. All 936 real products load with images and prices from the backend.
2. **Voice discovery**: tap voice mode and say *"mujhe do hazar rupaye ke andar sneakers dikhao"*. Real results within budget come back.
3. **Negotiation**: open a negotiable product, tap Negotiate, haggle. Try pushing below the floor price; the agent will not close there.
4. **Language switching**: reply in English mid negotiation. The agent switches languages turn by turn.
5. **Two sided sync**: sign up as a new vendor at http://localhost:5173, list a product with a floor price and persona. It appears on the buyer app immediately.

---
