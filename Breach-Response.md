# 🚨 Breach Response (Mass Credential Reset)

## Overview

GlobalAdmin-only emergency system to respond to security breaches. Invalidates all passwords, revokes all sessions, optionally rotates the ENCRYPTION_SALT, and sends mass notification emails with individual password reset links.

**Core file:** `web/_functions/breach_response.php`
**Admin page:** `web/Go2My.Link/_admin/public_html/pages/security/breach-response.php`

## Functions

| Function | Purpose |
| --- | --- |
| `g2ml_breachResponse()` | Orchestrates the full breach response process |
| `g2ml_invalidateAllPasswords()` | Sets all passwordHash to `[INVALIDATED]` and forcePasswordReset = 1 |
| `g2ml_revokeAllSessions()` | Deactivates all entries in tblUserSessions |
| `g2ml_sendMassResetEmails()` | Sends batch notification emails (50/batch) with individual reset tokens |
| `g2ml_rotateEncryptionSalt()` | Re-encrypts all sensitive settings with new key in a transaction |
| `g2ml_logBreachResponse()` | Logs to dedicated audit file + activity log |

## Execution Flow

1. Validate caller is GlobalAdmin
2. Check `security.breach_response_enabled` setting
3. Check cooldown (`security.breach_response_cooldown` seconds since last response)
4. **Set cooldown timestamp immediately** (prevents TOCTOU race condition)
5. Invalidate ALL passwords (including inactive users)
6. Revoke ALL active sessions
7. Send batch notification emails (50 users per iteration)
8. Optionally rotate ENCRYPTION_SALT (in a database transaction)
9. Log completion with summary statistics

## Security Measures

| Measure | Purpose |
| --- | --- |
| Transaction wrapping | Salt rotation rolls back on any failure (prevents mixed-key state) |
| Memory clearing | Plaintext overwritten with null bytes after re-encryption |
| TOCTOU prevention | Cooldown timestamp set at START, not end |
| Control char stripping | `[\x00-\x1F\x7F]` removed from reason text |
| UTC timestamps | `gmdate()` throughout for consistent audit trail |
| Bounded time limit | `set_time_limit(3600)` not unlimited |
| Token verification | Storage verified before email dispatch |

## Login Flow Integration

After `loginUser()` verifies the password, it checks `forcePasswordReset`:

1. If `forcePasswordReset = 1`, generate a new reset token
2. Store token in `$_SESSION['forced_reset_token']` (NOT in URL)
3. Return `forcePasswordReset => true` to caller
4. Login page redirects to `/reset-password?forced=1`
5. Reset-password page reads token from `$_SESSION` (one-time use)

## Settings

| Key | Type | Description |
| --- | --- | --- |
| `security.breach_response_enabled` | boolean | Allow breach response from admin |
| `security.breach_email_batch_size` | integer | Users per batch for mass email |
| `security.breach_response_cooldown` | integer | Min seconds between responses |

## Audit Logging

All breach responses are logged to:

- `web/_uploads/logs/breach_response.log` — dedicated file with UTC timestamps
- `tblActivityLog` — standard activity log with `breach_response_*` action types
