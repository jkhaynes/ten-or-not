# CLAUDE.md

<!-- Keep this file short. It loads into every session. Put detail in docs/ and link to it. -->

## Project
**TenOrNot**: Pokémon card pre-grader that measures centering from phone photos and estimates PSA grade potential, for me and my collector friends before we pay to submit.
Full product context: `docs/prd.md`. Current status and next step: `docs/state.md`.

## Commands
```bash
# (expected, verify once scaffolded)
# Backend:  cd backend && uv run pytest | uv run ruff check . | uv run fastapi dev
# Frontend: cd frontend && npm test | npm run lint | npm run dev
```

## Stack
Vue 3 + TypeScript (Vite) on Cloudflare Pages; Python FastAPI + OpenCV on Google Cloud Run; Firebase Auth. No database in v1. Why: `docs/adr/0002-vue-fastapi-cloud-run-firebase.md`.

## Conventions
<!-- Top 5 or so rules Claude would otherwise get wrong. Delete what doesn't apply. -->
- Layout: `frontend/` (Vue) and `backend/` (FastAPI) in one repo.
- Never commit secrets. Allowlist and Firebase config come from env vars; local values in `backend/.env` and `frontend/.env.local`, both gitignored.
- Photos are never retained: our code never saves them to files, storage, logs, or error reports. Framework temp buffers that die with the request are fine.
- Centering math and max-grade logic live in a pure module (no web/framework code) with unit tests from known card measurements.
- PSA grade thresholds live in one data table so other graders can be added without touching the math.
- Naming: language-standard (Python PEP 8 via ruff; Vue `PascalCase.vue` components, `useXxx` composables, camelCase TS). API JSON is camelCase via a Pydantic alias generator. Domain terms: `side` = `front`|`back`, `axis` = `lr`|`tb`, ratios always larger-first (`55/45`), `maxGrade` = highest grade centering allows.
- Errors: an unmeasurable photo is a result, not an error: return 200 with a reason code (`CARD_NOT_FOUND`, `TOO_MUCH_GLARE`, `TOO_ANGLED`, ...) the UI turns into retake advice. 401 not signed in, 403 not on allowlist, 413 photo too large, 422 missing side. Unexpected exceptions are caught in one handler and return 500 with a generic message. Every non-200 body is `{ "code", "message" }`. The frontend handles errors in one API client, not per component.

## Where things live
| Need | Read |
|------|------|
| What we're building and why | `docs/prd.md` |
| How the system fits together | `docs/architecture.md` |
| Why a past decision was made | `docs/adr/` (index in `docs/adr/README.md`) |
| How to test | `docs/testing.md` |
| Non-negotiable engineering rules | `.specify/memory/constitution.md` |
| Feature specs and tickets | `specs/NNN-feature-name/` |

Read these when the task needs them, not up front.

## Workflow

This project follows the shared workflow in `~/source/repos/home/docs/workflow.md`: Matt Pocock's skills to plan and build, then `/review-panel` before the PR. Read it before starting a feature, a bug fix or a review. If that file isn't on this machine, stop and ask the owner.

Particular to this project:

- The constitution's process rules that name Spec Kit or Superpowers are retired; the shared workflow replaces them. Its engineering rules still apply.
- There is no CI, merge gate or `REVIEW.md` here yet. Run the tests by hand before merging.

Before ending a session:

- Update `docs/state.md` (what changed, what's next, any blockers).
- Made a real architectural decision (library, data store, pattern, trade-off)? Add an ADR in `docs/adr/`.
- Changed how components connect? Update `docs/architecture.md`.
