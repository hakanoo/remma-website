# Remma support website

Published on December 1, 2026 from [hakanoo/remma-website](https://github.com/hakanoo/remma-website). The support website and email address are active.

| Purpose | Address |
| --- | --- |
| Support | https://remma.hakanonder.dev/ |
| Privacy policy | https://remma.hakanonder.dev/privacy/ |
| Support email | `remma@hakanonder.dev` |

## Hosting and maintenance

Buildless HTML/CSS with Remma’s existing app icon. No JavaScript, analytics, cookies, external fonts, forms, or package installation. The separate public website repository contains this directory’s contents at its root; the application repository remains private.

GitHub Pages uses `.github/workflows/pages.yml` to deploy `dist/` on changes to `main`. The custom domain is saved in repository Settings → Pages and HTTPS enforcement is enabled. With Actions publishing, `dist/CNAME` alone does not configure the custom domain. The privacy policy describes the inspected app code; review it when app behavior or providers change.

Update `dist/sitemap.xml` when a canonical page is added or removed. Keep the source links in `dist/llms.txt` and the app facts in the homepage’s `MobileApplication` structured data current with the visible pages. The sitemap is advertised in `robots.txt`, which allows public crawling, including ChatGPT search.

## DNS and email

Spaceship manages DNS through `launch1.spaceship.net` and `launch2.spaceship.net`. Website and email records were added without changing nameservers or unrelated records.

| Type | Host | Value |
| --- | --- | --- |
| CNAME | `remma` | `hakanoo.github.io` |
| MX | `@` | Priority 1, `smtp.google.com` |
| TXT | `@` | `v=spf1 include:_spf.google.com ~all` |
| TXT | `google._domainkey` | Google-generated 2048-bit public DKIM key |
| TXT | `_dmarc` | `v=DMARC1; p=none` |

The Google domain-verification TXT record is also retained. Do not regenerate the DKIM key or replace existing records unless changing the mail configuration intentionally.

The domain is verified and Gmail is active in Google Workspace. Remma uses an alias on an existing mailbox; no additional paid user was created. The receiving inbox is documented only in local release notes. Gmail’s sender identity is **Remma Support <remma@hakanonder.dev>**, with the same Reply-To address. Replies use the address the incoming message was sent to; the existing default sender is preserved. For a new message, select Remma Support in Gmail’s From menu.

Incoming mail and an outgoing reply were tested with explicit owner authorization. Both reached the intended inboxes. The received reply passed SPF and DKIM, with DKIM signed by `hakanonder.dev`. The test preceded DMARC setup and showed no passing DMARC result. The initial non-rejecting DMARC record was then added and confirmed through public DNS; no further test message was sent. Review authentication before moving to a quarantine or rejection policy. See Google’s [alias guidance](https://knowledge.workspace.google.com/admin/users/add-or-delete-an-alternate-email-address-email-alias) and [DMARC rollout guidance](https://knowledge.workspace.google.com/admin/security/set-up-dmarc).

## App configuration

All three existing keys in `App/Info.plist` are configured:

```xml
<key>RemmaSupportURL</key>
<string>https://remma.hakanonder.dev/</string>
<key>RemmaSupportEmail</key>
<string>remma@hakanonder.dev</string>
<key>RemmaPrivacyPolicyURL</key>
<string>https://remma.hakanonder.dev/privacy/</string>
```

Create a fresh release archive to include this configuration. The earlier production-preparation archive predates these values. Device navigation and the remaining physical-device, CloudKit, commerce, store and beta release gates are separate.

## Verification

- HTML references, assets, fragment targets, unique IDs and primary headings passed local checks.
- Inspected support screenshots at 1280px and 320px widths, with no horizontal overflow. Opened the notification FAQ and checked its expanded accessibility state.
- Followed navigation to the privacy page and inspected its 320px layout. Readable text, native disclosures, visible keyboard focus and at least 44px primary navigation/contact targets are retained.
- Both custom-domain pages returned HTTP 200 over HTTPS; an unknown path returned the custom 404; HTTP redirected to HTTPS.
- Public DNS confirmed the website CNAME, Google MX, SPF, DKIM and initial DMARC records. Incoming mail and an outgoing reply passed the delivery checks described above.
- All 369 Swift domain tests passed. The unsigned Debug simulator app build succeeded with Xcode 27.2 after the final email configuration. Release preflight reported zero local configuration blockers.

UX review: contact and common questions are easy to find, and text reflows at the inspected widths. No blocking website layout issue was found. Dark appearance, browser text enlargement, full VoiceOver use and in-app device navigation have not been visually verified. No unrelated app UI or scheduling behavior was changed.

## Local preview

From the application checkout:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory website/dist
```

Use `--directory dist` from the standalone website repository. Open `http://127.0.0.1:8765/` and `/privacy/`.
