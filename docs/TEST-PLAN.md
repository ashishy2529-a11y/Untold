# UNTOLD verification and test plan

**Document type:** test plan and evidence template. This is not a claim that these tests have already run.

## 1. Test strategy
| Layer | Purpose | Evidence |
|---|---|---|
| Static/build | Catch syntax, compilation and bundling failures | GitHub Actions run URL and logs |
| Unit | Validate service, validation and encryption behaviour | JUnit reports |
| Integration | Validate controllers, persistence, sessions, CSRF and migrations | Reports against disposable MySQL |
| Authorization | Prove one account cannot access another account's records | Explicit negative test results |
| UI | Verify loading, empty, error, form and navigation states | Browser screenshots and notes |
| Responsive/accessibility | Verify mobile/tablet/desktop and keyboard basics | Device/browser matrix |
| Security | Validate abuse controls, output encoding, secrets and key lifecycle | Security test report |
| Operations | Validate backups, restore, monitoring and rollback | Dated drill record |

## 2. Test environment
Use a disposable test database and fictional accounts only. Never run destructive tests against production.

Record: release commit SHA; frontend build/Node version; backend Java/Maven versions; MySQL version; browser/OS; test date; tester; CI run URL.

## 3. Core functional cases
| ID | Area | Steps | Expected result | Evidence |
|---|---|---|---|---|
| AUTH-01 | Registration | Register a valid new account | Account created with USER role | Not recorded |
| AUTH-02 | Duplicate | Register same normalized email again | Safe error; no duplicate | Not recorded |
| AUTH-03 | Login | Use correct credentials | Authenticated session created | Not recorded |
| AUTH-04 | Invalid login | Use incorrect password | Generic failure; no account detail leak | Not recorded |
| AUTH-05 | Logout | Logout then call protected endpoint | Session invalidated | Not recorded |
| AUTH-06 | Expiry | Wait past idle timeout | Session no longer authorizes | Not recorded |
| AUTH-07 | CSRF | Mutate without valid token | Request rejected | Not recorded |
| VOID-01 | Create | Create private VOID entry | Saved for signed-in owner | Not recorded |
| VOID-02 | Read/list | Read own entries | Only own entries returned | Not recorded |
| VOID-03 | Update | Update own entry | Updated content persists | Not recorded |
| VOID-04 | Delete | Delete own entry | Entry no longer retrievable | Not recorded |
| UNSENT-01 | CRUD | Repeat create/read/update/delete | Same ownership guarantees | Not recorded |
| PRIV-01 | IDOR read | Account B requests A's entry ID | Denied/not found; no content disclosed | Not recorded |
| PRIV-02 | IDOR update | B updates A's entry ID | No data change | Not recorded |
| PRIV-03 | IDOR delete | B deletes A's entry ID | A's entry remains | Not recorded |
| CRYPTO-01 | At-rest | Inspect DB row for known test phrase | Plaintext absent from encrypted columns | Not recorded |
| CRYPTO-02 | Wrong key | Start with incorrect key and decrypt | Safe failure; no key/plaintext leakage | Not recorded |
| COMM-01 | Submit | Submit valid story | Stored as PENDING | Not recorded |
| COMM-02 | Feed | Request feed before approval | Pending story absent | Not recorded |
| COMM-03 | Approve | Moderator approves story | Story appears in approved feed | Not recorded |
| COMM-04 | Reject | Moderator rejects story | Story remains absent | Not recorded |
| COMM-05 | Report | Report approved story | Open report recorded; duplicate handling enforced | Not recorded |
| COMM-06 | Block | Block author | Their stories filtered per block rules | Not recorded |
| MOD-01 | Role | USER requests moderation queue | Forbidden/unauthorized | Not recorded |
| MOD-02 | Audit | Moderator makes decision | Audit records actor, target and decision | Not recorded |
| UI-01 | Empty | Open empty private/community views | Clear explanation and next action | Not recorded |
| UI-02 | Errors | Simulate API failure | Recoverable message; no raw stack trace | Not recorded |
| UI-03 | Mobile | Test narrow viewport and touch | No clipped controls or horizontal overflow | Not recorded |

## 4. Security-specific tests
- Stored XSS: submit script and HTML event-handler payloads; they must render as inert text in feed, previews and moderator queue.
- CSRF: missing, malformed and stale tokens must fail on every state-changing browser request.
- Session fixation: session identifier must rotate after successful authentication.
- Brute force: repeated login and registration attempts must be throttled once rate limiting exists.
- Request limits: oversized bodies and unreasonable field lengths must be rejected safely.
- Role escalation: public registration/profile updates must never accept MODERATOR or ADMIN.
- Log inspection: private content, passwords, cookies, CSRF tokens and keys must not appear.
- Dependency review: inspect vulnerable dependencies and document accepted exceptions.
- Key recovery: restore encrypted test records using the documented recovery process.

## 5. Database and migration checks
1. Create a clean disposable MySQL database.
2. Start backend with test-only secrets and credentials.
3. Confirm Flyway applies all migrations in order without manual edits.
4. Run repository integration tests.
5. Restart and confirm migrations do not reapply destructively.
6. Verify foreign keys, uniqueness constraints and indexes against actual schema.
7. Test backup/restore to a separate disposable database.
8. Record migration logs and database version.

## 6. Browser/device matrix
| Device class | Minimum checks | Result |
|---|---|---|
| Android phone | Auth, save, feed, report/block, touch targets | Pending |
| iPhone/Safari | Session cookies, CSRF, responsive layout | Pending |
| Desktop Chrome | Member and moderator flows | Pending |
| Desktop Firefox | Layout, cookies and forms | Pending |
| Desktop Safari/Edge | Layout and session compatibility | Pending |
| Keyboard-only | Focus order, visible focus, dialogs and forms | Pending |

## 7. Defect severity
- **P0 / Critical:** private data exposure, auth bypass, moderator privilege escalation, key compromise. Stop release.
- **P1 / High:** pending content exposed, account takeover weakness, broken deletion, severe data loss. Stop public release.
- **P2 / Medium:** important workflow broken with workaround.
- **P3 / Low:** cosmetic issue or minor inconvenience.

Every defect needs reproducible steps, expected/actual result, affected commit, environment, severity and redacted evidence.

## 8. Execution summary
| Metric | Value |
|---|---|
| Planned cases | 30+ |
| Executed | Not recorded |
| Passed | Not recorded |
| Failed | Not recorded |
| Blocked | Not recorded |
| Open P0/P1 defects | Not assessed |
| Release recommendation | NO-GO until critical gates have evidence |

## 9. Sign-off
A test is Verified only when executed against the exact candidate commit and evidence is linked. A passing build alone does not prove privacy, security, device compatibility or production readiness.

Developer:  
Independent reviewer:  
Release owner:  
Candidate commit:  
Sign-off date:  
Accepted exceptions:
