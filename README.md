# session-workflow

One-page map and prompt clipboard for running structured coding sessions on any GitHub repository.

## Workflow

1. **01 Repo setup (once):** Run Prompt 1 to create two documentation paths (not Git branches):
   - **LLM friendly:** `AGENTS.md`, `docs/ai/`, `repomix.config.json`
   - **Human friendly:** `SESSION_BOARD.md` (`S01`, `S02`, `S03`...)
2. **02 Session start:** Run Prompt 2 to read the docs, set the session ID and goal, and load only relevant context.
3. **03 Work:** Implement the scoped task within feature boundaries.
4. **04 Verify:** Check `git status`, `git diff`, build, and tests.
5. **05 Close and organise:** Run Prompt 3 (diff only) to update both documentation paths and prepare the next slot.
6. **06 Manual commit / tag:** Commit manually and loop back to `02`.

## Files

- `index.html` — single-file app (HTML, CSS, and JS). No build step, framework, or backend.
- `README.md` — this file.

## Adding the 3 prompts

Right now all three prompt slots are empty paste boxes saved to your browser's `localStorage` so nothing is invented or rewritten.

- **In the browser:** paste each prompt into P1, P2, or P3. It saves locally and copies verbatim.
- **Hard-embedded in `index.html`:** put the three strings into `<script id="embedded-prompts" type="application/json">["", "", ""]</script>` as valid JSON strings (escaping `</script` as `<\/script`).
