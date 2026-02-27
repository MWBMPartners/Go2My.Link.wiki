# 🔀 Redirect Engine (Component B)

The redirect engine is the performance-critical core of Go2My.Link. Every short URL click passes through Component B at `g2my.link` (or a custom org short domain).

## Request Flow

```
1. Browser requests:  https://g2my.link/abc123?utm_source=twitter&fbclid=xyz
                                   │
2. .htaccess [QSA]:   index.php?code=abc123&utm_source=twitter&fbclid=xyz
                                   │
3. Bootstrap:         page_init.php → db_connect, settings, error handler, dnt
                                   │
4. Load functions:    domain_resolver.php, redirect_resolver.php
                                   │
5. Extract code:      $shortCode = $_GET['code'] → 'abc123'
                                   │
6. Determine domain:  $_SERVER['HTTP_HOST'] → 'g2my.link' (or custom org domain)
                                   │
7. Resolve:           sp_lookupShortURL($domain, $code)
                      → destination URL + status + orgHandle + stored UTM params
                                   │
8. UTM extraction:    g2ml_extractTrackingParams() → request UTM + click IDs
                                   │
9. UTM merge:         request UTM > stored UTM (for logging)
                      stored UTM → append to destination (for forwarding)
                                   │
10. Validate:         (optional) validateDestination() — HTTP HEAD check
                                   │
11. Log:              logActivity('redirect', 'success', 302, {utm...})
                                   │
12. Redirect:         header('Location: ...', true, 302); exit;
```

## Key Files

| File | Purpose |
| --- | --- |
| `web/G2My.Link/public_html/index.php` | Entry point — orchestrates the entire redirect flow |
| `web/G2My.Link/public_html/.htaccess` | URL rewriting: `/{code}` → `index.php?code={code}` with `[QSA]` |
| `web/G2My.Link/_functions/redirect_resolver.php` | `resolveShortCode()`, `validateDestination()`, `buildRedirectResponse()`, `g2ml_extractTrackingParams()`, `g2ml_appendUtmToDestination()` |
| `web/G2My.Link/_functions/domain_resolver.php` | Custom org domain resolution |
| `web/_functions/activity_logger.php` | `logActivity()` — writes to `tblActivityLog` with UTM data |
| `web/_sql/procedures/sp_lookupShortURL.sql` | Stored procedure — alias chain resolution, date validation, UTM retrieval |

## Short Code Resolution

The `sp_lookupShortURL` stored procedure handles:

1. **Domain → Organisation mapping** via `tblOrgShortDomains`
2. **Short code lookup** in `tblShortURLs` (scoped to org)
3. **Alias chain resolution** — follows `redirectAlias` up to 3 hops
4. **Date range validation** — `startDate` / `endDate` checks
5. **Active status** — `isActive` flag check
6. **UTM retrieval** — returns stored `utmSource`–`utmContent` from the short URL record
7. **Fallback URL** — returns org fallback URL if link not found/expired

### Status Values

| Status | HTTP Code | Meaning |
| --- | --- | --- |
| `success` | 302 | Link resolved — redirect to destination |
| `not_found` | 404 | Short code doesn't exist for this org |
| `inactive` | 410 | Link disabled by owner |
| `expired` | 410 | Link past its `endDate` |
| `not_yet_active` | 404 | Link before its `startDate` |
| `no_destination` | 404 | Link has no destination URL configured |
| `max_hops_exceeded` | 500 | Alias chain exceeded 3 hops |
| `error` | 500 | Database/SP failure |

## UTM Parameter Tracking

### How UTM Capture Works

When a user clicks `g2my.link/abc123?utm_source=twitter&utm_campaign=launch`:

1. **Extraction:** `g2ml_extractTrackingParams()` parses `$_GET` for 5 standard UTM params + 11 third-party click IDs
2. **Stored UTM:** `sp_lookupShortURL` returns UTM params configured on the short URL in `tblShortURLs`
3. **Merge for logging:** Request-time UTM params take priority over stored params — the merged result is written to `tblActivityLog` UTM columns
4. **Forward to destination:** Only stored UTM params (from `tblShortURLs`) are appended to the destination URL via `g2ml_appendUtmToDestination()` — respects existing params on the destination (won't duplicate)

### Standard UTM Parameters

| Query Param | Column (`tblActivityLog`) | Example |
| --- | --- | --- |
| `utm_source` | `utmSource` | `twitter`, `google`, `newsletter` |
| `utm_medium` | `utmMedium` | `cpc`, `social`, `email` |
| `utm_campaign` | `utmCampaign` | `spring_sale`, `product_launch` |
| `utm_term` | `utmTerm` | `url shortener` (paid search keyword) |
| `utm_content` | `utmContent` | `banner_v2` (A/B test variant) |

### Third-Party Click IDs

These are captured in the `logData` JSON column under the `clickIds` key:

| Parameter | Platform |
| --- | --- |
| `fbclid` | Facebook |
| `gclid` | Google Ads |
| `msclkid` | Microsoft Ads |
| `dclid` | DoubleClick |
| `ttclid` | TikTok |
| `li_fat_id` | LinkedIn |
| `twclid` | Twitter / X |
| `mc_cid` | Mailchimp Campaign ID |
| `mc_eid` | Mailchimp Email ID |
| `ref` | Generic referrer |
| `source` | Generic source |

### Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `redirect.forward_utm_params` | `1` (on) | Append stored UTM params to destination URL |
| `analytics.capture_tracking_params` | `1` (on) | Capture UTM + click IDs in activity log |
| `redirect.default_code` | `302` | HTTP status code for redirects |
| `redirect.validate_destination` | `0` (off) | HTTP HEAD check before redirect (adds latency) |
| `redirect.fallback_url` | `https://go2my.link` | Where to redirect when no short code provided |
| `analytics.log_activity` | `1` (on) | Master switch for activity logging |
| `analytics.respect_dnt` | `1` (on) | Respect Do Not Track header |

## Error Pages

Component B includes branded error pages:

| File | Used For |
| --- | --- |
| `404.php` | Link not found, no destination, max hops exceeded |
| `expired.php` | Link expired or not yet active |
| `validating.php` | Destination validation failed (countdown to fallback) |

## Performance Notes

- **Minimal overhead:** No template rendering, no session start, no header/footer includes
- **Single DB query:** `sp_lookupShortURL` handles all resolution logic in one stored procedure call
- **Fire-and-forget logging:** Activity logging failures don't break the redirect
- **Click count update:** Aggregate counter (not PII) runs even when DNT is set
- **Destination validation:** OFF by default — adds 100-500ms latency when enabled
