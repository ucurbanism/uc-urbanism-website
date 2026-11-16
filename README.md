<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/assets/urbanism-club-logo-inverted.png">
  <img src="src/assets/urbanism-club-logo.png" alt="Urbanism Club" width="440">
</picture>

### The website of the Urbanism Club at the University of Cincinnati

[![Live site](https://img.shields.io/badge/live-uc--urbanism.netlify.app-007ea3?style=flat-square)](https://uc-urbanism.netlify.app)
[![Built with Astro](https://img.shields.io/badge/built%20with-Astro%205-007ea3?style=flat-square&logo=astro&logoColor=white)](https://astro.build)
[![Edited with Decap CMS](https://img.shields.io/badge/edited%20with-Decap%20CMS-007ea3?style=flat-square)](https://decapcms.org)
[![Code license: MIT](https://img.shields.io/badge/code-MIT-007ea3?style=flat-square)](LICENSE)

**[Visit the site](https://uc-urbanism.netlify.app)** · [Edit content](#editing-the-site-no-coding-needed) · [Run it locally](#run-it-locally) · [Take over the site](#taking-over-the-site) · [Hosting](#hosting) · [Changelog](CHANGELOG.md)

</div>

---

The Urbanism Club is a Registered Student Organization at the University of Cincinnati. This is its website: a small,
fast, static site that board members edit in the browser, with no coding and no server to look after.

- **Editable by anyone on the board.** Every heading, paragraph, link, photo and embed is a form field in the CMS.
- **Nothing to maintain.** Static pages, free hosting, no database, no secrets in the repository.
- **Not tied to one host.** It runs on Netlify today and on any static host tomorrow: see [Hosting](#hosting).
- **Built to be handed on.** Board turnover is expected; [Taking over the site](#taking-over-the-site) lists
  exactly who needs which access.

The text, photos and embeds came from the club's two earlier sites
([Canva](https://uc-urbanism.my.canva.site/), [Geocities](https://geocities.ws/uc_urbanism/)).

## Pages

| Address | What's there |
| --- | --- |
| [`/`](https://uc-urbanism.netlify.app/) | About Us: who we are, what urbanism is, goals, affiliates, leadership team |
| [`/connect/`](https://uc-urbanism.netlify.app/connect/) | QR codes, the mailing list (`#join`), events calendar (`#events`), Instagram, where we meet |
| [`/resources/`](https://uc-urbanism.netlify.app/resources/) | Proposals, Projects, and Plans |
| `404` | A branded "page not found" page |

Old `/events` and `/join` links forward to the matching section of Connect on every host (see [Redirects](#redirects)).

## Editing the site (no coding needed)

Go to **[uc-urbanism.netlify.app/admin](https://uc-urbanism.netlify.app/admin/)**, sign in with GitHub, edit, and
press **Publish**. The live site updates in about a minute.

| CMS section | What it edits | Files |
| --- | --- | --- |
| Site settings | Social and join links, QR codes, Analytics ID, Search Console token | `src/content/settings/site.yml` |
| Pages | Every heading, paragraph and embed address, page by page | `src/content/pages/*.yml` |
| Leadership | The Leadership Team (one entry per person, in order) | `src/content/leadership/*.yml` |
| Affiliate organizations | Logos and links in the Affiliates row | `src/content/affiliates/*.yml` |

You need a GitHub account with **Write** access to this repository; ask the current site owner to add you.

## Run it locally

Needs [Node.js](https://nodejs.org) 22 or newer.

```bash
npm install
```

```bash
npm run dev
```

The site is at http://localhost:4321. To use the CMS against your local files, run this in a second terminal and
open http://localhost:4321/admin/index.html:

```bash
npm run cms
```

Before pushing, both of these must pass:

```bash
npm run build
```

```bash
npm test
```

`npm test` checks that the club's text, embeds and links are still on the right pages, that internal links are
well-formed, that the old addresses forward, and that the host files and the site address are in place.

> [!WARNING]
> Pushing to `main` deploys to the live site. There is no staging step.

### Where things are

```
src/content/        everything editable (YAML, plus photos and logos)
src/pages/          page templates (plus robots.txt.ts)
src/layouts/        shared layout: nav, SEO tags, footer, night theme
src/styles/         the one stylesheet
src/assets/         photos and backgrounds (optimized at build time)
public/admin/       Decap CMS
public/media/       QR code SVGs
public/_headers     headers for Netlify and Cloudflare
public/_redirects   old-address 301s for Netlify and Cloudflare
vercel.json         the same headers and redirects for Vercel
.github/workflows/  GitHub Pages deploy (run by hand)
scripts/            the content check behind `npm test`
```

[HANDOFF.md](HANDOFF.md) has the full maintainer notes: why things are the way they are, known issues, and what is
waiting on the board.

## Taking over the site

The site depends on a handful of accounts. Each should belong to **the club, not one person**, or have at least two
owners, so nothing is lost when someone graduates.

### Who needs what

| Role | Who | GitHub (this repo) | Netlify | Everything else |
| --- | --- | --- | --- | --- |
| **Editor** | Board members who update content | **Write** | none | none |
| **Maintainer** | Whoever changes code or design | **Write** (or Maintain) | optional: team member, to read deploy logs | none |
| **Owner** | President plus one other officer | **Admin** | **Owner** of the team that holds the site | Owner of everything in the table below |

Give people the lowest row that covers what they do. Editors never need Netlify.

### What the owner holds

| Thing | Where | What happens if it's lost |
| --- | --- | --- |
| This repository | GitHub | Nobody can edit or deploy |
| The Netlify site `uc-urbanism` (or whichever host serves the site) | [app.netlify.com](https://app.netlify.com) | The site stays up but can't be changed or moved |
| The GitHub OAuth App for CMS sign-in | GitHub → Settings → Developer settings; its secret is stored in the login service (a Cloudflare Worker, or Netlify) | Nobody can sign in at `/admin` |
| Google Analytics property | [analytics.google.com](https://analytics.google.com) | Visitor statistics are lost |
| The two Google Calendars on Connect | Google Calendar | The events calendar goes stale |
| The mailing-list Google Form and its Sheet | Google Forms | Signups are lost |
| The Adobe Fonts kit (the Gibson typeface) | [fonts.adobe.com](https://fonts.adobe.com) | Headings fall back to a system font |
| Instagram, GroupMe, LinkedIn, GetInvolvedUC | Each service | The links and QR codes point nowhere |

### Handover checklist

- [ ] Add the incoming owner as **Admin** on the repository and as **Owner** on the Netlify team. Do this before
      the outgoing owner leaves.
- [ ] Give the incoming owner access to each item in the table above. Shared club accounts are best.
- [ ] Add new board members as **Write** collaborators; remove people who have left.
- [ ] If the repository moves to a new account or organization (*Settings → Transfer*), update `repo:` in
      [`public/admin/config.yml`](public/admin/config.yml), re-link the repository in Netlify, and move or recreate
      the OAuth App.
- [ ] If the site's address changes or it moves to another host, follow [Moving hosts](#moving-hosts).

> [!NOTE]
> Don't add a branch-protection rule that requires pull requests on `main`: the CMS saves by committing straight
> to `main`, and that rule would lock every editor out.

### First-time setup of CMS sign-in

Done once by an owner. Until it is done, nobody can sign in at `/admin` on the live site.

The CMS logs editors in with GitHub, so each editor needs a GitHub account with **write access to
this repository**. GitHub sign-in needs a small login service that holds the OAuth secret. Set up one of these, once,
as a repo/site admin:

#### Any host (recommended)

 [sveltia-cms-auth](https://github.com/sveltia/sveltia-cms-auth) is a free Cloudflare
Worker that works with Decap CMS and doesn't care where the site is hosted, so it survives a move.

1. Deploy it with the *Deploy to Cloudflare* button on its page (free Cloudflare account) and note its address,
   e.g. `https://sveltia-cms-auth.<account>.workers.dev`.
2. GitHub → Settings → Developer settings → OAuth Apps → *New OAuth App*. Homepage: the site's address.
   **Authorization callback URL:** `<worker address>/callback`. Copy the Client ID and generate a Client Secret.
3. In the Worker's settings, add `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` (as a secret) and `ALLOWED_DOMAINS`
   (the site's hostname, e.g. `uc-urbanism.netlify.app`; add the new one when the site moves).
4. In `public/admin/config.yml`, uncomment `base_url` under `backend`, set it to the Worker's address, and commit.

#### Netlify only

 Leave `base_url` unset and use Netlify's built-in login. It stops working if the site leaves Netlify.

1. GitHub → Settings → Developer settings → OAuth Apps → *New OAuth App*.
   Homepage: `https://uc-urbanism.netlify.app`. **Authorization callback URL:** `https://api.netlify.com/auth/done`.
   Copy the Client ID and generate a Client Secret.
2. Netlify → this site → *Site configuration → Access & security → OAuth → Install provider → GitHub*,
   paste the Client ID and Secret.

Either way, add each editor as a collaborator with Write access. They can then sign in at `/admin`. The Client
Secret is never stored in this repository.

## Mailing list

The site collects no email addresses itself. The "Join the mailing list" button on Connect opens a **club-owned
Google Form**, and responses collect in that form's Google Sheet. To set it up:

1. Create a Google Form from a shared club account with one required *Short answer* question, "Email", using
   *Response validation → Text → Email address*.
2. *Responses → Link to Sheets*, so signups land in a spreadsheet the board can share.
3. *Send → link icon → Shorten URL*, and copy the `https://forms.gle/…` link.
4. Paste it into **CMS → Pages → Connect → Join section: Google Form link**.

While that field is blank, the section says the list is coming and shows the GroupMe button instead. If the form is
made under a uc.edu account, decide on purpose whether *Restrict to users in University of Cincinnati* stays on: it
blocks alumni and community members.

## Search engines

`robots.txt` and `sitemap-index.xml` are generated automatically from the site address (`SITE_URL`, see
[Hosting](#hosting)). To verify the site in Google Search Console,
choose the *HTML tag* method and paste the token into **CMS → Site settings → Google Search Console verification
token**.

## Hosting

`npm run build` writes a plain static site to `dist/`, and any static host can serve it. The one requirement is that
the site sits at the root of its address (`https://example.org/`, not `https://example.org/club/`).

| Setting | Value |
| --- | --- |
| Build command | `npm run build` |
| Output folder | `dist` |
| Node version | 22 or newer (`.node-version`; Vercel reads `engines` in `package.json`) |
| `SITE_URL` (environment variable) | The site's public address, e.g. `https://ucurbanism.org`. Used for canonical links, share cards, the sitemap and `robots.txt`. Unset, it is `https://uc-urbanism.netlify.app` (set in `astro.config.mjs`). |

| | Netlify | Cloudflare Pages | Vercel | GitHub Pages | Any other static host |
| --- | --- | --- | --- | --- | --- |
| Settings it reads | `public/_headers`, `public/_redirects` | the same two files | `vercel.json` | `.github/workflows/github-pages.yml` | none |
| Security and cache headers | yes | yes | yes | not possible | set them on the server if you can |
| Old `/events`, `/join` links | forward page (see Redirects) | real 301 | real 301 | forward page | forward page |
| 404 page | automatic | automatic | automatic | automatic | point the server's "not found" page at `/404.html` |

Netlify and Cloudflare were checked on 2026-10-28 (a Netlify draft deploy and Cloudflare's local emulator,
`npx wrangler pages dev dist`). The Vercel and GitHub Pages settings haven't been run yet.

### Setting up each host

- **Netlify** (current): nothing to do. Its dashboard holds the build command and output folder.
- **Cloudflare Pages**: create a Pages project connected to this GitHub repo, with the build command and output
  folder above, and add `SITE_URL`. Free, with no bandwidth limit.
- **Vercel**: import the repo (it detects Astro) and add `SITE_URL`. Its free plan is officially for personal,
  non-commercial projects.
- **GitHub Pages**: *Settings → Pages → Source: GitHub Actions*, add a repository variable `SITE_URL`
  (*Settings → Secrets and variables → Actions → Variables*), then *Actions → Deploy to GitHub Pages → Run workflow*.
  It needs a custom domain (without one the address is a sub-folder, `…github.io/uc-urbanism-website/`, which this
  site doesn't support), and Pages on a private repo needs a paid GitHub plan. The workflow runs only when started
  by hand, so CMS saves don't publish until you add a `push` trigger (see the comment at the top of the file).
- **Any other static host** (a university or shared web server, nginx, Apache): upload the contents of `dist/`, and
  set the server's "not found" page to `/404.html`.

### Redirects

Old addresses (`/events`, `/join`, `/join/thanks/`) are listed once in `astro.config.mjs` and built as small pages
that forward instantly to the right section of Connect, so they work on any host. `public/_redirects` (Netlify,
Cloudflare) and `vercel.json` add real 301s on top:

- Cloudflare and Vercel apply those rules before looking for files: one 301, straight to the section.
- Netlify skips a rule when a file exists at that address, so `/events` goes to `/events/` (Netlify's own 301), then
  the forward page, then the section. Visitors still land in the right place. Netlify's force suffix (`301!`) would
  restore the single 301, but Cloudflare rejects every rule that uses it.

### Moving hosts

1. Deploy to the new host and check the pages, the 404 page and an old `/events` link.
2. Set `SITE_URL` on the new host to its address (a custom domain makes later moves invisible to visitors).
3. CMS login: use the any-host login above, and add the new hostname to the Worker's `ALLOWED_DOMAINS`.
4. Google Search Console: verify the new address and submit its `sitemap-index.xml`.
5. Keep the old address working: in Netlify, stop builds from `main` and deploy a folder holding only a
   `_redirects` file with `/* https://<new address>/:splat 301!`, so old links and printed material still work.
6. Update the addresses in this README and `HANDOFF.md`.

The Instagram embed URL (CMS → Pages → Connect) contains `rd=https%3A%2F%2Fuc-urbanism.netlify.app`. That's Instagram's
referrer field; it doesn't affect the embed, so it can stay as it is.

## Security and privacy

- The repository holds no passwords, keys or tokens, and the build needs none. Keep it that way: never commit a
  `.env` file or an OAuth secret.
- The IDs you will find in `src/content/` (Google Analytics, calendar addresses, the GroupMe invite) are already
  visible to every visitor of the site.
- Found a problem? Open an [issue](https://github.com/mjs06-git/uc-urbanism-website/issues), leaving out anything
  sensitive, or message the club through the [Connect page](https://uc-urbanism.netlify.app/connect/).
- Want a photo of yourself taken down? Same channels; it will be removed.

## License

| | |
| --- | --- |
| **Code** (templates, styles, scripts, configuration) | [MIT](LICENSE): use it for your own club's site |
| **Content** (club text, name, logos, photos, affiliate logos) | Not open-licensed: see [LICENSE-CONTENT.md](LICENSE-CONTENT.md) |

<div align="center">
<sub>Made in Cincinnati by members of the Urbanism Club.</sub>
</div>
