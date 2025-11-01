# Gemini Frontend Brief

This document packages the product vision, feature requirements, and technical guidance for the Google AI Studio / Gemini build. Share this bundle (together with the mock API base URL) when we request a scaffolded UI.

## 1. Concept & Audience

- **Show premise**: public “AI round-table reality show” where multiple agent personas debate viewer-submitted prompts with an AI facilitator.
- **Audience**: curious general tech viewers; tone should be energetic, transparent, and inclusive rather than enterprise-heavy.
- **Experience goals**: visible schedule, lively live feed, polished archive, and clear calls to participate (submit/vote).

### Branding Direction

- Base palettes: reuse the ActCLI Ledger, Analyst, and Seminar themes (`docs/actcli-theme-reference.md`).
- Accent colors: `#F05A28` for live/primary CTAs, `#FFD166` for hover/spotlight states, optional `#101C3C` hero background gradient.
- Typography: pair a bold display font for marquee headlines with a readable sans-serif (e.g., Inter) for body text; keep high contrast.
- Allow Gemini to experiment with subtle motion/lighting effects (e.g., glow pulses on the live banner) so long as accessibility remains intact.

## 2. Core User Journeys

These align with `frontend_spec.md` and should be reflected in the generated UI:

1. **Submit Topic** – multi-field form with validation, success state, and guidelines acknowledgement.
2. **Vote Queue** – list/grid of pending topics with optimistic upvoting, filters, and status chips (Pending, Approved, Scheduled).
3. **Schedule View** – upcoming sessions with countdowns, participant roster, and format notes.
4. **Live Session** – “Live Now” hero banner, scrolling transcript feed (`GET /sessions/{id}/stream`), participant avatars/names, placeholder for future audio.
5. **Archive** – searchable/filterable past sessions with summary snippets and artifact buttons (PDF, JSON transcript, troubleshooting pack).

## 3. API Contract

- Base URL: provided mock endpoint (e.g., `https://showcase.actcli.com/api`).
- Endpoints documented in `frontend_spec.md` and surfaced via the deployed `openapi.yaml`.
- Public GETs require no auth; write actions (`POST /topics`, `POST /topics/{id}/vote`, `PATCH /sessions/{id}`) accept JSON payloads.
- Admin-only endpoints expect header `X-Admin-Key: <token>`; include friendly error copy when missing/invalid.
- Implement polling for `/sessions/{id}/stream?since=<timestamp>`; later we may add WebSocket support.

### Sample Artifacts

- Include placeholder PDFs and JSON transcripts in the static docs so Gemini can preview download flows.
- Provide seed topics/sessions for the mock API so pages never feel empty.

## 4. Recommended Frontend Stack

- **Framework**: Next.js 14 (App Router) with React 18 and TypeScript.
- **Styling**: Tailwind CSS with design tokens derived from theme reference; optionally use Radix UI or Headless UI for primitives.
- **State/Data**: React Query (TanStack Query) for API interactions, Zustand for lightweight local state, Zod for request/response validation.
- **Build tooling**: ESLint + Prettier, Playwright smoke tests, Vitest for unit coverage.
- **Internationalization**: keep copy in a constants file to ease future localization.
- **Deployment**: static export or edge-ready Next.js build compatible with Vercel or IONOS nginx.

## 5. Deliverables from Gemini

1. Next.js project zipped or pushed to a new branch (preferably `feature/gemini-front`).
2. README describing setup, env vars (e.g., `NEXT_PUBLIC_API_BASE_URL`), and scripts.
3. Component tree covering all journeys, even if some interactions are stubbed.
4. Notes on any creative liberties taken (animations, imagery, audio placeholders).

## 6. Follow-Up Tasks (Internal)

1. Integrate the generated UI into this repo (after review and refactor).
2. Swap mock API calls for the real bench endpoints when available.
3. Add authentication/authorization for admin views once scheduler moves to production.
4. Extend analytics hooks (view counts, vote metrics) and wire into the data store.

## 7. References & Links

- `docs/actcli-theme-reference.md` – palettes and accent guidance.
- `docs/ionos-deployment-plan.md` – infrastructure plan for hosting the mock API + docs.
- `frontend_spec.md` – detailed journey walkthrough and REST contract.
- `openapi.yaml` – machine-readable API schema.
- `README.md` – overall project roadmap.

Ensure these files remain in sync before each Gemini hand-off.

