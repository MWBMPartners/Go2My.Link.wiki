# 📧 Email System

## Overview

Go2My.Link uses PHP's built-in `mail()` function wrapped in `g2ml_sendEmail()` to send transactional emails. The system produces **RFC 2046 multipart/alternative** emails with up to three MIME parts.

## Architecture

**Core file:** `web/_functions/email.php`

### MIME Parts (in order)

1. **text/plain** — Auto-generated from HTML via `g2ml_htmlToPlainText()`
2. **text/x-amp-html** — AMP for Email variant (optional, controlled by `email.amp_enabled` setting)
3. **text/html** — Full HTML template with dark mode CSS and preheader text

### Key Functions

| Function | Purpose |
| --- | --- |
| `g2ml_sendEmail()` | Main entry point — renders template, builds multipart body, sends via `mail()` |
| `g2ml_htmlToPlainText()` | Converts HTML to readable plaintext (headings → UPPERCASE, links → `text [url]`) |
| `g2ml_renderEmailTemplate()` | Renders HTML template via output buffering with `extract($data)` |
| `g2ml_renderAmpTemplate()` | Renders AMP template (returns false if file doesn't exist) |
| `g2ml_buildMultipartBody()` | Assembles multipart/alternative body with MIME boundaries |
| `g2ml_generateMimeBoundary()` | Generates unique MIME boundary strings |

### Templates

**HTML templates:** `web/_includes/email_templates/`

| Template | Used By |
| --- | --- |
| `verify_email.php` | Registration email verification |
| `password_reset.php` | Forgot password flow |
| `password_changed.php` | Password change notification |
| `new_login_alert.php` | New device/location login alert |
| `org_invitation.php` | Organisation member invitation |
| `data_export_ready.php` | GDPR data export download link |
| `data_deletion_requested.php` | Account deletion grace period notice |
| `breach_notification.php` | Mass credential reset notification |

**AMP templates:** `web/_includes/email_templates/amp/` — one per HTML template above.

### Modern Headers

All emails automatically include:

- `List-Unsubscribe` / `List-Unsubscribe-Post` — one-click unsubscribe (RFC 8058)
- `X-Entity-Ref-ID` — unique per email for threading prevention
- `Precedence: bulk` — signals bulk mail to receiving servers
- `Auto-Submitted: auto-generated` — identifies automated email (RFC 3834)

### Dark Mode

All HTML templates include `@media (prefers-color-scheme: dark)` CSS with `g2ml-*` class selectors for dark-aware email clients (Gmail, Apple Mail, Outlook).

## Security

- **CRLF injection prevention** on all header values (`$to`, `$subject`, From/Reply-To, extra headers)
- **Template name validation** — `^[a-zA-Z0-9_-]+$` prevents path traversal
- **Blocked headers list** — prevents `$extraHeaders` from overriding critical headers
- **No error suppression** — `mail()` called without `@` for proper error visibility

## Settings

| Key | Type | Description |
| --- | --- | --- |
| `email.from_address` | string | Sender email address |
| `email.from_name` | string | Sender display name |
| `email.reply_to` | string | Reply-To address |
| `email.amp_enabled` | boolean | Include AMP MIME part |
| `email.plaintext_fallback` | boolean | Include text/plain part |
| `email.list_unsubscribe_url` | url | List-Unsubscribe header URL |
| `email.preheader_enabled` | boolean | Include preheader text |
