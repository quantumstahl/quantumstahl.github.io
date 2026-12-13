# QuantumStahl local review

Static HTML and CSS for Max’s native Apple apps. Preview from the website checkout on the external SSD.

```sh
cd /Volumes/Development/quantumstahl.github.io
git switch quantumstahl-apple-preview
python3 -m http.server 8765 --bind 127.0.0.1
```

Open [the local homepage](http://127.0.0.1:8765/). Stop the server with Ctrl+C. Serve from the repository root so root-relative links resolve. The site has no build step or runtime dependencies.

| Page | Preview path |
| --- | --- |
| Home | `/` |
| Apps | `/apps/` |
| About | `/about/` |
| Contact | `/contact/` |
| MaxPaint | `/maxpaint/` |
| MaxPaint3D | `/maxpaint3d/` |
| Native MaxPaint privacy | `/maxpaint/privacy.html` |
| Native MaxPaint support | `/maxpaint/support.html` |
| Archived web editor policy | `/paint/privacy.html` |

## Source and history

- `quantumstahl-apple-preview` starts from `59a30b3`, the starting tip of local `main` and locally recorded `origin/main`. That tree contained `index.html` and a tracked `.DS_Store`.
- `quantumstahl-legacy` points directly to `627dbb8`, the last full legacy snapshot in the starting history. The old JS projects are available on that branch. The preview restores the historical `CNAME` byte for byte and serves the original web editor policy text at its old URL with an archive label and a link to the native policy. The archive is omitted from the sitemap and marked `noindex`.
- No Pages workflow or deployment settings file was tracked at either baseline besides the historical `CNAME`. A `.nojekyll` marker allows static file serving on Pages. GitHub configuration, DNS, production URLs, and App Store Connect were outside this local review.
- MaxPaint evidence came from local revision `209ad41` and the read-only checkout. The main sources were `PrivacyPolicy.txt`, `PrivacyInfo.xcprivacy`, `MaxPaint-Info.plist`, `MaxPaint.xcodeproj/project.xcproj`, `TestFlight.md`, the document/session code, and the rendering, brush, texture, filter, and Pencil code. The locally available TestFlight notes describe a private iPhone/iPad beta with separate Mac distribution. The site describes the project’s device targets and directs testers to TestFlight for actual availability.
- MaxPaint3D evidence came from local revision `a7d7403`, including `ROADMAP.md`, `ContentView.swift`, the viewport renderer and picking code, and `SceneDocument.swift`. The roadmap informs the UV and painting copy. The native icon catalog contains no image files.
- `assets/maxpaint-icon.png` is the project’s 256px macOS icon export at approximately 51 KB. `assets/maxpaint3d-mark.svg` is a site illustration. The favicon, CSS illustrations, and 1200×630 social image are local assets. The site includes no JavaScript, cookies, analytics, external fonts, or resource embeds.

## Release notes

Tentative internal target for **submitting MaxPaint 1.0** for App Review was around **December 19, 2026**. Confirm that target before sharing it publicly. App Store availability depends on review and the release decision. MaxPaint3D has no release date.

## Before publication

- A signed-out HTTPS check on December 13, 2026 returned HTTP 404 from GitHub Pages for both `quantumstahl.com` and `www.quantumstahl.com`, while `quantumstahl.github.io` returned HTTP 200. No GitHub Pages or DNS settings were changed. Verify the custom-domain binding and HTTPS in Pages before using live URLs; a committed CNAME alone does not establish that the domain is working.

- Confirm `quantumstahl@gmail.com` is still the correct monitored mailbox for public contact, privacy requests, and beta support. It appears in the previous site and the legacy policy. Confirm the configured TestFlight feedback address separately, and confirm how Max uses support messages and attachments, who has access, and any retention and deletion practices. Update the policy and support copy to reflect the actual process.
- Review the exact release archives and platform builds, including signed entitlements, bundled privacy manifests, SDKs, permissions, and any change to the app’s network or local data behavior. Confirm the privacy wording and App Privacy answers against those builds and update the reviewed date. Verify the supported OS versions and devices against the final builds and public listing. The website preview’s compatibility text comes from the inspected targets.
- Capture approved, genuine MaxPaint screenshots for Mac, iPhone, and iPad using sample artwork. No suitable verified screenshots were found in the app repositories. Put optimized images in `assets/screenshots/`, then replace the three pending slots in `maxpaint/index.html` with figures. Keep the existing slot IDs, add image dimensions and descriptive alt text, and keep the device captions. Check the images in both page appearances.
- Once the public App Store listing is live, open the exact listing from App Store Connect in a signed-out browser. Confirm it resolves to MaxPaint by the correct seller in the intended storefronts and check which platforms the listing offers. In `maxpaint/index.html`, replace the comment inside `#availability` with an anchor using the verified `https://apps.apple.com/` listing URL as its `href` and the text **View on the App Store**. Give the anchor `class="button"`, change **Get support** to `class="text-link"`, and update the TestFlight and availability copy on the product page and app cards to reflect the release. Keep private TestFlight invitations out of the site.
- Keep the native App Store privacy and support URLs at `https://quantumstahl.com/maxpaint/privacy.html` and `https://quantumstahl.com/maxpaint/support.html`. Check them on the live domain only after an authorized publication. Keep the site navigation and footer in sync across the eight native pages. Update each affected page’s title, description, canonical and social metadata when changing routes, then update `sitemap.xml` and retest links.

## Local verification

The loopback audit checked all nine HTML pages and 17 distinct local URLs, including assets, sitemap, robots, and the historical CNAME. It checked heading structure, landmarks, anchor targets, and unique page metadata. Text color pairs reached at least 6.41:1 in light mode and 7.96:1 in dark mode. Focus outlines reached at least 5.37:1 and 6.35:1, respectively.

A temporary macOS WKWebView harness passed 54 page loads across 1440px, 834px, and 390px viewports in light and dark mode. The pages showed no horizontal overflow, broken images, console messages, cookies, or observed third-party requests. Native Tab and Return moved focus through the homepage skip link to the main landmark. This was a local WebKit review at those viewport sizes. Physical mobile devices and the live site were outside the review.

Preview screenshots are in `/private/tmp/QuantumStahl-review/`, separate from the checkout. The site can be retested after edits with the same loopback server and a browser. Check both system appearances, narrow and wide layouts, the skip link and keyboard focus, and the Console and Network panels after a fresh load.
