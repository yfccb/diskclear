# DiskClear pre-release website

Static site for DiskClear (English + Simplified Chinese): product overview, Privacy Policy, and Support.
No build step, no JavaScript, no cookies, no analytics, no external fonts or CDNs.

## Deploy on GitHub Pages (minimal cost, no custom domain)

1. Create a **public** GitHub repository named **diskclear** under the yfccb account.
2. Push the contents of this folder to the repository's default branch (main):
   git init -b main
   git add .
   git commit -m "DiskClear pre-release website"
   git remote add origin https://github.com/yfccb/diskclear.git
   git push -u origin main
3. Repository Settings → Pages → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
4. After the Pages build finishes, the site is at:
   - Website: https://yfccb.github.io/diskclear/
   - Privacy Policy (Store field): https://yfccb.github.io/diskclear/privacy.html
   - Support (Store field): https://yfccb.github.io/diskclear/support.html
5. Support is handled through GitHub Issues: https://github.com/yfccb/diskclear/issues (enabled by default).

The included .nojekyll file makes GitHub Pages serve the files as plain static content.

## Important notes

- This repository is **website-only**. The DiskClear application source stays private; pushing this site does not open-source the app. (Open-core plan: core engine/CLI/rules/tests later under MIT, app/UI/Pro private.)
- The site currently names the developer as **Shawn Cheng** in the footer/privacy policy and uses **GitHub Issues** as the privacy/support contact. Replace both if a different public name or a dedicated support/privacy email is preferred.
- No waitlist form exists yet. When one is added, update the Privacy Policy before collecting emails.
- Do not add analytics, trackers, external fonts or ad pixels if the "no cookies/no analytics" claim in the Privacy Policy is to remain true.
- The Store URLs above can be entered in Partner Center now: Privacy policy URL, Website, Support contact info. If a custom domain is added later, add a CNAME and update the Store URLs.
- Pre-release status is stated on the home page. The **unsigned developer build** is available from GitHub Releases (tag v0.1.0-dev); the Microsoft Store link is added only when the signed Store release is live. Do not describe the GitHub developer build as signed or as the Store release.

## Download / release

- Developer build (unsigned): https://github.com/yfccb/diskclear/releases/tag/v0.1.0-dev
- Assets: DiskClear-0.1.0-x64.exe, DiskClear-0.1.0-portable.exe, SHA256SUMS-dev.txt
- Policy: Microsoft Store version will be signed by Microsoft (free re-sign); GitHub/website direct builds are labeled **unsigned developer builds** until an OV certificate is funded. Keep SmartScreen/Unknown publisher warnings and SHA-256 checksums visible.
- The home page Download section links to the developer build and shows a warning; update it with the Store button when the Store listing is live.

## Pages

- index.html — English landing page
- privacy.html — English Privacy Policy (effective 24 Dec 2026)
- support.html — English support page
- zh/index.html — Chinese landing page
- zh/privacy.html — Chinese Privacy Policy
- zh/support.html — Chinese support page
- assets/ — local icon, screenshots, CSS
- .nojekyll
