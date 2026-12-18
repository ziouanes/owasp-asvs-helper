# OWASP ASVS Checklist Helper

An Angular web application for working through the OWASP Application Security Verification Standard (ASVS) checklist. It lets you mark each verification requirement as implemented, not implemented or not applicable, tracks progress and the ASVS level reached per security category, and can request explanations, best practices, code examples and testing guidance for any requirement from a large language model through the Groq API.

Live version: https://owasp-asvs-helper.netlify.app/

## Features

- **ASVS checklist** loaded from a bundled JSON file (`ASVS-checklist-en.json`), organized in 14 security categories: Architecture, Authentication, Session Management, Access Control, Input Validation, Cryptography at Rest, Error Handling and Logging, Data Protection, Communication Security, Malicious Code, Business Logic, Files and Resources, API and Web Service, and Configuration
- **Requirement table** per category with the requirement ID, text, ASVS level (L1 to L3) and status (Valid, Invalid, N/A, Pending)
- **Requirement details** with ASVS level and, when available, CWE and NIST references
- **Implementation status**: mark each requirement as Implemented (valid), Not Implemented (invalid) or Not Applicable
- **Progress dashboard**: completed, valid and invalid counts and the overall ASVS level
- **Summary table** per category: valid / total criteria, percentage and acquired ASVS level
- **Category cards** with a progress bar and an "acquired level" badge; a level is acquired when all requirements of that level and below are valid
- **Explanation panel** for each requirement, with four tabs: Explanation, Best Practices, Code Example (C#) and Testing; answers are rendered from Markdown
- **Local persistence**: progress is saved in the browser's `localStorage` after every change
- **Reset** button to clear the saved progress and reload the original checklist
- Serverless Netlify function that proxies requests to the Groq chat completions API (`llama-3.1-8b-instant`), keeping the API key on the server

## Tech Stack

- Angular 18 (standalone components, `@if` / `@for` control flow) with Angular SSR and Express
- TypeScript 5.5
- RxJS
- `marked` for Markdown rendering
- Netlify Functions (`netlify/functions/grok.ts`) calling the Groq API
- Karma and Jasmine for unit tests

## Project Structure

```
src/app/
├── data/                  # ASVS checklist JSON and loader
├── models/                # Checklist, Category, Requirement, Option, Summary, ValidStatus
├── services/
│   ├── data.service.ts    # Checklist state, option selection, reset
│   ├── storage.service.ts # localStorage persistence
│   └── ai.service.ts      # Prompts and calls to the explanation endpoint
├── components/
│   ├── atoms/             # Spinner, Markdown viewer
│   ├── molecules/         # Category item, option group, tabs, stat card, ...
│   ├── organisms/         # Header, dashboard summary, summary table, category list,
│   │                      # requirement list, requirements panel, explanation panel
│   └── pages/             # Checklist page
└── ui/pages/checklist-shell/  # Top-level container wiring state and events
netlify/functions/grok.ts  # Serverless proxy to the Groq API
server.ts                  # Express server for server-side rendering
netlify.toml               # Netlify functions folder
```

## Getting Started

### Prerequisites

- Node.js and npm
- Angular CLI (optional, the npm scripts use the local version)

### Installation

```bash
npm install
```

### Development server

```bash
npm start
```

This runs `ng serve`. Open `http://localhost:4200/`; the application reloads automatically when you change a source file.

### Explanation features

The explanation panel sends its prompts to `/.netlify/functions/grok` (configured in `src/environments/environment.prod.ts`). This endpoint is provided by the Netlify function in `netlify/functions/grok.ts`, which reads the API key from the `GROQ_API_KEY` environment variable. When deploying to Netlify, set `GROQ_API_KEY` in the site's environment variables.

`src/environments/environment.ts` is ignored by Git; create it locally if your setup needs a development environment file.

### Build

```bash
npm run build
```

The build output is stored in the `dist/` directory. To serve the server-side rendered build:

```bash
npm run serve:ssr:owasp-asvs-helper
```

### Tests

```bash
npm test
```

## Usage

1. Review the overall progress dashboard and the summary table at the top of the page.
2. Select a security category card to list its requirements.
3. Click **Check** on a requirement to open its details.
4. Select its implementation status: Implemented, Not Implemented or Not Applicable. Statistics and levels update immediately and progress is saved in the browser.
5. Click the explain button in the requirement window to open the explanation panel, then switch between the Explanation, Best Practices, Code Example and Testing tabs.
6. Use **Reset** in the header to clear your progress.
