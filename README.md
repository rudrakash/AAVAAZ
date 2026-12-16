# AAVAAZ AI – AI-Assisted First-Contact Assessment

AAVAAZ is a proof-of-concept that analyses an audio recording to support first-contact assessment and prioritisation. It was built for a Smart India Hackathon (SIH) idea for the National Helpline Against Atrocities.

## Features

- Upload an audio file (WAV, MP3, M4A or OGG)
- Speech-to-text transcription with Whisper
- Voice feature extraction with Librosa: pitch, energy and pauses
- Detection of fear, threat and distress keywords
- A 0–100 score with a risk level: Low, Moderate, High or Critical

## How It Works

1. The React dashboard sends the audio file to the FastAPI backend.
2. Librosa extracts voice features.
3. Whisper transcribes the speech.
4. Keywords in the transcript are matched and scored.
5. The dashboard displays the transcript, features, keywords and risk level.

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite |
| Backend | Python, FastAPI |
| Speech and audio | Whisper (base model), Librosa, NumPy |

## Getting Started

### Prerequisites

Python, Node.js and FFmpeg.

### Backend

```bash
cd backend
pip install fastapi uvicorn python-multipart openai-whisper librosa numpy
python -m uvicorn main:app --reload
```

Wait for "Application startup complete". The first run downloads the Whisper model.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the link Vite prints, upload an audio file and click **Analyse**.

## Limitations

- The score is based only on English keywords in the transcript. Voice features are shown but not scored.
- Keyword matching does not understand context or negation.
- The tool has not been validated and must not replace human judgement.

## Future Work

- Include voice features in the score
- Add Indian language support
- Use context-aware text classification
- Test with suitable data and expert review

## Author

Rudrakash Agarwal – [GitHub](https://github.com/rudrakash)
