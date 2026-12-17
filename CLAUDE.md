# CLAUDE.md: handover note for onit-landing

**Onit's public landing page**: React + TypeScript + Vite. `npm install`, `npm run dev`, `npm run build`. Sections live in `src/sections/`.

This repo is **public**, so never commit client names that are not already public, internal notes, or anything from `.env`.

Where the built site is hosted is not recorded here; ask Yashwik before changing how it is published.

<!-- onit-common:start (maintained from onit-hq; edit there) -->
## Shared Onit memory

All shared knowledge for this project lives in the repository `onit-itis/onit-hq`, used by both Claude Code and Codex:

1. `onit-hq/AGENTS.md`, then `onit-hq/ENGINEERING_GUIDE.md` (binding rules).
2. `onit-hq/projects/onit-landing/HANDBOOK.md`: how this project works. If anything in this repository disagrees with the handbook, the handbook wins.
3. From `onit-hq`: `bin/hq resume onit-landing --agent <codex|claude>` before changing anything, and `bin/hq end ...` when switching agents.

Base branch: `main`. Nothing deploys from this repository. Work on `claude/...`, `codex/...` or `maulik/...` branches. Secrets are never in Git; their names are in `onit-hq/CREDENTIALS.md`.
<!-- onit-common:end -->
