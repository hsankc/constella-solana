@AGENTS.md

## Lead workflow (Claude)
Split by difficulty, not by volume. Claude writes the code that decides whether the project works or wins: the Solana program, anything that moves money or checks signatures, oracle and settlement logic, core flows, tricky bugs. Codex gets the simple, repetitive, token-heavy work: scaffolding, config, UI boilerplate and styling, scripts, test boilerplate, docs, web research. Claude reviews everything Codex writes.

1. Write the task spec to `collab/tasks/<ID>.md` (goal, files to touch, acceptance check). Mark it `codex` in `collab/TASKS.md`.
2. Run Codex from Git Bash (prompt goes in from the spec file, which keeps UTF-8 intact):
   `bash collab/run-codex.sh <ID>` — default model `gpt-6.2-sol`, effort `medium`.
   For hard tasks: `bash collab/run-codex.sh <ID> gpt-6.2-astra high`.
   Don't rely on `~/.codex/config.toml`: its `gpt-5.5` model is rejected by the CLI. Codex's sandbox keeps `.agents/` read-only, so shared files live in `collab/`.
3. Read only `collab/logs/<ID>.last.md`, the new `collab/HANDOFF.md` entry and `git diff`. Open the full log only if something failed.
4. Accept with `git add` (so the next `git diff` shows only new work), or write a follow-up spec. Fix things under ~30 lines yourself.
5. Mark the task `done` in `collab/TASKS.md`. Commit only when the owner says so.
