# LearnMate AI — Homingo C3
Runnable adaptive-learning front-end MVP.

## Start
Install Node.js 20+, unzip the project, open its folder in VS Code, then run:
```bash
npm install
npm run dev
```
Open the localhost address shown in the terminal. Build using `npm run build`.

## Features
- Learner dashboard and mastery overview
- Electrical diploma topic path
- Tutor with English/Marathi demo explanations
- Knowledge check with feedback and adaptive mastery update
- Analytics and browser-local progress saving
- Responsive dark interface

## Scope and production work
The tutor is currently a deterministic offline demo, not a connected LLM. Cloud authentication, database, PDF retrieval and hosted AI are not connected. For live AI, implement a server-side `/api/tutor` endpoint and keep the model API key in server environment secrets. Never expose it in frontend code or commit it to GitHub.
