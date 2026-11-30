# SwasthyaVaani

A mobile-first, voice-led prototype for ASHA home visits, with an ANM/supervisor flagged-case view. It runs as a PWA and keeps a local visit queue when offline.

## Demo accounts

- ASHA: `9876543210` · PIN `1234`
- Supervisor: `9876543211` · PIN `1234`
- Patients seeded by API: Lakshmi (pregnancy), Ravi (newborn), Meena (child)

## Run locally

1. Install Node.js 20+ and (optionally) MongoDB.
2. Copy `.env.example` to `.env`. Set a private `JWT_SECRET`; set `MONGODB_URI` if you have MongoDB. Without MongoDB the API uses demo memory storage.
3. Run `npm install`.
4. In one terminal run `npm run server`.
5. In another run `npm run dev` and open the URL Vite prints.
6. To serve the production build, run `npm run build`, then `npm start` and visit `http://localhost:4000`.

Microphone permission and Web Speech API support are required for voice entry. Chrome Android is the recommended demo browser. Choose language using the top-right language button. Browser speech recognition may not be available offline; the app falls back to manual entry after two unclear attempts. The local demo parser recognises common symptom terms, names, gestational months, and BP readings. `/api/voice/parse` is the replaceable integration point for a hosted Bhashini/Google STT + LLM JSON parser; configure provider credentials in `.env` and never expose them in frontend code.

## API

- `POST /api/auth/login` — phone + PIN, returns JWT
- `POST /api/voice/parse` — parse transcript into English structured JSON
- `POST /api/visits` — persist a confirmed visit and deterministic alert
- `GET /api/patients` — seeded patient list
- `GET /api/alerts` — supervisor alert list
- `PATCH /api/alerts/:id` — update alert status

The API uses bcrypt PIN hashes and JWT login. The browser demo UI permits an offline demo login and stores queued demo visits in browser local storage; the server-side MongoDB path is enabled by `MONGODB_URI`. Configure HTTPS at deployment. Raw audio is never recorded or uploaded.

## Safety and prototype scope

Red-flag rules are deterministic in `rules.json` and mirrored in the API. High-risk pregnancy BP is >=140/90; emergency BP is >=160/110; newborn danger signs trigger referral. Medical readings below 0.8 confidence require explicit worker confirmation before save. Decision support only: follow ANM/doctor guidance. Cloud STT/LLM credentials and provider adapters are intentionally left as deployment integrations; never use this demo as a clinical system.

## Demo voice scenarios

1. Hindi: “Lakshmi, आठ महीने की गर्भवती, सिर दर्द, पैरों में सूजन, BP 150 by 100” → confirmation and high-risk referral.
2. Telugu: “Lakshmi ఎనిమిది నెలలు, తలనొప్పి, వాపు, BP 150 by 100” → Telugu speech input and confirmation screen.
3. Hinglish: “Lakshmi, 8 months pregnant, headache, swelling hai, BP 150 by 100” → high-risk referral.
4. Unclear audio: make two unclear attempts → spoken retry message, then editable health form.
