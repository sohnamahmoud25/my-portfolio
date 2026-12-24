# Sohan Mahmud — Portfolio

A personal portfolio built with React, TypeScript, and Vite. It presents my background, services, skills, selected work, and contact information, with an optional AI assistant.

## Run locally

**Requirements:** Node.js and npm.

```bash
npm install
npm run dev
```

To enable the AI assistant, create a `.env.local` file in the project root and add:

```dotenv
VITE_GEMINI_API_KEY=your_api_key_here
```

Then restart the development server. Do not commit `.env.local` or real API keys. Vite exposes `VITE_` variables in browser code, so restrict the key with your provider and use a server-side integration for credentials that must remain secret.

## Build

```bash
npm run build
npm run preview
```

## Tech stack

- React and TypeScript
- Vite
- Framer Motion and GSAP
- Google Gemini API (AI assistant)
