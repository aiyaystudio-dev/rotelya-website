# Rotelya public website

Static, dependency-free website source for the public `rotelya-website`
repository. It contains only website pages and approved synthetic emulator
captures; it does not contain Flutter source, build artifacts, credentials or
publisher account data.

## Local checks

Open `index.html` directly or serve this folder with any static file server.
The site uses no analytics, ads, cookies, external fonts or third-party scripts.
The language selector is implemented locally in `app.js`; Arabic pages use
right-to-left layout.

## GitHub Pages and app-ads.txt

The project site URL will be
`https://<github-user>.github.io/rotelya-website/`. A file at
`/rotelya-website/app-ads.txt` is **not** at the root of the hostname.
Therefore the official `app-ads.txt` line must also be published at
`https://<github-user>.github.io/app-ads.txt` from the account's user-site
repository (`<github-user>.github.io`) or another user-controlled root host.
Inspect any existing root-site repository and preserve its existing
`app-ads.txt`; append the Rotelya line only after reviewing the file.

No custom domain, paid hosting, backend or tracking service is required.
