# First moderator account bootstrap

UNTOLD does not expose public moderator self-registration or a moderator-promotion endpoint. A trusted database operator must grant the first moderator role manually.

## Before you begin

- Create and verify a normal UNTOLD account using the registration screen.
- Confirm the email address belongs to the person who will perform moderation.
- Use a trusted database administration session with permission to update the `users` table.
- Do not give database credentials to the moderator and do not commit credentials or account details to Git.

## Grant moderator access

Replace the example email with the exact registered account email. Run this as a privileged database operator:

```sql
UPDATE users
SET role = 'MODERATOR'
WHERE email_normalized = LOWER(TRIM('moderator@example.com'))
  AND status = 'ACTIVE';

SELECT email_normalized, role, status
FROM users
WHERE email_normalized = LOWER(TRIM('moderator@example.com'));
```

Verify that exactly one account was updated and the query returns `MODERATOR` and `ACTIVE`. If zero or more than one row is affected, stop and investigate rather than broadening the update.

The moderator must sign out and sign back in so the new role is loaded into the authenticated session. The moderation navigation appears only for a moderator account. The server independently protects every `/api/moderation/**` endpoint with the `MODERATOR` role; hiding the navigation is not the security boundary.

## Revoke moderator access

If the person should no longer moderate, a trusted operator can run:

```sql
UPDATE users
SET role = 'USER'
WHERE email_normalized = LOWER(TRIM('moderator@example.com'))
  AND role = 'MODERATOR';
```

Ask the person to sign out. Also invalidate any active sessions through the application's operational session-management process before relying on revocation for a security incident.

## Operational cautions

- Keep the number of moderators small and grant access only to trusted, trained people.
- Review content consistently against the published community rules; do not use moderation access to browse private THE VOID or THE UNSENT entries.
- The current dashboard supports approving or rejecting pending submissions. It is not a full trust-and-safety operations platform: report investigation detail, appeals, reviewer assignment, escalation, audit export, and staffing procedures still need implementation.
- Never promote an account by changing source code, frontend state, or a user-controlled request. Only the trusted database operator should grant the role.
