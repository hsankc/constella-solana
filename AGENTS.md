# Agents

This repo is built by two AI coding agents for the Dev3pack Solana hackathon (27–29 Nov 2026).

## Roles
- **Claude (lead):** plans the work, owns architecture, writes the hard and critical code (Solana program, money and security logic, core flows), reviews every change, runs tests. Tracks tasks in `collab/TASKS.md` and writes specs in `collab/tasks/`.
- **Codex (builder):** takes the simple, repetitive, token-heavy work: scaffolding, config, UI boilerplate, styling, data and scraping scripts, test boilerplate, README and docs drafts, research. One task at a time, as written in its task spec.
- **Owner (human):** final say on product decisions, signs in to accounts, records the demo.

## Rules for every task
1. Do only the task in the spec you were given. Don't start other tasks or "improve" unrelated code.
2. Stay inside this repo. Don't install global tools or change system settings. Project-local installs (`npm install` in the repo, `cargo build`) are fine.
3. Never put secrets (private keys, keypairs, API keys, seed phrases) in code or files that get committed. Use `.env` (gitignored) and add the variable name to `.env.example`.
4. Don't commit, push or deploy. The lead reviews and commits.
5. Keep changes small. Edit files rather than rewriting them.
6. When done, append an entry to `collab/HANDOFF.md`: task id, files changed, how to run or test it, open problems. Max 15 lines.
7. If you are blocked or the spec is unclear, stop and write the blocker in `collab/HANDOFF.md` instead of guessing.

## Project facts
- Solana only, open source. The program must be deployed to devnet before submission.
- Demo video must be under 3 minutes.
- The README must separate work done before the hackathon from work done during it.
- Product: **Constella**, a provable personal-data cooperative on Solana. Plan: `collab/constella/PLAN.md`. Technical spec: `collab/constella/SPEC.md`. Read only the sections your task names.
- Solana know-how: `.agents/skills/solana-dev/SKILL.md` (official Solana Foundation skill). Prefer `@solana/kit` + Anchor v1 as it recommends.
- Never invent signatures, proofs or "verified" states. Demo data must be labeled DEMO in code and UI.
