---
name: owasp-security-check
description: >-
  Read-only security audit of a whole TypeScript/React/Node.js codebase, or of
  a single PR or new module, against the OWASP Cheat Sheet Series. Verifies
  every finding in code, rates by severity, drafts an issue. Use when user says
  owasp, security audit, security check, cheat sheet check, or before releasing
  LAN/self-hosted features.
---

# OWASP Security Check

Read-only security audit against the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/). The checklist with review questions and `rg` search patterns lives in `references/checklist.md`. Load it first.

## Modes
- **Full audit:** the whole repository, once or before a release.
- **PR or module review:** only the changed files. Pick the checklist sections that match the change (uploads: section 6, outbound fetch: section 7, a new route: sections 2, 3 and 7).

## Steps
1. Get the current state read-only (default branch or PR head) into a scratch folder. Never push, never change the repo, never log in anywhere.
2. Read the project's agent rules (e.g. `AGENTS.md`) and existing security guardrails (CI checks, route policies, permission services) so known protections count as present.
3. Pick the relevant checklist sections for the stack and say briefly which ones do not apply and why.
4. For each relevant section, answer every review question against the real code. Run the search patterns, then verify each hit against the actual data flow. Never report an unverified tool hit.
5. Optional extras when quick: `npm audit --omit=dev`, semgrep `p/owasp-top-ten`. Verify their findings by hand too.
6. Rate each gap: critical, high, medium, low/info. Account for the deployment context (local-only vs. LAN, tunnel, self-hosted or public). Mark deliberate project decisions and false positives as such.
7. Say honestly what could not be checked (live server tests, missing tools, real proxies).

## Output
- Short report: number of sheets checked, gaps by severity with `path:line` evidence, OWASP link, fix proposal and rough effort in days, what is already strong, limits.
- Optional issue draft (one umbrella issue with checkboxes). In a public repo, leave out exploit details; critical findings go to a private security advisory instead.
- Create issues or PRs only after the owner approves.

## Licence
OWASP content is CC BY-SA 4.0. Link to the official pages and write findings in your own words; don't copy sheet text.
