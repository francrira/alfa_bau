# alfa66bau.de: website for a Hamburg construction company

**Live:** https://alfa66bau.de

A bilingual (German/English) company website for ALFA66 Bau GmbH, a civil-engineering and landscaping firm in Hamburg.
I planned, built and deployed it, and I run it in production on a self-managed Linux server.

## Highlights

- **Static Next.js site:** Next.js 16 (App Router), React 19 and TypeScript, exported to plain HTML. German pages keep the original URLs, and a full English mirror is served under `/en/`.
- **Bilingual by design:** the language switch keeps the current page, query and anchor. Each language has its own metadata, canonical URLs, `hreflang` links and a generated sitemap.
- **Working contact form:** the browser form posts to a small PHP endpoint, which sends mail over Google Workspace SMTP. If sending fails, the user gets an email draft and the phone number, and the form still works without JavaScript.
- **Security hardening generated at build time:**
  - a Content-Security-Policy with hashed inline scripts and HSTS
  - blocked `.git` and `.env` paths, and no directory listings
  - 301 redirects from the old site's URLs
- **Automated browser tests:** 38 Playwright tests cover every route and internal link, mobile navigation, filters, form validation, both languages, legal pages, search and social metadata, security headers, and layouts at 320–1440 px.
- **Privacy and accessibility:** fonts are self-hosted, there are no third-party trackers or embedded maps, and images are responsive WebP. The site has a skip link and visible keyboard focus, respects reduced-motion settings, and keeps its content readable without JavaScript.

## Architecture

```
 Next.js (TypeScript)  --npm run build-->  out/  (static HTML/CSS/JS + generated .htaccess)
                                              |
                    on the server: git pull, build, rsync to the docroot
                                              v
                 Google Compute Engine VM: Debian, Apache 2.4 (mod_rewrite, mod_headers)
                                              |
                         /api/contact.php  -->  Google Workspace SMTP (TLS, App Password)
```

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, CSS |
| Backend | PHP 7.4 contact endpoint, SMTP |
| Infrastructure | Google Cloud VM, Debian, Apache 2.4, HTTPS |
| Quality | Playwright end-to-end tests, `tsc` type checks, npm audit |

## Problems I solved along the way

- **Silent deploy failures.** Early deploys "succeeded" but the live site didn't change. The files were going to a different folder than Apache's DocumentRoot. I traced the real docroot and fixed the deploy command. I now verify the live site after every deploy.
- **SMTP errors.** The contact form failed without telling anyone why. I added logging that names the exact SMTP step that fails, and fixed App Password handling: Google displays the password with spaces that are not part of it.
- **Dependency security.** I upgraded Next.js to clear the `npm audit` advisories, then confirmed nothing broke with the type checks and the full browser test suite.
- **End-of-life OS.** The server's Debian security repositories had moved to the archive. I repointed the package sources so security updates install again.

## Run locally

```sh
npm ci
npm run dev          # http://localhost:3000
npm run build        # static export to out/
npm run test:e2e     # Playwright browser tests against out/
```

Requires Node.js 24 LTS (or 22).

## More documentation

- [Development notes](docs/DEVELOPMENT.md): project structure, i18n, photos, interactions
- [Deployment guide](deployment/README.md): Apache requirements, security policy, contact-form setup
