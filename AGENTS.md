# Agent instructions

## Common rules

These rules are the same in all of the owner's code projects. The sections below may be stricter.

### Delivery
- Work on a feature branch and deliver through a pull request. Never push to `main`.
- Keep the change focused and preserve unrelated work.
- Add or update tests when behavior changes. Never weaken, skip or delete a test to make a check pass.
- Report only the checks you ran, and say what you did not. If you are blocked, name the blocker.
- Never commit secrets, credentials or personal data.

### Code review
- Iterate in draft. Mark the pull request ready before expecting a Copilot review, then wait for its review
  of the latest commit. If none arrives, say so.
- Check every comment against the code. Do not apply suggestions blindly.
- Fix valid findings. For a rejected finding, reply with the reason.
- Resolve a thread only after the fix is pushed or the reason is posted. Leave it open if the owner must decide.
- Never approve your own work or bypass branch protection.

### Merging
- Merge only when checks pass, the latest commit is reviewed, threads are resolved and the merge rule below allows it.
- Always get the owner's confirmation before merging changes to workflows, Dependabot, agent instructions,
  security tooling, deploy or release code, or code that handles tokens or secrets.

## This repository

**Merge rule:** an implementation request includes merging; don't wait to be asked. Sensitive changes above still need confirmation.

Repository-specific instructions are in
[`.github/copilot-instructions.md`](.github/copilot-instructions.md). Read them
before making changes; the list below only summarizes them.

- **Test:** `python -m unittest discover -s tests -v` (Windows, Python 3.11+,
  standard library only). Node.js and a Chromium browser enable optional
  dashboard tests.
- **Non-Windows agents:** run the platform-independent modules listed in
  `.github/copilot-instructions.md`; the pull request's Windows checks are
  authoritative for everything else.
- **No side effects:** don't run `install`, `start`, `run`, or `dashboard` (the
  default with no command). They track real activity, and `install` registers
  sign-in startup. `status` and `mcp` are safe. See the README's "Development"
  section.
- **Privacy:** never commit activity databases, exports, or other personal
  activity data.
- **Pull requests:** fill in the
  [pull request template](.github/PULL_REQUEST_TEMPLATE.md). Changes to
  workflows, Dependabot, security tooling, signing, packaging, release logic,
  agent instructions, or token-handling code need explicit maintainer
  confirmation before merging.
