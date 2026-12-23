# FIT_AI — Your Virtual Fitness AI Trainer

An AI-powered fitness web app that generates personalised workout plans and diet recommendations, tracks progress, and gives AI-based fitness insights.

**Live app:** https://fit-ai-beta.vercel.app

## Features

- 🏋️ **Personalised workout plans** generated for the user's goals and level
- 🥗 **Smart diet recommendations** matched to the training plan
- 📊 **Progress tracking** with charts
- 🤖 **AI-based fitness insights** powered by Google Gemini
- 🔐 User authentication and data storage with Firebase

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| AI | Google Gemini API (`@google/genai`) |
| Backend / Auth / DB | Firebase (Auth + Firestore) |
| UI / Charts | Framer Motion, Lucide icons, Recharts |
| Routing | React Router |
| Deployment | Vercel (CI/CD from GitHub) |

## Run locally

**Prerequisites:** Node.js

```bash
git clone https://github.com/ameyshinde04/FIT_AI.git
cd FIT_AI
npm install
```

Create a `.env.local` file with your own keys (never commit real keys):

```env
GEMINI_API_KEY=your_gemini_api_key
```

Then start the dev server:

```bash
npm run dev
```

Other scripts: `npm run build` (production build), `npm run preview`, `npm run lint` (TypeScript check).

## Author

**Amey Shinde** — AI / Data Analyst fresher, Pune
GitHub: [@ameyshinde04](https://github.com/ameyshinde04)
