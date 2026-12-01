# Remma support website

Published to GitHub Pages on December 1, 2026 from [hakanoo/remma-website](https://github.com/hakanoo/remma-website). Both pages are verified live at the custom HTTPS addresses below. The CNAME resolves to GitHub Pages, the certificate is usable, and HTTPS enforcement is enabled. The email address remains pending mail setup.

| Purpose | Address |
| --- | --- |
| Support | `https://remma.hakanonder.dev/` |
| Privacy policy | `https://remma.hakanonder.dev/privacy/` |
| Support email | `remma@hakanonder.dev` |

Buildless HTML/CSS with Remma's existing app icon. No JavaScript, analytics, cookies, external fonts, forms, or package installation. Upload only `dist/` as the Pages artifact. The privacy policy describes the inspected local source, including optional CloudKit sharing and StoreKit support purchases; recheck it if app behavior or providers change.

## Publish on GitHub

The separate public repository [hakanoo/remma-website](https://github.com/hakanoo/remma-website) contains the contents of this `website/` directory at its root. The Remma application repository remains private. The workflow is at `.github/workflows/pages.yml` in that standalone repository, with `dist/` alongside it. Commits to `dist/` on `main` deploy automatically.

Completed: repository creation, source upload, GitHub Actions Pages publishing, successful deployment, custom domain and CNAME setup, HTTPS enforcement, public support/privacy page checks, and the custom 404. Email setup and device checks remain. The list below documents the full hosting setup for reference.

1. Create the website repository and upload this directory's contents, including the hidden `.github/` directory and `dist/.nojekyll`, on `main`.
2. In repository Settings → Pages, select **GitHub Actions** as the publishing source.
3. Set **Custom domain** to `remma.hakanonder.dev` and save it. With an Actions deployment, the `CNAME` file alone does not configure this setting.
4. In the GitHub account's Pages settings, verify `hakanonder.dev` using GitHub's generated TXT challenge when available. Copy the exact generated value; do not invent a token.
5. Add the DNS record below in Spaceship. Recheck the authoritative provider if nameservers have changed.
6. Run the publishing workflow. Wait for a successful deployment, DNS validation, and certificate provisioning, then enable **Enforce HTTPS** in Pages settings.
7. Check both public URLs while signed out, check cross-page navigation and email links, and test an unknown path for the 404 page. Do not use the URLs in an App Store submission before these checks pass.

GitHub's current [static-site starter](https://github.com/actions/starter-workflows/blob/main/pages/static.yml), [publishing-source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), and [custom-domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) describe this setup. GitHub Pages hosts websites; it does not provide an email inbox.

## DNS

Public Google DNS lookup on December 1, 2026 found `launch1.spaceship.net` and `launch2.spaceship.net` as the nameservers for `hakanonder.dev`. It returned no MX records for that domain and no CNAME for `remma.hakanonder.dev` at that time.

The CNAME below was subsequently added in Spaceship with a 30-minute TTL and confirmed through public Google DNS. No nameservers or unrelated records were changed.

In Spaceship's DNS manager for `hakanonder.dev`, add:

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| CNAME | `remma` | `hakanoo.github.io` | Automatic/default |

Set GitHub's custom-domain setting before pointing DNS to it. The CNAME target is the account domain, without a repository path or `https://`. Preserve unrelated apex, nameserver, and mail records. Do not add wildcard records or redirect the subdomain to the domain's parked root.

## Email setup

Incoming mail and replies from `remma@hakanonder.dev` are pending mail-provider setup. No mailbox, forwarding rule, or test message has been created or sent. Receiving-inbox details are recorded only in the local release notes. A Spaceship forwarding rule was inspected but not saved, because incoming-only forwarding would not provide the requested sending identity.

Next: sign in to the mail administrator account and configure the new domain/address using the existing account structure. Prefer an alias on an existing inbox, without creating another paid user. Verify the domain, activate mail with the provider's exact DNS records, configure SPF/DKIM, and add the sending identity. Authentication and account structure still need verification. Google's [domain guidance](https://knowledge.workspace.google.com/admin/domains/add-a-user-alias-domain-or-secondary-domain) and [alias guidance](https://knowledge.workspace.google.com/admin/users/add-or-delete-an-alternate-email-address-email-alias) describe the available options. The alternatives below are retained for reference.

- For incoming forwarding, use Spaceship's domain email-forwarding feature to route the exact `remma` address to the chosen inbox. Verify any destination challenge and let the provider configure its required mail records. Spaceship documents free domain forwarding in its [domain-management guide](https://www.spaceship.com/blog/dd-domain-name-portfolio-management/).
- To send replies from `remma@hakanonder.dev`, configure an authenticated mailbox or a supported sending alias with the chosen mail provider. Forwarding alone does not configure outbound sending. If reusing Google Workspace from Pausi, confirm the existing plan and domain/alias configuration first; do not copy Pausi's MX record without configuring the new domain in the mail service.
- If using Spacemail, follow [Spaceship's mailbox setup instructions](https://www.spaceship.com/knowledgebase/setup-spacemail-email/). Do not purchase a plan or accept new service terms without the owner's decision.
- Use the mail provider's exact MX, SPF, and DKIM values. Keep a single valid SPF policy, and configure DMARC after confirming sending authentication. Do not guess provider-specific records.
- After setup, test delivery from an external sender to `remma@hakanonder.dev`, check Inbox and spam, and test an outbound reply if sending is configured. This task has not authorized sending test emails, so the owner should send these or explicitly authorize them.

Pausi's public MX lookup returned `smtp.google.com` on December 1, 2026. Its local `website/.openai/hosting.json` identifies a Sites project, and that website checkout has no Git remote. These observations do not establish that Pausi is hosted on GitHub Pages; Remma's GitHub setup is prepared independently as requested.

## App configuration after activation

Once the website and mailbox are verified, set these existing keys in `App/Info.plist`:

```xml
<key>RemmaSupportURL</key>
<string>https://remma.hakanonder.dev/</string>
<key>RemmaSupportEmail</key>
<string>remma@hakanonder.dev</string>
<key>RemmaPrivacyPolicyURL</key>
<string>https://remma.hakanonder.dev/privacy/</string>
```

The support and privacy URL keys are now configured in `App/Info.plist`. The email key remains empty until mail activation. Run the release preflight, relevant tests, and app build after configuration changes, and check Help/Privacy links on a device. A fresh release archive is required after changing bundled configuration.

## Local preview and checks

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory website/dist
```

Open `http://127.0.0.1:8765/` and `/privacy/`. If working from the standalone website repository, use `--directory dist` instead.

Verified during preparation:

- Local HTML links, assets, fragment targets, one primary heading per page, and the intended CNAME value passed a parser check.
- Inspected rendered support screenshots at 1280px and 320px widths. Both had no horizontal overflow. Opened the notification FAQ and verified expanded content in the accessibility tree.
- Followed the navigation to the privacy page and inspected its 320px layout; no horizontal overflow.
- Reviewed CSS for readable body type, at least 44px primary navigation/contact targets, visible keyboard focus, native disclosure controls, and light/dark color tokens.
- GitHub Pages deployment [46644657134](https://github.com/hakanoo/remma-website/actions/runs/46644657134) succeeded. Opened the public support page and followed its navigation to the public privacy page before configuring the custom domain.
- After DNS activation, opened both custom-domain pages in the browser. Separate HTTP checks returned 200 for support and privacy, 404 with the custom error page for an unknown path, and an HTTPS redirect from HTTP. GitHub confirmed a usable certificate and HTTPS enforcement was enabled.

UX review: direct contact and native questions are easy to discover; text reflows at the inspected widths. No blocking layout issue was found. Dark appearance, browser text enlargement, full VoiceOver use, and email delivery have not been verified. App changes only populate the existing support/privacy links; the contact-email link remains hidden pending activation.
