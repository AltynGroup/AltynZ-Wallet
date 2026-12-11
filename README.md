# ALTYNZ Wallet

[![Version](https://img.shields.io/badge/version-2.0.0-8A6D32?style=flat-square)](https://github.com/dzhigit/zerominer/releases)
[![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

**ALTYNZ Wallet** is a web-based wallet interface from AltynGroup. This repository contains the React application and its supporting Node.js API server.

---

## Overview

The project combines a modern React interface with wallet functionality and supporting services.

- **Wallet interface** — React, TypeScript and React Router.
- **Authentication** — Google OAuth integration.
- **AI assistant** — server-side Gemini integration.
- **Wallet and transaction tooling** — Bitcoin-derived libraries, including the project's `btczjs` and `bitgo-utxo-lib` dependencies.
- **UI and visualization** — Tailwind CSS, Motion, Three.js and Recharts.

> ALTYNZ is software for interacting with supported wallet features. Always verify addresses, amounts and network fees before confirming a transaction. Never share private keys or recovery phrases.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, TypeScript |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 4 |
| Routing | React Router 7 |
| API server | Node.js, Express |
| Authentication | Google OAuth |
| AI integration | Google Gemini |
| Package manager | pnpm |

## Getting started

### Requirements

- Node.js
- pnpm

### 1. Clone the repository

```bash
git clone https://github.com/dzhigit/zerominer.git
cd zerominer
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

Set the values required by your environment:

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | API key for the server-side AI assistant |
| `GEMINI_MODEL` | Gemini model name (optional; defaults to `gemini-2.5-flash`) |
| `PORT` | Local API server port (optional; defaults to `3000`) |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID for the frontend |
| `VITE_WORKER_URL` | Cryptosigner worker base URL |

Keep private credentials in `.env`. Do not commit secrets or expose server-side API keys through variables prefixed with `VITE_`.

### 4. Start the development server

```bash
pnpm dev
```

The development server is started by `server.ts`. Configure the port through `PORT` if needed.

## Available scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm start` | Start the server with Node.js |
| `pnpm build` | Build the production frontend |
| `pnpm preview` | Preview the production build |
| `pnpm lint` | Run TypeScript checks (`tsc --noEmit`) |
| `pnpm clean` | Remove the generated `dist` directory |

## Project structure

```text
.
├── assets/             # Static project assets
├── lib/                # Local supporting libraries
├── src/
│   ├── assets/         # Frontend assets
│   ├── components/     # Reusable UI components
│   ├── context/        # React context and shared state
│   ├── lib/            # Frontend utilities
│   ├── pages/          # Page-level components
│   ├── App.tsx         # Application root
│   └── main.tsx        # Frontend entry point
├── server.ts           # Node.js / Express server
├── index.html
├── package.json
└── vite.config.ts
```

## Development notes

- Use **pnpm** to keep dependency installation consistent with the lockfile.
- Frontend environment variables prefixed with `VITE_` are included in the client bundle. Never put private API keys in them.
- Keep wallet-critical flows explicit and test changes to authentication, key handling and transaction construction carefully.
- Run `pnpm lint` and `pnpm build` before submitting changes.

## License

This repository includes an MIT license. See [LICENSE](LICENSE) for the full text.
