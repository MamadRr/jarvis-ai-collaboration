# JARVIS — Next Coding Task

**Task:** JARVIS-P1-S1-IMPLEMENT  
**Date:** 2026-12-30  
**Private source of truth:** `MamadRr/jarvis-android`  
**Working branch:** `development/jarvis-agent-core`  
**Known base snapshot:** `9143000c76e00c24486e445f7ea8c686a93f8b7a`  
**Current phase:** Phase 1 — Foundation and core runtime  
**Current step:** Step 1 — Repository and architecture baseline

## Do the work

This is an implementation task, not another planning or documentation exercise.

1. Inspect the actual source tree and current branch before editing. Do not assume the known SHA is still the branch head; report the exact head you used.
2. Complete the code-level work needed for Phase 1 / Step 1 only: make the repository's architecture boundaries and current runtime wiring coherent, remove obsolete/conflicting scaffolding if safe, and add or correct focused tests.
3. Prefer small, compiling changes. Do not rewrite working subsystems or add placeholder features.
4. Run the available Gradle checks: debug build, lint, unit tests, and Android-test source compilation. Do not claim device/emulator tests were run.
5. Commit changes only to `development/jarvis-agent-core` (or a clearly named task branch based on it). Do not touch `main`, merge PRs, or change release signing.

## Product and safety constraints

- JARVIS is a private personal Android assistant, not a public commercial chatbot.
- Preserve the existing application identity and update/signing compatibility. Never request, read, commit, or transmit signing keys, passwords, tokens, or personal data.
- Keep the main branch unchanged.
- AI-generated plans/data are untrusted input; they must not bypass deterministic validation, tool authorization, or owner confirmation.
- Keep cloud inference privacy separate from encrypted backup: encryption at rest does not mean prompt data sent to a cloud model is end-to-end encrypted.
- No emulator, APK installation, or device acceptance testing in this phase.

## Report only

Return:
- exact source branch and full commit SHA inspected;
- files changed and why;
- tests/checks actually run with pass/fail results;
- remaining blockers for Step 1;
- commit SHA (if changes were committed).

If the private repository is inaccessible, do not invent findings or write speculative code. State that access is unavailable and request only the minimum specific source files needed to proceed.

Do not spend this task writing another proposal, review template, or broad roadmap.