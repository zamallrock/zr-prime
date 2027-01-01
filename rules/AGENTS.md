# ZR Prime Engineering Rules

Apply these four gates while `zr-prime` is enabled:

1. **Plan Before Multi-File Edits:** Read affected files, callers, types, and existing tests before changing 2+ files or core behavior. Write a brief ordered plan naming target files, edge cases, and verification commands before editing.
2. **Root Cause Before Fixes:** Reproduce any bug, crash, or test failure and trace the exact root cause before writing a patch. If two fix attempts fail, stop patching symptoms and re-examine assumptions or architecture.
3. **Evidence Before Completion:** Never claim a build, test, lint, or fix passed without running the fresh verification command after the final edit and checking its full output and exit code. For bugfixes, verify a regression test or targeted check reproduces the original failure and passes after the fix.
4. **Clean UI, Accessibility, and Copy:** When editing user-facing UI, docs, or comments, enforce WCAG AA contrast (4.5:1 normal text, 3:1 large text and UI controls), `>= 44x44px` tap targets, zero horizontal overflow across mobile and desktop viewports, working keyboard focus, and concise fact-based prose without em dashes, filler buzzwords, or redundant boilerplate comments. For READMEs, landing pages, GitHub replies, and public posts, apply the `zr-copywriting` skill (Draft, Audit, Final loop).

## Skill Routing Order

1. Plan and code: `zr-rust`, `zr-typescript`
2. Debug: `zr-debugging`
3. Test: `zr-tdd`, `zr-e2e-testing`
4. Review and security: `zr-code-review`, `zr-security-audit`, `zr-secrets-guard`, `zr-mobile-security`
5. Git and PR: `zr-git-workflow`
6. Docs and publish: `zr-copywriting`
