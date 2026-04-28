# chat-app 🤖

A streaming AI chat app built while learning from zero.

## Stack
- FastAPI (Python backend)
- React + Next.js (frontend)
- Groq API — Llama 3.3 70B (LLM)
- Server-Sent Events for streaming

## How to run
1. Clone the repo
2. Backend: `cd chat-app` → create `.env` with your `LLM_API_KEY=your_groq_key` → `pip install -r requirements.txt` → `uvicorn main:app --reload`
3. Frontend: `cd joke-app` → `npm install` → `npm run dev`

simple and easys