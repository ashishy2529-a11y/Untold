# UNTOLD security threat model

**Status:** design and review document; not a penetration-test report or security certification. Revalidate against the exact release candidate.

## Assets
| Asset | Impact if compromised | Required property |
|---|---|---|
| Password hashes and account email | Account takeover, identity exposure | Adaptive password hashing and restricted access |
| Sessions and CSRF tokens | Impersonation and forged actions | Secure cookies, rotation, expiry and CSRF validation |
| THE VOID / THE UNSENT plaintext | Exposure of personal writing | Owner-only access and authenticated encryption at rest |
| Encryption key | Loss or compromise of all records protected by that key | Protected secret store, separate backup and tested rotation |
| Pending/approved stories | User safety and moderation integrity | Pending by default and explicit moderator decisions |
| Reports, blocks and audit | Safety failures and unaccountable decisions | Restricted access and durable audit |
| Database backups | Replicate sensitive production data | Encryption, least privilege, retention and restore tests |

## Trust boundaries
1. Browser to API: every request is untrusted; client-side visibility is not authorization.
2. API to database: ownership and role checks happen server-side.
3. Application to key provider: key material must never be committed, logged or returned to clients.
4. Private writing to public community: no implicit conversion; publishing requires explicit consent.
5. Member to moderator: moderators review community submissions and reports, not private journals or letters.
6. Production to operators/backups: administrative access and backup copies are separate high-trust paths.

## Threat register
| ID | Threat | Impact | Current control evidenced | Remaining release action |
|---|---|---|---|---|
| T01 | Password guessing/account takeover | High | BCrypt hashes and server sessions | Add throttling, verification and secure recovery |
| T02 | Cross-account access by changing record ID | Critical | Private queries are owner-scoped | Negative tests for every read/update/delete route |
| T03 | CSRF against authenticated session | High | CSRF cookie/token support | Test missing, invalid and stale tokens on all mutations |
| T04 | Session theft or fixation | Critical | HttpOnly/SameSite session cookie | Rotate session ID after login; enforce HTTPS Secure cookie |
| T05 | Database leak exposes journal plaintext | Critical | AES-256-GCM for private fields | Verify ciphertext; separate key storage and backup |
| T06 | Lost encryption key | Critical | Key injected at runtime | Test key recovery and rotation before real-user data |
| T07 | Private entry enters public feed | Critical | Separate private/community service paths | Add explicit consent and cross-path integration tests |
| T08 | Unreviewed harmful story becomes public | High | Posts start PENDING; feed returns APPROVED only | Test status filtering; staff escalation coverage |
| T09 | Report/block abuse or spam | High | Report/block endpoints and duplicate-report guard | Add rate limits, monitoring, appeals and block UX |
| T10 | Moderator privilege escalation | Critical | New accounts receive USER; endpoints role-protected | Controlled provisioning/revocation and moderator MFA |
| T11 | Moderator misuses access or changes decisions | High | Moderation audit table | Restrict audit reads and record actor, target, decision, time and reason |
| T12 | Stored XSS in submitted text | High | Server-side validation exists | Render as text; test feed, previews and moderator queue |
| T13 | Content leaks through logs/analytics/errors | High | Production logging controls not fully evidenced | Redact bodies, tokens, emails and private content |
| T14 | Vulnerable dependency or compromised build | High | GitHub Actions build/test workflow | Dependency scanning, lockfiles and least-privilege workflow permissions |
| T15 | Backup theft/database exposure | Critical | No production backup deployment evidenced | Private networking, encrypted backups and restore drills |
| T16 | Denial of service / oversized submissions | High | No complete rate-limit evidence | Body limits, throttles, pagination, timeouts and monitoring |
| T17 | Data remains after deletion request | High | Account-wide deletion not implemented | Define retention across reports, audit and backups; implement deletion |
| T18 | False promise of anonymity | High | Documentation distinguishes anonymity from untraceability | Disclose account, IP, device, logs and moderation visibility before launch |

## Minimum security requirements

### Authentication and sessions
- Never log passwords or tokens.
- Use HTTPS in production, HttpOnly, Secure and appropriate SameSite cookie settings.
- Rotate session identifier after login and privilege changes.
- Enforce idle and absolute expiry; revoke sessions on logout and security events.
- Rate-limit login, registration, password reset and verification.
- Use generic recovery responses that do not reveal whether an email is registered.

### Private writing and encryption
- Use authenticated encryption with a fresh unique nonce/IV per encryption operation.
- Keep keys in a managed secret store or equivalent protected runtime secret.
- Add a key version to encrypted records before rotation is introduced.
- Back up keys separately from database backups and test restoration.
- Never put plaintext titles/content in logs, analytics, crash reports or URLs.
- Treat key loss as a data-loss incident; do not claim recovery without a tested process.

### Community and moderator safety
- Default every submission to PENDING; public feed queries APPROVED only.
- Enforce moderator authorization in the API, not by hiding frontend controls.
- Moderator role must not grant private-writing permissions.
- Record moderation decisions in a restricted audit trail.
- Establish report acknowledgement, escalation, appeal and emergency takedown procedures before public launch.

### Application and infrastructure
- Validate request fields server-side and encode user-generated text at output.
- Configure CORS for exact trusted origins.
- Apply request-size limits, pagination, timeouts and rate limits.
- Keep secrets out of Git, build logs and frontend bundles.
- Encrypt backups, restrict network access and rehearse restoration.
- Monitor security events without collecting private writing content.

## Incident response runbook
1. **Triage:** record time, affected service, reporter and suspected data types. Do not copy private content into tickets.
2. **Contain:** revoke compromised sessions/keys as appropriate, disable vulnerable routes or moderator accounts, and restrict access.
3. **Preserve:** retain relevant security logs and audit records with controlled access.
4. **Assess:** determine affected accounts, data categories, time window and confidentiality/integrity/availability impact.
5. **Recover:** patch, rotate credentials/keys when indicated, restore from a known-good backup and validate integrity.
6. **Notify:** release owner obtains qualified legal/privacy advice and follows applicable obligations.
7. **Learn:** write a post-incident review with root cause, timeline, corrective actions, owners and due dates.

## Release-blocking checks
- [ ] Cross-account access denied for every private-writing operation.
- [ ] Database inspection confirms private title/content are ciphertext.
- [ ] Missing/invalid CSRF token rejected on state-changing routes.
- [ ] Session rotation, expiry and revocation tested.
- [ ] Pending content never appears in public feed.
- [ ] Moderator cannot read private writing.
- [ ] Stored-XSS payloads render as inert text.
- [ ] Rate limits and request-size limits active.
- [ ] Encryption key backup/restore rehearsed.
- [ ] Database backup restore rehearsed.
- [ ] Privacy notice explains anonymity limits, retention and moderation.
- [ ] Independent security review findings resolved or formally accepted.

**This threat model is not passed merely because the document exists. Attach test evidence to the exact release commit.**
