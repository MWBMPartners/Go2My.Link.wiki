# 🎨 Branding

## Logo Integration

All components use a `<picture>` element for SVG logos with PNG fallback:

```html
<picture>
    <source srcset="https://go2my.link/img/logo.svg" type="image/svg+xml">
    <img src="https://go2my.link/img/logo.png" alt="Go2My.Link" height="36" width="auto" loading="eager">
</picture>
```

**Sizes used:**

| Location | Height | Loading |
| --- | --- | --- |
| Navbar (`nav.php`) | 36px | `eager` |
| Footer (`footer.php`) | 32px | `lazy` |
| Landing pages | 120–300px | `eager` |

## Logo File Locations

Each component has web-accessible logos in its `public_html/img/` directory:

| Component | Path |
| --- | --- |
| A (Main Website) | `web/Go2My.Link/public_html/img/logo.svg` + `logo.png` |
| A (Admin Dashboard) | `web/Go2My.Link/_admin/public_html/img/logo.svg` + `logo.png` |
| B (Redirect Engine) | `web/G2My.Link/public_html/img/logo.svg` + `logo.png` |
| C (LinksPage) | `web/Lnks.page/public_html/img/logo.svg` + `logo.png` |

Shared includes (`nav.php`, `footer.php`) use **absolute URLs** (`https://go2my.link/img/...`) for cross-domain consistency.

## BrandKit

Source assets are in `web/assets/BrandKit/` (not web-accessible). Contents:

- **Logos:** SVG (editable layers, embedded, vector fallback) + PNG (original, dark boost)
- **App icons:** 16px–1024px standard + maskable variants
- **Favicon:** ICO + PNG (32px)
- **PWA icons:** 72px–512px + maskable 512px + reference manifest.json
- **Social:** OG preview image (1200x630)
- **Documentation:** BRAND_GUIDELINES.md, BRAND_LICENSE.md, EDITING_GUIDE.md, FONT_INFO.md, PRESS_KIT.md
- **Preview:** HTML index page for browsing all assets

## Landing Pages ("Coming Soon")

Each component has a standalone `public_html_landing/index.php` shown before launch. When ready, the domain's document root is switched from `public_html_landing/` to `public_html/`.

**Features:**

- SVG + PNG logo via `<picture>` element
- Auto-refresh every 15 minutes (`<meta http-equiv="refresh" content="900">`)
- Countdown ring: 28px SVG circle, `requestAnimationFrame` animation, hidden on mobile
- Dark mode via `@media (prefers-color-scheme: dark)`
- Footer pinned to bottom, main content vertically centred
- Skip-to-content link, semantic landmarks, `aria-hidden` on decorative elements
- `prefers-reduced-motion: reduce` support

**Brand colours per component:**

| Component | Accent Colour |
| --- | --- |
| A (Go2My.Link) | `--brand-blue` (#1E88E5) |
| B (G2My.Link) | `--brand-blue` (#1E88E5) |
| C (Lnks.page) | `--brand-green` (#43A047) |

## Dynamic Favicon

`header.php` dynamically detects `favicon.png` via `file_exists()` on `DOCUMENT_ROOT` and conditionally adds a PNG favicon `<link>` alongside the standard ICO favicon.
