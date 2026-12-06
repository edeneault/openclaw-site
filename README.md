# openclaw-site

The public home page and privacy policy for `openclaw`, a private, single-user assistant. Google
requires both pages before an External OAuth app can be published to production. The app's code
and infrastructure live elsewhere, in a private repository.

- `index.html`: what openclaw is, what it does, and which Google data it reads.
- `privacy.html`: how that data is used, stored and protected, and how to revoke it.
- `terms.html`: the terms of service.

The site is static: plain HTML and inline CSS, with no JavaScript, cookies, trackers or external
resources.

It's served by GitHub Pages from the `main` branch, at the repository root:

- https://edeneault.github.io/openclaw-site/
- https://edeneault.github.io/openclaw-site/privacy.html
- https://edeneault.github.io/openclaw-site/terms.html

The home page must stay public and describe the app, with links to the privacy policy and terms:
Google's OAuth branding review rejects a home page that reads as being behind a sign-in. The app
name on the home page must match the App name on the Google Auth Platform Branding page.

For Google Search Console ownership, paste the `google-site-verification` meta tag that Search
Console gives you into `index.html` where the comment marks it, and keep it there: removing it can
undo the verification.

If the app's access or data handling changes, update `privacy.html` and its effective date first.
