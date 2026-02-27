# 📊 Analytics & Tracking

Analytics in Go2My.Link captures click data, marketing attribution (UTM parameters), and third-party click IDs for every redirect through Component B.

## Data Captured Per Click

Every redirect through the shortlink engine logs the following to `tblActivityLog`:

### Request Metadata

| Field | Source | Description |
| --- | --- | --- |
| `requestDomain` | `$_SERVER['HTTP_HOST']` | Domain the click came to (e.g., `g2my.link`, custom domain) |
| `requestPath` | `$_SERVER['REQUEST_URI']` | Full URI including query string |
| `requestMethod` | `$_SERVER['REQUEST_METHOD']` | HTTP method (typically `GET`) |
| `requestReferer` | `$_SERVER['HTTP_REFERER']` | Where the click originated (referring page) |
| `requestUserAgent` | `$_SERVER['HTTP_USER_AGENT']` | Raw User-Agent string |
| `ipAddress` | `g2ml_getClientIP()` | Client IP (supports IPv6, proxy detection) |

### Parsed User-Agent

| Field | Description |
| --- | --- |
| `browserName` | Chrome, Firefox, Safari, Edge, Opera, etc. |
| `browserVersion` | Major.minor version |
| `osName` | Windows, macOS, iOS, Android, Linux, Chrome OS |
| `osVersion` | OS version (Windows NT mapped to marketing names) |
| `deviceType` | `desktop`, `mobile`, `tablet`, `bot` |
| `isBot` | `1` if detected as bot/crawler/spider |

### UTM Tracking Parameters (#92)

Standard UTM parameters are stored in dedicated indexed columns for fast analytics queries:

| Column | Query Param | Example Values |
| --- | --- | --- |
| `utmSource` | `utm_source` | `twitter`, `google`, `newsletter`, `linkedin` |
| `utmMedium` | `utmMedium` | `social`, `cpc`, `email`, `referral` |
| `utmCampaign` | `utm_campaign` | `spring_sale`, `product_launch`, `weekly_digest` |
| `utmTerm` | `utm_term` | `url shortener`, `link management` (paid search keywords) |
| `utmContent` | `utm_content` | `banner_v2`, `cta_blue`, `sidebar_ad` (A/B test variants) |

### Third-Party Click IDs

Advertising platform click identifiers are stored in the `logData` JSON column under the `clickIds` key:

| Parameter | Platform | Purpose |
| --- | --- | --- |
| `fbclid` | Facebook / Meta | Facebook Ads conversion tracking |
| `gclid` | Google Ads | Google Ads conversion tracking |
| `msclkid` | Microsoft Ads | Bing Ads conversion tracking |
| `dclid` | DoubleClick (Google) | Display ad conversion tracking |
| `ttclid` | TikTok | TikTok Ads conversion tracking |
| `li_fat_id` | LinkedIn | LinkedIn Ads conversion tracking |
| `twclid` | Twitter / X | Twitter Ads conversion tracking |
| `mc_cid` | Mailchimp | Mailchimp Campaign ID |
| `mc_eid` | Mailchimp | Mailchimp Email ID |
| `ref` | Generic | Generic referrer parameter |
| `source` | Generic | Generic source parameter |

### GeoIP (Phase 7 — planned)

| Field | Description |
| --- | --- |
| `countryCode` | ISO 3166-1 alpha-2 (from MaxMind GeoLite2) |
| `regionCode` | ISO 3166-2 region |
| `cityName` | City name |
| `latitude` / `longitude` | Coordinates |
| `isVPN` | VPN/proxy detection |

## How UTM Capture Works

### Two Sources of UTM Data

1. **Request-time UTM** — extracted from the short URL query string at click time
   - Example: `g2my.link/abc123?utm_source=twitter&utm_campaign=launch`
   - Captured by `g2ml_extractTrackingParams()` in `redirect_resolver.php`

2. **Stored UTM** — configured on the short URL record in `tblShortURLs` at creation time
   - Set via the dashboard or API when creating/editing a short link
   - Retrieved by `sp_lookupShortURL` alongside the destination URL

