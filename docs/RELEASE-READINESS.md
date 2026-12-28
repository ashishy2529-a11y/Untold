# UNTOLD release-readiness checklist

> This document is a gate, not a claim that the gates have passed. Mark an item complete only when the evidence is attached to the release candidate commit.

## Status vocabulary

- **Implemented foundation** — repository code or migration exists.
- **Partial** — part of the user journey exists, but the end-to-end experience is incomplete.
- **Pending** — work or evidence is still required.
- **Verified** — tested on the exact release candidate and evidence recorded.

## Product and UX

- [ ] Freeze the V1 scope and explicitly defer unfinished module cards.
- [ ] Make private, pending, approved, rejected and removed states visually distinct.
- [ ] Add clear loading, empty, success and recoverable error states.
- [ ] Confirm keyboard navigation, visible focus, labels and contrast.
- [ ] Confirm responsive behaviour at narrow mobile, tablet and desktop widths.
- [ ] Replace any sample content that could be mistaken for live user submissions with clearly labelled demo content.

## Authentication and account lifecycle

- [ ] Test registration, login, logout and session expiry.
- [ ] Add email verification or document an approved alternative.
- [ ] Implement secure password reset and account recovery.
- [ ] Add login and registration throttling / rate limiting.
- [ ] Ensure logout and password changes revoke relevant sessions.
- [ ] Define account export and deletion, including backups and retention.

## Private writing

- [ ] Verify create, list, read, update and delete for THE VOID and THE UNSENT.
- [ ] Verify cross-account access is denied for every operation.
- [ ] Complete frontend editing and save/cancel/error states.
- [ ] Confirm private titles and content are ciphertext at rest.
- [ ] Document key storage, backup, versioning, rotation and recovery.
- [ ] Verify private content never appears in community feeds, analytics or logs.

## Community and moderation

- [ ] Verify all new submissions start as PENDING.
- [ ] Verify only APPROVED content is returned by the public feed.
- [ ] Build a moderator dashboard; do not rely on manual API calls for normal operations.
- [ ] Add a safe moderator provisioning and revocation runbook.
- [ ] Define policy, escalation, appeals, staffing and response targets.
- [ ] Add abuse prevention / rate limits for submissions and reports.
- [ ] Test report, block, unblock and audit behaviour.
- [ ] Confirm moderators cannot access private writing through moderation endpoints.

## Infrastructure and operations

- [ ] Select hosting, database, domain and email providers.
- [ ] Store production secrets outside source control.
- [ ] Configure HTTPS, secure cookies, CORS and security headers for the real domain.
- [ ] Configure database backups and perform a restore drill.
- [ ] Configure health checks, monitoring, alerting and privacy-safe logs.
- [ ] Document incident response, rollback and data breach escalation.
- [ ] Run dependency and vulnerability checks.
- [ ] Obtain independent security and privacy review appropriate to the release.

## Test evidence

For each release candidate, record:

| Evidence | Required value |
|---|---|
| Commit | Exact full Git SHA |
| CI run | GitHub Actions run URL and conclusion |
| Frontend | Build output and browser/device checks |
| Backend | Test report and integration-test output |
| Database | Migration result on clean database |
| Privacy | Cross-account denial evidence |
| Encryption | Ciphertext-at-rest and key-handling evidence |
| Moderation | Pending/approve/reject/report/block evidence |
| Recovery | Backup restore evidence |
| UX | Genuine screenshots from the tested build |

## Release decision

A release is **NO-GO** if private data boundaries, moderator access, key recovery, backups, account recovery, or community safety operations are unverified. Do not invite real users or enter sensitive writing until the release owner signs off all critical gates.
