# Praveen AI Proxy — Render-ready (v2)

Works on Node 20/22/24. Includes **both**:
- `src/functions/aiProxy.js`
- `functions/aiProxy.js` (root-level duplicate)

So whether your app imports `./functions/aiProxy.js` from repo root **or**
`./functions/aiProxy.js` from `src/server.js`, it will work.

## Endpoints
- `POST /api/ai` → forwards `{ input: "text" }` to OpenAI Responses API.

## Quick Start
```bash
npm install
cp .env.example .env
npm start
```
Open http://localhost:3000 and use the test page.

## Render Deploy (Web Service)
- Build: `npm run render-build`
- Start: `npm run render-start`
- Env: `OPENAI_API_KEY`
- This repo also includes `render.yaml` as a helper.