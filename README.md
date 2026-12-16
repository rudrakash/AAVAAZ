# AAVAAZ AI – AI-Assisted First-Contact Assessment

A proof-of-concept built for a Smart India Hackathon (SIH) idea for the National Helpline Against Atrocities. It analyses an audio recording to support first-contact assessment and prioritisation.

## What it does
- Transcribes speech with Whisper (`base` model)
- Extracts pitch, energy and pause features with Librosa
- Finds fear, threat and distress keywords in the transcript
- Gives a 0–100 score and a level: Low, Moderate, High or Critical

## Limitations
- The score uses English transcript keywords only; voice features are displayed but not scored.
- Keyword matching misses context and negation.
- This is not a validated assessment tool. Human oversight is required.

## Run it locally
You need Python, Node.js and FFmpeg.

Backend:

    cd backend
    pip install -r requirements.txt
    uvicorn main:app --reload

Frontend, in a second terminal:

    cd frontend
    npm install
    npm run dev

Open the address Vite prints and upload an audio file.
