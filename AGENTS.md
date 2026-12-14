# Collaboration Guide (`AGENTS.md`)

Shared engineering rules for **CivicFolio** (`https://github.com/HuMaN-OG/CivicFolio`).

## Coordination Rules
- Check `origin/main` before modifying code or documentation.
- Work on separate branches for unreviewed updates and run `npm run verify` (`node --check` + `node --test tests/*.test.js`) before pushing.
- Keep default sample data explicitly fictional (`Alex Morgan`); never publish personal phone numbers or confidential notices into sample fixtures.
- Maintain strict honesty around the ATS-style keyword checker: it computes dictionary coverage (`js/matcher.js`), not proprietary ATS pass probabilities.
- Update `docs/PROJECT_STATUS.md` and `docs/TASK_BOARD.md` at session handoff.
