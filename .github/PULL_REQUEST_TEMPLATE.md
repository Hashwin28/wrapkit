<!--
Before opening a Pull Request:
1. Ensure you requested assignment on the issue and were assigned before starting work.
2. Only hold ONE active assigned issue at a time in this repository.
3. Keep your diff focused solely on the linked issue — no unrelated edits or unreviewed AI-generated boilerplate.
-->

## Linked Issue

Closes #<!-- issue number, e.g. Closes #1 -->

## Type of Change

- [ ] Documentation / Localization / Metadata (no Android build changes)
- [ ] Bug fix
- [ ] Enhancement / Feature
- [ ] Tests / Accessibility / Refactor / Code Quality

## Summary (What & Why)

<!-- Explain clearly what changed, why you chose this approach, and which module(s) or files are affected. -->

- **Affected files / modules:**
- **What changed:**
- **Why this approach:**

## Verification & Evidence

<!-- List exact checks/commands you ran (or docs/JSON validation for non-code PRs). Attach Light & Dark screenshots for any UI changes. -->

- **Checks run & results:**
- **Screenshots (UI changes only, Light + Dark):**

## Contributor, Code Quality & Architecture Checklist

- [ ] **Assignment & 1-issue limit:** I was assigned to the linked issue first and currently have no other open assigned issues here.
- [ ] **Scoped & idiomatic changes:** No unrelated file edits, duplicated logic, unused imports, or dead code.
- [ ] **Zero network permissions:** Verified no `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, or telemetry SDK was added (`NetworkIsolationManifestTest` passes).
- [ ] **Module boundaries:** `:engines:pure` still contains zero `android.*` or `androidx.*` imports.
- [ ] **Ephemeral files & caps:** Temp artifacts stay inside `context.workspace` and enforce `ResourcePolicy` limits + `context.checkCancelled()`.
- [ ] **Tests & Build (if code changed):** Unit tests, `detekt`, `:app:lintVitalRelease`, and `:app:assembleRelease` pass locally.
- [ ] **Visual QA (if UI changed):** Tested on Daylight Paper (Light), Obsidian Studio (Dark), and Pure AMOLED.
