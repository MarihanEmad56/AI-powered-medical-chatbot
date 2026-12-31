# MedCortex - AI medical assistant (DEPI project)

MedCortex is the project I built during the Generative AI track of the Digital Egypt Pioneers Initiative (DEPI). It is a medical assistant you can chat with: it answers health questions from a medical knowledge base and shows the sources it used, reads an uploaded lab report, prescription or photo of a condition, takes voice input, and suggests doctors and hospitals in Egypt.

The repository has two apps: a Next.js frontend and a FastAPI backend. The backend does the retrieval, clinical reasoning, safety checks, document analysis (OCR and vision), speech-to-text and conversation storage. The frontend is the chat interface, with the answer split into tabs for the diagnosis, lifestyle advice, doctors and sources.

The presentation files in the repository root (`Medora documentation.pdf` and `Medora.pptx`) use the name Medora for the same project. The code and the API use MedCortex.

## What it does

- **Chat**: type a health question and get an answer built from retrieved medical text, with the sources listed next to it. Questions are also routed to focused branches for drugs, nutrition and rehabilitation.
- **Your doctor's report, explained**: if you come home with a lab report, test results or a prescription from your doctor and the numbers or the terms mean nothing to you, upload it and the assistant goes through it the way a doctor would in the consultation room. For a lab report it lists every value with its result, unit, normal range and whether it is low, normal or high, gives one plain sentence on what each value means, then separates the results that are reassuring from the ones worth discussing with your doctor. For a prescription it lists every drug with the dose, how to take it, how often, for how long, what it is for and the main warnings. It ends with a short overall impression and a next step, in plain words, with the exact numbers and names kept.
- **A photo of a condition**: upload a photo of a skin condition, a wound, a rash or an eye. The vision model gives one primary diagnosis with a probability level, then two or three alternatives ranked most likely to least likely, each with the visual clue behind it, and home care tips for the primary one.
- **A file or a scan**: upload a lab report, prescription, referral, discharge summary, radiology report, ECG, X-ray, CT, MRI or ultrasound, as an image or a PDF. The backend classifies the file first, runs OCR when the text is scanned, uses the vision model to read the medical content, and turns it into structured context. The answer then lists the lab values with their normal ranges, the medications and doses, and an impression of the likely conditions.
- **Voice**: record a question in the browser; it is transcribed with Whisper through Groq and sent as text.
- **Lab values**: reference ranges are resolved in code, so the answer reports the value, the normal range and whether it is outside it.
- **Doctors and hospitals**: when the case needs a doctor, the answer names the specialty and how soon to go, and the doctors tab shows nearby doctors with their phone number and rating; it also searches a local Egyptian doctors database by area or governorate, adds doctors from a US registry, and searches hospitals from a local Egyptian hospitals file. The detail is in [Doctors](#doctors).
- **Conversations**: sign up or log in, keep several conversations, rename or delete them, search your history, mark favourites and leave feedback on an answer.
- **Safety layer**: responses are checked before they are returned: confidence thresholds, a hallucination check, a citation validator and a medical disclaimer.

## Doctors

The doctors tab is built from three sources, and they answer two different questions: who is closest to me right now, and who is in my area at all.

**Nearby doctors, when the case needs one.** For any message that describes a symptom, the model adds a referral to the answer with a specialty, a reason and an urgency level (routine, soon or urgent), and the app looks for doctors around your location: a Google Places nearby search inside a 5 km radius, ranked by distance, five results. Each card shows the name, the address, the phone number, the rating with its number of reviews, and a link to open the place on Maps. This path needs the browser location and `GOOGLE_PLACES_API_KEY`; without either, it falls back to the doctors the backend returns.

**Egyptian doctors, searched by area.** A local database of Egyptian clinics and doctors (the `clinics_doctors_egypt` namespace in Pinecone) is the wider search:

- it takes your location from the browser, or the place you name in the question;
- it keeps the doctors inside that area and orders them by distance in rings of 20, 40 and 60 km, so the closest come first, with how well the specialty matches, the rating and the number of reviews deciding the order inside each ring;
- name a governorate, a city or a district and the search covers that whole area instead of the streets around you, so you can look at doctors across the governorate or further out;
- each card shows the name, the specialty, the address, the phone number and the rating with its review count.

The area search uses Egypt's administrative boundaries from a GeoJSON file at `new nodes/egypt_boundaries.geojson` relative to the repository root. That file is not in the repository, so add it to get the governorate and district search; without it the search falls back to your coordinates, or to Cairo if there is no location at all.

**Foreign doctors.** The US NPPES NPI Registry, which is free and needs no key: three doctors per specialty, with the name, the specialty, the address and the phone.

## How the pieces fit

```
Next.js frontend (port 3000)
   |  /api/*  (rewritten in next.config.ts)
   v
FastAPI backend (port 8000)
   |-- POST /chat        retrieval -> clinical reasoning -> safety -> saved conversation
   |-- POST /upload      classify -> OCR / vision -> structured context
   |-- POST /transcribe  Whisper via Groq
   |-- branches          drugs, nutrition, rehab
   |
   |-- Pinecone          medical knowledge base (embeddings: BAAI/bge-large-en-v1.5)
   |-- Groq              chat and reasoning models, speech-to-text
   |-- Gemini            vision model for documents and images
   |-- SQLite            users, conversations, messages, memory, favourites, feedback
```

The frontend never calls the backend URL directly: every request goes to `/api/...` on port 3000 and Next rewrites it to `http://localhost:8000`. That rewrite is what keeps the browser free of CORS problems in development.

## Tech stack

| Layer | What is used |
| --- | --- |
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, axios, lucide-react |
| Backend | FastAPI, SQLAlchemy 2, Pydantic settings, Uvicorn |
| Auth | JWT (python-jose), passlib with bcrypt, Google sign-in |
| Retrieval | LangChain, langchain-pinecone, langchain-huggingface, Pinecone |
| Models | Groq for chat, reasoning and speech-to-text; Gemini for vision; HuggingFace embeddings |
| Documents | PaddleOCR (primary) and EasyOCR (fallback), PDF text extraction, Gemini vision |
| Data | SQLite by default (any SQLAlchemy database URL works), `egypt_hospitals_full.json` for hospital search |

## Project structure

```
AI-powered-medical-chatbot/
├── egypt_hospitals_full.json        # hospital data used by /egyptian-hospitals
├── Medora documentation.pdf         # project documentation
├── Medora.pptx                      # presentation
└── DEPI/
    ├── backend/
    │   ├── alembic/                 # migrations (one revision)
    │   ├── alembic.ini
    │   ├── app/
    │   │   ├── api/                 # auth, chat, conversations, messages, history,
    │   │   │                        # upload, transcribe, drugs, nutrition, rehab,
    │   │   │                        # egyptian-doctors, egyptian-hospitals
    │   │   ├── ai/
    │   │   │   ├── retrieval/       # rag_pipeline, retrievers, embedder, reranker
    │   │   │   ├── clinical/        # lab interpreter, drug checker, doctor finder,
    │   │   │   │                    # lifestyle, risk, recommendation engines
    │   │   │   ├── branches/        # drug, nutrition, rehab, doctor branches
    │   │   │   ├── multimodal/      # file classification and routing
    │   │   │   ├── ocr/             # PaddleOCR / EasyOCR providers
    │   │   │   ├── vision/          # lab report and prescription analysis
    │   │   │   ├── safety/          # response validator, guardrails, disclaimer
    │   │   │   ├── providers/       # Groq, Gemini, provider factory
    │   │   │   └── prompts/         # prompt templates
    │   │   ├── config/settings.py   # all settings and feature flags
    │   │   ├── models/              # user, conversation, message, memory, reports
    │   │   ├── schemas/
    │   │   ├── services/
    │   │   ├── utils/security.py    # hashing, JWT, current user
    │   │   └── main.py
    │   ├── tests/                   # pytest suite (in-memory SQLite)
    │   └── requirements.txt
    └── frontend/
        ├── app/                     # pages: /, /login, /signup, /chat + /api proxy routes
        ├── components/              # chat workspace, message bubbles, upload, voice button
        ├── hooks/                   # drugs, nutrition, rehab, doctors, hospitals, speech
        ├── lib/                     # chat storage, export, session
        ├── services/                # api client, auth, chat
        └── package.json
```

## Running it locally

**1. Clone the repository**

```bash
git clone https://github.com/MarihanEmad56/AI-powered-medical-chatbot.git
cd AI-powered-medical-chatbot/DEPI
```

**2. Install what the project needs**

- Python 3.11 or newer
- Node.js 18 or newer
- A Groq API key (chat, reasoning, speech-to-text)
- A Gemini API key (reading uploaded documents and images)
- A Pinecone API key with access to the `medical-assistant` index (retrieval)
- Optional: a Google Places API key for doctor search, and a Google OAuth client ID for Google sign-in

**3. Install the backend dependencies**

```bash
cd backend
python -m venv venv
# Windows PowerShell
.\venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate
pip install -r requirements.txt
```

**4. Create the backend environment file**

The repository does not include an example file, so create `DEPI/backend/.env` yourself:

```env
# AI providers
GROQ_API_KEY=your-groq-key
GEMINI_API_KEY=your-gemini-key
PINECONE_API_KEY=your-pinecone-key

# Optional
GOOGLE_PLACES_API_KEY=your-google-places-key
GOOGLE_CLIENT_ID=your-google-oauth-client-id

# Auth
SECRET_KEY=replace-with-a-long-random-string

# Database (SQLite by default, see the next step)
DATABASE_URL=sqlite:///./medcortex.db

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
```

The backend loads `.env` from the repository root, the working directory or `backend/`, so `backend/.env` is the one to use.

**5. Set up the database**

With the default `DATABASE_URL` you get a SQLite file at `backend/medcortex.db` and nothing else is needed: the tables are created when the backend starts. If you prefer PostgreSQL, point `DATABASE_URL` at it (for example `postgresql+psycopg2://user:password@localhost:5432/medcortex`) and install the driver.

The repository also has Alembic set up with one revision. From `DEPI/backend`:

```bash
alembic upgrade head
```

**6. Run the backend**

```bash
python -m uvicorn app.main:app --reload --port 8000
```

It runs on `http://localhost:8000`, with the API docs at `/docs` and a health check at `/health`.

**7. Install and run the frontend**

```bash
cd ../frontend
npm install
npm run dev
```

It runs on `http://localhost:3000`, and `/api/*` is rewritten to `http://localhost:8000`. If the backend runs somewhere else, set it in `next.config.ts` or in a frontend `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
GOOGLE_PLACES_API_KEY=your-google-places-key
GROQ_API_KEY=your-groq-key
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-google-oauth-client-id
```

`GOOGLE_PLACES_API_KEY` and `GROQ_API_KEY` are used by the frontend's own server routes (doctor search and transcription); the Google client ID is only needed for Google sign-in.

**8. Open the app**

Go to `http://localhost:3000`, create an account, and the chat opens at `/chat`.

## Environment variables

| Variable | Where | What it is for |
| --- | --- | --- |
| `GROQ_API_KEY` | backend | Chat and reasoning models, speech-to-text |
| `GEMINI_API_KEY` | backend | Vision model for uploaded documents and images |
| `PINECONE_API_KEY` | backend | Access to the medical knowledge base |
| `GOOGLE_PLACES_API_KEY` | backend and frontend | Doctor and clinic search |
| `GOOGLE_CLIENT_ID` | backend | Verifying Google sign-in tokens |
| `SECRET_KEY` | backend | Signing the JWT access tokens |
| `DATABASE_URL` | backend | Database connection, SQLite by default |
| `ALLOWED_ORIGINS` | backend | CORS origins, comma separated |
| `PINECONE_INDEX`, `PINECONE_NAMESPACE` | backend | Default `medical-assistant` and `medical_textbooks_base` |
| `MODEL_CHAT`, `MODEL_VISION`, `MODEL_REASONING`, `MODEL_EMBEDDING` | backend | Override the default models |
| `NEXT_PUBLIC_API_URL` | frontend | Backend URL for the Next server routes |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | frontend | Google sign-in button |

## API

All routes are on the backend at port 8000.

| Route | What it does |
| --- | --- |
| `POST /auth/signup`, `POST /auth/login`, `POST /auth/google`, `GET /auth/me` | Accounts and tokens |
| `POST /chat` | Ask a question; returns the answer, suspected conditions, sources, lifestyle advice and doctors |
| `GET /chat/health` | Chat service check |
| `POST /upload`, `/upload/ocr`, `/upload/vision`, `/upload/analyze` | Upload a document and process it |
| `POST /transcribe` | Audio to text (Whisper via Groq) |
| `POST /conversations`, `GET /conversations`, `PATCH /conversations/{id}`, `DELETE /conversations/{id}` | Conversation management |
| `POST /messages`, `GET /messages` | Message storage |
| `GET /history/search`, `POST /favorites`, `POST /feedback` | History, favourites, feedback |
| `POST /drugs`, `POST /nutrition`, `POST /rehab` | Focused branches |
| `POST /egyptian-doctors`, `POST /egyptian-hospitals` | Doctor and hospital lookup |

## Models and data

- **Chat and reasoning**: `llama-3.3-70b-versatile` through Groq (`MODEL_CHAT`). The answer is written only from the retrieved context, and a response validator checks it before it is returned.
- **Vision**: Gemini for lab reports, prescriptions and medical images (`MODEL_VISION`, default `gemini-3.5-flash`, with `gemini-2.5-flash` as fallback). A second vision path for skin, wound and eye photos uses Groq's Llama 4 vision models, and its prompt asks for one primary diagnosis followed by ranked alternatives instead of a flat list.
- **Speech-to-text**: `whisper-large-v3-turbo` through Groq.
- **Embeddings and retrieval**: `BAAI/bge-large-en-v1.5` with Pinecone, index `medical-assistant`, namespace `medical_textbooks_base`. The knowledge base was built from NIH MedlinePlus health topics and four clinical textbooks, chunked and embedded once, then reused at query time.
- **Hospitals**: `egypt_hospitals_full.json` in the repository root.
- **Prompts**: the system, diagnosis, lab, drug, vision and report prompts are in `app/ai/prompts/`.
- **File types**: the classifier sorts an upload into prescription, laboratory report, referral, insurance form, discharge summary, radiology report, ECG, skin image, eye image, wound, X-ray, CT, MRI or ultrasound, and the pipeline routes each one to OCR, vision or both.

## Tests

The backend has a pytest suite under `DEPI/backend/tests` that runs against an in-memory SQLite database:

```bash
cd DEPI/backend
pip install pytest
python -m pytest tests
```

## Notes

- This is an educational project, not a diagnostic tool. Every answer ends with a medical disclaimer, and it should not replace a doctor.
- The SQLite file is created on the first run; delete `backend/medcortex.db` to start from an empty database.
- Feature flags in `app/config/settings.py` (`FEATURE_VISION_ENABLED`, `FEATURE_SAFETY_ENABLED`, `FEATURE_OCR_ENABLED` and the rest) switch parts of the pipeline on and off without changing code.
