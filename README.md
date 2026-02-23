# Vaani AI 🎙️

Offline voice-based English speaking tutor for Hindi speakers.

## 🔥 Features
- 100% on-device AI
- Works without internet
- Zero API cost
- Real-time voice conversation
- Privacy-first

## 🧠 Tech Stack
- whisper.cpp (speech to text)
- llama.cpp + Phi-3 Mini (LLM)
- FastAPI backend
- React frontend

## ▶️ Run locally

### Backend
cd backend
source venv/bin/activate
uvicorn main:app --reload

### Frontend
npm install
npm run dev

## 📥 Download models

Place models manually inside:

/models