# CloudFlare Error Pages

Anthropic/Claude-style error page templates for [CloudFlare Custom Pages](https://developers.cloudflare.com/support/more-dashboard-apps/cloudflare-custom-pages/).

## Page Types

| Type | Code | Description |
|------|------|-------------|
| WAF Block | 403 | Visitors blocked by a Web Application Firewall rule |
| IP / Country Block | 403 | Visitors from a blocked IP address or country |
| IP / Country Challenge | 403 | Visitors from specific IPs or countries shown a challenge |
| 500 Class Errors | 500 | Web server unable to process the request |
| 1000 Class Errors | 1000 | Domain config, security, or origin settings prevent request completion |
| Interactive Challenge | 403 | Visitors shown an interactive challenge |
| Managed Challenge | 403 | Visitors shown varying challenges based on request and security settings |
| Non-Interactive Challenge | 403 | Browser completes a non-interactive challenge |
| Rate Limit Block | 429 | Visitors blocked by a rate limiting rule |

## Preview

| Page | Heading | File |
|------|---------|------|
| WAF Block | Access held at the edge. | [waf-block.html](waf-block.html) |
| IP / Country Block | Access restricted by location. | [ip-country-block.html](ip-country-block.html) |
| IP / Country Challenge | Verification required. | [ip-country-challenge.html](ip-country-challenge.html) |
| 500 Class Errors | Origin link unavailable. | [500-errors.html](500-errors.html) |
| 1000 Class Errors | Configuration prevents delivery. | [1000-errors.html](1000-errors.html) |
| Interactive Challenge | Please verify you are human. | [interactive-challenge.html](interactive-challenge.html) |
| Managed Challenge | Browser check in progress. | [managed-challenge.html](managed-challenge.html) |
| Non-Interactive Challenge | Silent verification underway. | [non-interactive-challenge.html](non-interactive-challenge.html) |
| Rate Limit Block | Too many requests. | [rate-limit-block.html](rate-limit-block.html) |

## Features

- **Anthropic / Claude aesthetic** — warm cream background (`#faf8f4`), Georgia serif typeface, amber accents, subtle ruled-paper texture
- Light / dark mode via `prefers-color-scheme`
- Responsive layout, mobile-friendly
- Brand-free — generic template, drop-in ready
- Diagnostic sidebar with CloudFlare placeholders: `::RAY_ID::`, `::CLIENT_IP::`, `::GEO::`, `::CAPTCHA_BOX::`, `::IM_UNDER_ATTACK_BOX::`, `::CLOUDFLARE_ERROR_500S_BOX::`, `::CLOUDFLARE_ERROR_1000S_BOX::`

## Usage

1. Go to CloudFlare dashboard → **Custom Pages**
2. Select the matching error page type
3. Upload the corresponding `.html` file
4. CloudFlare replaces tokens at the edge with real values
