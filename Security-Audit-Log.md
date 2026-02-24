# 🔒 Security Audit Log

## Overview

This page documents all security audits performed on Go2My.Link, their findings, and the fixes applied.

---

## Audit 1 — Pre-Release (v1.0.0-rc)

**Date:** 2026-02-23
**Scope:** All components (A, Admin, B, C) — W3C, WCAG, OWASP
**Files modified:** 20
**Commit:** `d8a8f59`

### Security Fixes

| Severity | Finding | Fix |
| --- | --- | --- |
| HIGH | DOM-based XSS via `innerHTML` on copy button | Changed to `textContent` |
| HIGH | SQL injection via OUT parameter names in `dbCallProcedure()` | Added regex validation |
| HIGH | Open redirect on consent API redirect | Added same-origin referer allowlist |
| MEDIUM | Missing SRI hash on Bootstrap RTL CSS CDN | Added `integrity` attribute |
| LOW | Referrer leakage on external `target="_blank"` links | Added `noreferrer` to 7 files |

### Accessibility Fixes

- `aria-hidden="true"` on navbar toggler icon
- `aria-live="assertive"` on countdown timer
- Debug panel contrast (#666 → #999)
- Footer link hover/focus state
- Bootstrap `text-muted` → `text-body-secondary`

### Email Template Fixes

- Footer text contrast: `#6c757d` → `#5a6268` (4.58:1 → 5.74:1)

---

## Audit 2 — Email & Breach Response

**Date:** 2026-02-24
**Scope:** email.php, breach_response.php, auth.php, login page, admin breach page, email templates, SQL seed
**Files modified:** 25
**Commit:** `1ab9a50`

### Findings Summary

| Agent | Findings | CRITICAL | HIGH | MEDIUM | LOW | INFO |
| --- | --- | --- | --- | --- | --- | --- |
| breach_response.php | 20 | 1 | 3 | 7 | 5 | 4 |
| email.php | 14 | 0 | 3 | 3 | 3 | 5 |
| Admin pages + auth.php | 19 | 0 | 3 | 5 | 4 | 7 |
| Email templates + SQL | 9 | 0 | 0 | 1 | 4 | 4 |
| **Total** | **62** | **1** | **9** | **16** | **16** | **20** |

### Fixes Applied (16 actionable)

| Severity | Issue # | Finding | Fix |
| --- | --- | --- | --- |
| CRITICAL | #82 | Salt rotation without transaction | Wrapped in `dbBeginTransaction()`/`dbCommit()`/`dbRollback()` |
| HIGH | #79 | CRLF injection on email recipient | `FILTER_VALIDATE_EMAIL` + CRLF regex check |
| HIGH | #80 | CRLF injection on email subject | `str_replace(["\r", "\n", "\0"], '', $subject)` |
| HIGH | #80 | CRLF injection on DB-sourced headers | `preg_replace('/[\r\n\0]/', '', ...)` on From/Reply-To/etc. |
| HIGH | #81 | Path traversal in template loading | `^[a-zA-Z0-9_-]+$` validation on template names |
| HIGH | #83 | TOCTOU race on breach cooldown | Cooldown timestamp set at START |
| HIGH | #84 | Reset token leaked in URL | Moved to `$_SESSION['forced_reset_token']` |
| HIGH | #79 | Extra headers could override critical headers | Blocked headers allowlist |
| MEDIUM | #85 | Control characters in breach reason | `preg_replace('/[\x00-\x1F\x7F]/', '', $reason)` |
| MEDIUM | #82 | Plaintext in memory after re-encryption | `str_repeat("\0", strlen($plaintext))` + `unset()` |
| MEDIUM | #85 | `date()` not UTC | Changed to `gmdate()` |
| MEDIUM | #85 | `set_time_limit(0)` unbounded | Changed to `set_time_limit(3600)` |
| MEDIUM | #86 | No-cache headers on breach page | `Cache-Control: no-store` + `Pragma: no-cache` |
| MEDIUM | #86 | Reason field unbounded | `maxlength="500"` + server-side validation |
| LOW | #87 | Double-encoding on login email field | Removed redundant `g2ml_sanitiseOutput()` |
| LOW | #85 | Error suppression with `@` | Removed from `mail()`, `mkdir()`, `file_put_contents()` |

### GitHub Issues Created

Issues #79–#87 (bugs/security) and #88–#90 (features) created retrospectively and closed with commit `1ab9a50`.
