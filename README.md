# Maya — Company Operating System

Maya is an owner-controlled AI company operating system under active development.

> **Repository bootstrap:** 5 December 2026  
> **Latest packaged development baseline:** v0.16.2  
> **Status:** Development only — not production-ready.

## Project goals

Maya is designed around an owner → CEO → directors → team leaders → AI employees hierarchy, with independent Human Resources and Quality Assurance functions. Its intended capabilities include company planning, task delegation, controlled AI execution, knowledge management, workforce operations, digital operations and a Three.js virtual headquarters.

## Intended technology stack

- **Web:** React, TypeScript, Vite, Three.js
- **API:** FastAPI, Python
- **Database:** PostgreSQL with tenant isolation and row-level security
- **Desktop:** Tauri 2 and Rust
- **Worker:** Python, bounded text-only execution

## Security model

- Owner approval is required for consequential actions and external side effects.
- API keys and passwords must remain in an encrypted vault and must never be exposed to AI employees.
- Personal files are inaccessible by default.
- Database deletion, payments and purchases require explicit owner approval.
- Emergency Stop must stop worker execution before work is claimed or external effects occur.
- AI workers must not receive unrestricted terminal or filesystem access.

## Development baseline

The v0.16.2 package was previously assembled and checked locally. It includes the application source, SQL migrations, tests, setup scripts, documentation and CI workflow definitions. **That package has not yet been imported into this new GitHub repository.** This repository is being bootstrapped first so the source import and subsequent work can be tracked without silently replacing any existing history.

### Known outstanding work

- Import and review the v0.16.2 source baseline into this repository.
- Run full PostgreSQL migration and backend integration tests in GitHub Actions.
- Complete frontend production build and desktop packaging.
- Deploy a separate isolated sandbox runner.
- Complete website edit/build/test/deploy/health-check/rollback orchestration.
- Verify OAuth refresh and real-account social publishing.
- Complete event-driven 3D office simulation.
- Build and validate a Windows 10 MSI/EXE installer.

## Working rules

1. Develop in feature branches and review changes before merging to `main`.
2. Never commit `.env`, credentials, access tokens, private user data or production secrets.
3. Treat CI definitions as unverified until a real workflow run passes.
4. Document any feature that is implemented but not runtime-tested.
5. Do not describe Maya as autonomous or production-ready until the corresponding controls and tests prove it.

## Next step

Import the v0.16.2 source tree, then establish passing backend and frontend CI before advancing feature development.
