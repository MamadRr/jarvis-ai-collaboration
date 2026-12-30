# JARVIS AI Collaboration Workspace

This repository is a temporary, public workspace for narrowly scoped collaboration on the personal JARVIS project.

## Security boundary

- The primary JARVIS source repository remains private.
- This workspace must contain only the minimum sanitized material needed for a specific review or task.
- Never add signing keys, keystores, passwords, API keys, access tokens, private certificates, personal data, device identifiers, or unredacted logs.
- Do not mirror the primary repository or copy its full source tree here.
- Treat every commit as permanently public: deleting a file later does not remove copies, forks, caches, or prior Git history.
- Do not include exploit instructions or target details for systems without explicit authorization.

## Collaboration workflow

1. Open a narrowly scoped task with its goal, allowed files, constraints, and acceptance criteria.
2. Share only the reviewed, sanitized excerpts or files required for that task.
3. AI collaborators provide analysis or proposed patches; no collaborator receives secrets or signing material.
4. Review every proposed change against the private primary repository, its architecture, tests, and security requirements before transferring anything.
5. Transfer approved changes manually through a development branch in the private repository. Never merge directly to its main branch without the project's normal review gates.
6. After the task, remove temporary workspace files and access that is no longer needed. Remember that public Git history and external copies may remain.

## Task handoff template

For each task, document:

- **Task ID and date**
- **Goal / problem**
- **Allowed scope** (exact files or excerpts)
- **Out of scope**
- **Constraints** (compatibility, privacy, security, cost)
- **Acceptance criteria**
- **Tests required**
- **Review status and approved commit/reference**

## Rule

When in doubt, do not publish. Ask for review of the proposed material before committing it.
