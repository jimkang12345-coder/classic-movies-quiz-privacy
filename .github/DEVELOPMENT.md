# Classic Movies Quiz Privacy development guide

[Repository instructions](../AGENTS.md) · [README.md](../README.md) · [index.html](../index.html)

This is a support and policy site. Verify published links separately from any app submission.

## Start a change

1. Read the repository and nearest folder instructions. Check the requested app, platform and branch against the actual checkout. If the guide is on a documentation branch, locate the intended source before editing.
2. Check the branch, commit, working changes and any overlapping work. Preserve other contributors’ edits. A dated handoff is evidence from that date.
3. Keep implementation, tests and documentation in the existing project locations. Keep generated builds, device backups, credentials, personal data and local work journals out of source control. Respect established project exceptions for intentional assets.

## Hand off work

Use the existing issue, pull request or project log. Where none exists, include the following in the handoff. No extra tracking file is needed for a routine change.

| Field | What to record |
|---|---|
| Change | Date with time zone, purpose, affected component and remaining work |
| Source | Repository, actual branch and commit, plus any uncommitted changes |
| Integration | Target branch and evidence that the change is present, or mark it separate or unknown |
| Tests | Environment, checks run, outcomes, failures and checks still pending |
| Release | Intended version or build when known. Record submission and publication only with dated evidence |
| Next step | The next concrete action and any decision that requires the owner |

Use one descriptive summary per change and link related commits. Keep existing revision identifiers stable. If a shared revision tracker is available, reuse its assigned ID. Other checkouts can use the commit SHA. Never guess the next number independently.

Repository-specific approval, privacy and release rules still apply. This guide grants no permission to publish, deploy, submit or install.