### Merge Logic

```
For logging (tblActivityLog):
  → Request-time UTM params take priority over stored params
  → If request has utm_source=twitter and stored has utm_source=google,
    twitter is logged (request wins)

For destination forwarding:
  → Only stored UTM params are appended to the destination URL
  → Uses g2ml_appendUtmToDestination() which respects existing dest params
  → Controlled by redirect.forward_utm_params setting (default: on)
```

### Example Scenarios

**Scenario 1:** Short URL with stored UTM, no request UTM
- Short URL: `g2my.link/abc123` (stored: `utm_campaign=spring_sale`)
- Click: `g2my.link/abc123`
- Logged: `utmCampaign = spring_sale`
- Redirected to: `https://example.com?utm_campaign=spring_sale`

**Scenario 2:** Short URL with stored UTM AND request UTM
- Short URL: `g2my.link/abc123` (stored: `utm_campaign=spring_sale`)
- Click: `g2my.link/abc123?utm_source=twitter&utm_campaign=override`
- Logged: `utmSource = twitter`, `utmCampaign = override` (request wins)
- Redirected to: `https://example.com?utm_campaign=spring_sale` (stored forwarded)

**Scenario 3:** Request UTM only, no stored UTM
- Short URL: `g2my.link/abc123` (no stored UTM)
- Click: `g2my.link/abc123?utm_source=newsletter&fbclid=abc123`
- Logged: `utmSource = newsletter`, `logData.clickIds.fbclid = abc123`
- Redirected to: `https://example.com` (nothing forwarded)

## Privacy & DNT

Analytics respects user privacy preferences:

- **DNT/GPC headers:** When `analytics.respect_dnt` is enabled (default), non-critical activity logging is skipped for users with `DNT: 1` header
- **Critical actions always logged:** Security events (`login_failed`, `csrf_failure`, `rate_limited`, etc.) are logged regardless of DNT
- **Click counts:** Aggregate `clickCount` on `tblShortURLs` is updated even when DNT is set (not PII)
- **Cookie consent:** Integrates with the GDPR cookie consent system (Phase 6)

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `analytics.log_activity` | `1` | Master switch for activity logging |
| `analytics.respect_dnt` | `1` | Honour Do Not Track / Global Privacy Control headers |
| `analytics.capture_tracking_params` | `1` | Capture UTM params + click IDs on redirect |
| `redirect.forward_utm_params` | `1` | Append stored UTM params to destination URL |

## Database Schema

**Table:** `tblActivityLog` (schema: `web/_sql/schema/030_analytics.sql`)

**Key indexes for analytics queries:**

| Index | Column(s) | Purpose |
| --- | --- | --- |
| `IDX_log_shortcode` | `shortCode` | Filter clicks by short code |
| `IDX_log_org` | `orgHandle` | Filter by organisation |
| `IDX_log_created` | `createdAt` | Time-range queries |
| `IDX_log_utm_campaign` | `utmCampaign(191)` | Campaign analytics |
| `IDX_log_utm_source` | `utmSource(191)` | Source breakdown |
| `IDX_log_utm_medium` | `utmMedium(191)` | Medium breakdown |
| `IDX_log_country` | `countryCode` | Geographic analytics |
| `IDX_log_domain` | `requestDomain` | Domain-level analytics |

**Migration:** `web/_sql/migrations/009_add_utm_to_activity_log.sql` — adds UTM columns + indexes to existing `tblActivityLog`.

## API Endpoints (Phase 7 — planned)

| Endpoint | Method | Description |
| --- | --- | --- |
| `/api/v1/analytics/{code}` | GET | Click analytics for a short code (with UTM filter params) |
| `/api/v1/analytics/export/{code}` | GET | Export analytics as CSV/XLSX |

See [[API Documentation|docs/API.md]] for full endpoint reference.

## Related Pages

- [[Redirect Engine]] — Component B architecture and request flow
- [[Compliance]] — DNT/GPC, cookie consent, data rights
