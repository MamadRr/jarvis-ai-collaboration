# JARVIS Phase 1 — Step 2: Independent Runtime Lifecycle Review

**Task ID:** JARVIS-P1-S2-RUNTIME-REVIEW  
**Private source repository:** `MamadRr/jarvis-android`  
**Expected source branch:** `development/jarvis-agent-core`  
**Expected source head:** `c507512b1ae705937183061ccf3641c8b0f1b252`  
**Review only:** Do not edit, commit, create a PR, or change repository settings.

## Important access rule

The source repository is private. First check whether you genuinely have access to the exact branch and files listed below. Do not claim to have inspected files that you could not open.

If you cannot access the private repository, stop the code review and reply in this chat with:
- the exact access limitation;
- the minimum specific source files and test files needed for review;
- why each requested file is necessary.

Do not guess at the implementation and do not use the public collaboration repository as if it were the source of truth. The public repository contains task instructions only.

## Files to inspect (from the private source branch)

1. `app/src/main/java/app/jarvis/assistant/JarvisApplication.kt`
2. `app/src/main/java/app/jarvis/assistant/AgentRuntime.kt`
3. `app/src/main/java/app/jarvis/assistant/AgentCore.kt`
4. `app/src/main/java/app/jarvis/assistant/MainActivity.kt`
5. `app/src/test/java/app/jarvis/assistant/agent/AgentTest.kt`
6. `app/src/androidTest/java/app/jarvis/assistant/MemoryStoreIntegrationTest.kt`
7. `docs/JARVIS_8_PHASE_48_STEP_TRACKER.md`
8. `docs/SECURITY_THREAT_MODEL.md`

If the branch head is not the expected SHA, report the actual SHA reviewed and do not silently substitute another snapshot.

## Review scope

Inspect the implementation and tests, not only comments. Assess:

- Whether runtime state changes and database operations are serialized safely.
- Whether legacy-memory migration completes before history restoration and before requests can be handled.
- Runtime ownership across Activity recreation, background callbacks, and process shutdown.
- Whether shutdown waits for in-flight work safely without deadlock, data loss, or main-thread blocking.
- Pending approval invalidation on new requests, cancellation, provider/model reconfiguration, Activity recreation, and process death. Stale approvals must never execute.
- Whether callbacks can crash the worker or leave UI/runtime state stuck.
- Whether failed model connection attempts can mutate persisted configuration or replace a working AgentCore.
- Whether tests actually cover these risks. Clearly distinguish tests executed from test sources merely compiled.
- Any additional concrete lifecycle, concurrency, privacy, or security issue demonstrated by the inspected code.

## Security and project constraints

- Model output and external content are untrusted input.
- The model cannot grant permissions or authorize tools.
- Do not recommend persisting executable approval authority across process death.
- Never request signing keys, keystore files/passwords, API tokens, private personal data, or full repository copies.
- No emulator or physical-device testing is required for this review.
- Do not invent bugs. If a concern is not demonstrated, label it as an unverified risk or question.
- Do not modify any source, test, documentation, branch, PR, or settings.

## Required response — send it directly in THIS Copilot Chat

Return the complete result as a normal chat message using this exact structure:

1. **Reviewed snapshot:** exact repository (if accessible), branch, and full commit SHA.
2. **Verdict:** PASS / PASS WITH FINDINGS / BLOCK.
3. **Findings:** each with severity (Critical/High/Medium/Low), exact file and line/function, concrete code evidence, impact, and minimal remediation.
4. **Missing tests:** exact scenario and suggested regression test.
5. **What you did not inspect or run:** state explicitly.
6. **Top next action:** one narrowly scoped recommendation.

**Do not create a report file, do not commit, and do not send the answer only as a repository comment. The owner needs your entire review in this Copilot Chat so they can copy the chat response and send it back to ChatGPT for verification.**
