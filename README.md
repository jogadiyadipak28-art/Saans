# Saans: Your Smog-Season Companion

**Know your air. Change your day. See the difference.**

*Saans* (साँस) means *breath*. Most air-quality apps stop at "AQI 312, Hazardous." Saans turns live air data into a **personalized daily plan for your household** and then **shows the estimated effect of each choice**, so families and communities know what to do and why it matters.

[![Live demo](https://img.shields.io/badge/Live%20demo-Vercel-black?logo=vercel)](https://saans-ten.vercel.app/)
[![Demo video](https://img.shields.io/badge/Demo%20video-YouTube-red?logo=youtube)](https://youtu.be/kd3WQO_2i2Q)
![Tests](https://img.shields.io/badge/tests-38%20suites%20%7C%20113%20passing-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-95.09%25%20statements-brightgreen)
![Lighthouse](https://img.shields.io/badge/Lighthouse-95%20%7C%20100%20%7C%2096%20%7C%20100-brightgreen)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20Hindi%20%7C%20Gujarati-blue)

**[Live app](https://saans-ten.vercel.app/)** · **[Demo video](https://youtu.be/kd3WQO_2i2Q)** · **[Architecture page](https://saans-ten.vercel.app/architecture)** · **[Security policy](SECURITY.md)** · **[Testing notes](docs/TESTING.md)**

[![Saans onboarding on a mobile viewport](public/lighthouse-mobile.jpg)](public/lighthouse-mobile.jpg)

---

> **Production AI status (checked 2026-11-28):** The live plan endpoint returned Saans built-in fallback wording even with model-context sharing opted in. The AI integration is implemented, but a live Groq response is not currently verified. Confirm the Vercel Production environment variables and redeploy before describing the hosted model as active.

## Why Saans

During winter smog, households are told the air is bad but not what to *do* about it. The right answer depends on who lives in the home (an infant, an older adult), how they commute, whether windows stay open, and whether they can afford a purifier.

Saans closes that gap:

1. **Personalized.** City, home setup, commute, household ages, and budget shape every recommendation.
2. **Quantified.** Every suggestion carries an estimated exposure or emissions change, shown as a range with its assumptions.
3. **Trustworthy.** A deterministic engine computes all numbers. The language model only *explains* them, and its output is validated against the engine's figures.
4. **Inclusive.** English, Hindi, and Gujarati, large-text and simple-language modes, voice input, and keyboard-friendly design.
5. **Community-minded.** Pledges, shareable Clean Air Day cards, and ready-to-send advisories for schools and housing societies.

---

## How Saans answers the problem statement

> *Create a GenAI-powered assistant that helps families and communities navigate severe winter smog and urban air pollution: suggest low-emission daily routines, indoor air quality hacks, and sustainable alternatives tailored to their location and lifestyle, while clearly explaining the direct impact of their choices.*

| Requirement | What Saans does |
|---|---|
| **Low-emission daily routines** | Household-tailored daily planner built from the 48-hour forecast and the household profile |
| **Indoor air quality hacks** | Room-level advice with indoor concentration comparisons and cited knowledge-base sources |
| **Sustainable alternatives** | Transport, cooking, and no-burning trade-offs with exposure and emissions effects |
| **Tailored to location** | City and approximate PIN onboarding; live regional PM2.5/PM10 forecast for that location |
| **Tailored to lifestyle** | Home type, ventilation habits, commute mode, household ages, and budget feed the engine and the AI wording |
| **Clearly explain direct impact** | Impact simulator with live before/after ranges, a `howCalculated` explanation on every result, and plain-language AI narration |
| **Families and communities** | Household plans plus pledges, shareable cards, and school or housing-society advisory drafts |
| **GenAI-powered** | Grounded chat and explanations through an OpenAI-compatible LLM (Groq, GPT-OSS 20B), with retrieval, schema validation, and a number audit |

---

## Try it in 60 seconds

1. Open the [live app](https://saans-ten.vercel.app/).
2. Pick a demo profile: **Delhi NCR**, **Surat**, or **Lucknow**. Or enter your own city and PIN.
3. Read **Today's Air Brief** (PM2.5, PM10, CPCB-style category, 48-hour forecast).
4. Open the **daily plan** and the **indoor actions**, then try the **impact simulator**: toggle a commute change or a purifier and watch exposure move.
5. Ask **Ask Saans** a question like "Do air purifiers actually work?" and check the cited sources.
6. Switch the language to **Hindi** or **Gujarati**, or turn on **large text** and **simple language**.

---

## Features

**Air and planning**
- City and approximate PIN onboarding with three demo profiles.
- Today's PM2.5, PM10, CPCB-style category, and a 48-hour forecast from Open-Meteo's CAMS Global air-quality service. The service documents global forecast data at 3-hour resolution, and Saans shows the returned timestamps as provided. See the [API documentation](https://open-meteo.com/en/docs/air-quality-api).
- Deterministic daily exposure and emissions estimates, with a planner, indoor concentration comparisons, and transport, cooking, and no-burning trade-offs.

**Guidance**
- Room-level indoor advice backed by curated, cited knowledge retrieval (BM25).
- Grounded **Ask Saans** chat with citations, streaming output, cancellation, token-aware memory, and one schema-repair attempt.
- Optional browser speech-to-text in chat, with a typed fallback when the browser lacks speech recognition.

**Impact and community**
- A **client-side impact simulator** that imports the *same* pure engine module the server uses, so what you see is what the server computes.
- On-device pledges, a copyable Clean Air Day card, and school or housing-society advisory drafts.

**Inclusive and resilient**
- English, Hindi, and Gujarati for onboarding and the core air brief, with the user's language applied to model responses.
- Large-text and simple-language options.
- A small offline navigation fallback. The service worker never caches profile-bearing pages or API responses, so forecasts and new guidance need a connection.
- A labeled **demo mode** when air data or the LLM is unavailable. Demo readings and fallback wording are never presented as live.

---

## How it works

```mermaid
flowchart LR
  UI[Browser UI and local profile] --> API[Serverless Next.js route]
  API --> AIR[Open-Meteo CAMS Global]
  API --> ENGINE[Deterministic impact engine]
  API --> RAG[Curated knowledge and BM25]
  ENGINE --> LLM[JSON-only LLM narration]
  RAG --> LLM
  LLM --> VALIDATE[Zod validation and number audit]
  AIR --> UI
  ENGINE --> UI
  VALIDATE --> UI
  ENGINE --> SIM[Client-side simulator]
```

The deployed [architecture page](https://saans-ten.vercel.app/architecture) shows the data flow, what is deterministic versus generated, and a requirement-to-file traceability table.

### The core design rule: the AI never invents numbers

| Deterministic engine (`lib/engine/`) | GenAI layer |
|---|---|
| Air readings and forecasts (from Open-Meteo) | Plain-language explanations of engine results |
| Indoor and outdoor concentrations, time-slice exposure | Tailoring tone and wording to the household |
| CPCB-style category mapping | Responding in English, Hindi, or Gujarati |
| Commute factors and emissions estimates | Answering questions using retrieved, cited sources |
| Ranges and `howCalculated` assumptions | Drafting school and housing-society advisories |

Every model response must pass **Zod schema validation and a number audit** against the engine's figures. If the provider is unavailable or its response fails validation (after one repair attempt), Saans shows built-in guidance clearly labeled as fallback.

### How impact is calculated

`lib/engine/` contains pure functions, with no network or storage access, for:

- **Indoor steady-state concentration** from outdoor concentration, penetration, air exchange, deposition, and purifier airflow relative to room volume.
- **Time-slice exposure**: concentration × time × an inhalation multiplier by age group and activity.
- **CPCB-style category mapping** and **commute factors** by travel mode.
- **Emissions estimates** for transport, cooking, and burning alternatives.

Outputs are **ranges** (low, central, high), each with a `howCalculated` explanation. Because the same module runs in the browser, the simulator needs no server round trip.

**Honest limits.** These are planning approximations, not personal exposure measurements. Room volume, penetration, air exchange, deposition, commute factors, and emissions factors vary by building, product, route, fuel, and behavior. Outdoor data are gridded forecasts, not a monitor at the household. The cigarette comparison is a rough rule of thumb, not a health-risk equivalence. Review `howCalculated` alongside every result.

---

## GenAI usage

| | |
|---|---|
| **Provider** | GroqCloud's OpenAI-compatible Chat Completions API |
| **Model** | `openai/gpt-oss-20b` (GPT-OSS 20B), configurable by environment variable |
| **Used for** | Personalized plan explanations, indoor-air guidance, lower-emission alternatives, school and housing-society advisories, and Ask Saans |
| **Not used for** | Air readings, exposure figures, or emissions figures |
| **Grounding** | Retrieval over curated, cited knowledge (BM25) |
| **Safety** | JSON-only output, Zod validation, number audit, one repair attempt, labeled fallback |
| **Privacy** | Sharing household context with the model is **off by default** and sent only when the user opts in |

---

## Tech stack

- **Framework:** Next.js (App Router), React, TypeScript (strict)
- **Styling:** Tailwind CSS
- **Validation:** Zod for requests, LLM output, and external API responses
- **Data:** Open-Meteo Air Quality API (CAMS Global), no key required
- **GenAI:** OpenAI-compatible Chat Completions API via Groq, GPT-OSS 20B
- **Retrieval:** curated markdown/JSON knowledge base with BM25
- **Testing:** Jest, React Testing Library, jest-axe
- **Deployment:** Vercel (serverless Node.js functions, Mumbai region), no database

---

## Project structure

```
app/            Routes, pages, serverless API handlers, /architecture page
components/     Reusable UI and feature components
lib/            Engine (pure), air data, AI adapter and prompts, retrieval, schemas, i18n, security
knowledge/      Curated, cited knowledge base for retrieval
docs/           Testing notes and supporting documentation
scripts/        Project utility scripts
public/         Static assets and service worker
proxy.ts        Request-time security headers and CSP nonce
.github/workflows/   CI: audit, lint, typecheck, tests, build
```

---

## Quality, security, and accessibility

| Criterion | Evidence |
|---|---|
| **Code quality** | Strict TypeScript, Zod schemas as the single source of truth for types, a pure engine separated from I/O, a single AI adapter, thin API handlers, ESLint and typecheck enforced in CI |
| **Security** | Strict CSP with per-request nonce, schema validation on every request and model response, per-IP rate limiting, no secrets in client code, no server-side profile persistence, `npm audit` clean on 2026-11-28, [SECURITY.md](SECURITY.md) |
| **Efficiency** | Revalidation caching and request coalescing for air data, a client-side simulator with no network calls, token-aware chat memory, one model call per task. Lighthouse mobile: 95 Performance, LCP 0.8 s, CLS 0 |
| **Testing** | On 2026-11-28, 38 suites and 113 tests passed with 95.09% statements, 95.25% lines, 94.94% functions, and 79.97% branches; Jest enforces at least 80% on statements, lines, and functions. See [docs/TESTING.md](docs/TESTING.md) |
| **Accessibility** | Lighthouse mobile Accessibility 100, jest-axe checks, keyboard-operable controls, large-text and simple-language modes, multilingual UI with correct language handling |
| **Problem alignment** | Every requirement traced in the table above and on the in-app architecture page |

Lighthouse (mobile mode, local production build, 2026-11-28): **95 Performance, 100 Accessibility, 96 Best Practices, 100 SEO**, with LCP 0.8 s, CLS 0, and TBT 250 ms. These local lab results are not a guarantee for every device or network.

### Security and privacy

- API requests do not persist a household profile or health details. Profiles, preferences, chat, and pledges stay in local storage unless a user chooses a feature that needs a server calculation.
- Air requests send **rounded, approximate coordinates** to Open-Meteo.
- The **clear-data** action removes Saans's local storage keys.
- The LLM key is server-side only and never exposed through a `NEXT_PUBLIC_` variable.
- Rate limiting is a per-instance, in-memory token bucket: best-effort demo protection, not a global quota across serverless instances. For production-wide limits, use a shared Redis-compatible store or gateway as described in [SECURITY.md](SECURITY.md).

### Responsible use

Saans gives general information, **not medical diagnosis or medication advice**. Seek qualified care or emergency help for severe symptoms. Forecast uncertainty and the engine's illustrative assumptions are shown alongside the figures.

---

## Run locally

Requirements: Node.js 20.9 or newer and npm.

```bash
npm ci
cp .env.example .env.local      # Windows PowerShell: Copy-Item .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. Air data need no key, and the app works without an LLM key using deterministic, labeled fallback wording.

### Environment variables

| Variable | Example | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `openai` | Selects the OpenAI-compatible adapter |
| `LLM_MODEL` | `openai/gpt-oss-20b` | Model name |
| `LLM_BASE_URL` | `https://api.groq.com/openai` | Groq's OpenAI-compatible endpoint |
| `LLM_API_KEY` | *(your key)* | Server-side secret. Never use a `NEXT_PUBLIC_` prefix |

### Scripts

```bash
npm run lint
npm run typecheck
npm test
npm run test:coverage
npm run build
npm start
```

If Node reports a certificate verification error on a Windows network with trusted HTTPS inspection, start the app with `NODE_USE_SYSTEM_CA=1` set (requires Node.js 22.19 or newer).

### Deploy on Vercel

1. Push the repo to GitHub and import it in Vercel (settings are in `vercel.json`).
2. Add `LLM_PROVIDER`, `LLM_MODEL`, `LLM_BASE_URL`, and `LLM_API_KEY` under **Environment Variables** for the **Production** environment.
3. Deploy. API handlers run as Node.js serverless functions in the Mumbai region.

The build uses Next.js's supported Webpack option with Tailwind's official PostCSS plugin. Pages render per request so the strict CSP nonce reaches Next.js runtime scripts.

---

## Known limitations

- Outdoor readings are gridded CAMS forecasts, not a sensor at your doorstep.
- Engine constants are documented planning approximations and vary by home and behavior.
- Rate limiting and request coalescing are per serverless instance.
- Offline support is limited to a navigation notice. Dynamic data needs a connection.
- Lighthouse still reports a Content Security Policy issue under Inspector Issues, with no associated details. The deployed hostname returns a nonce-based CSP header; the notice remains under investigation.

## Roadmap

- **WhatsApp bot** for low-bandwidth access, where many households already are.
- **School and resident-welfare-association pilots** using the advisory generator.
- **Opt-in community sensor integrations** backed by a real shared data store.
- **Impact metric to track:** average exposure reduction per active household.

---

Built for the Hack2skill urban air quality challenge. Saans is general-information software and not a medical device.
