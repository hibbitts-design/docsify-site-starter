# Publish to GitHub – design note

Draft, 12/10/2026, with the Phase 0 decisions made the same day (marked **Decided**). Nothing is built yet.

## The problem

Site Starter makes a course or guide in a couple of minutes, but getting it online is where people stop. Today
they have to:

- create a GitHub account and a public repository
- unzip the download and drag in what's *inside* the folder (the usual slip is the folder itself)
- split the upload in two when it's over GitHub's 100-file limit (a long course)
- for a Starter Kit, add `docs/.nojekyll` by hand (uploads leave it out) and set up Pages

## The idea

A **Publish to GitHub** button on the download card. The person checks the repository's name (prefilled from the
title) and chooses Publish – signing in with GitHub happens then, in a popup. A minute later they have a link to
their live site.

- **Starter Kit:** a new public repository with every file, `docs/.nojekyll` included, and Pages switched on for
  `main` and `/docs`. The link is the site's github.io address.
- **Docsify-This:** the same repository without Pages. The link is the site's Docsify-This link, ready at once.
- **Afterwards:** nothing changes. Pages are edited with the pencil on GitHub, as the README says, and the manual
  steps stay on the card as the fallback, and for Codeberg.

## How it works

### 1. Signing in

GitHub won't finish a sign-in from a browser page alone: the last step (trading the sign-in code for a token)
needs the app's secret, and GitHub's sign-in pages don't allow calls from other web pages. So there's one small
web server piece:

- **`token.php` on tools.hibbittsdesign.org** – about 30 lines. It receives the sign-in code, adds the secret
  (kept on the web server, never in Site Starter), asks GitHub for the token and passes it back.
- **The site's files never go through it.** After sign-in, Site Starter talks to GitHub's API directly from the
  browser (GitHub allows that, from any web page).
- **The token stays in the page's memory.** It's never saved in the browser or in a saved copy, and it's gone
  when the tab closes. After publishing, the card links to GitHub's page for revoking access.
- **The sign-in opens in a popup**, so the form and preview stay as they are.
- **Decided:** `token.php` lives on tools.hibbittsdesign.org (the grav-converters repo), with the secret in a file
  outside the public folder – a web server already running PHP, managed through cPanel, in the same family as Site
  Starter. A serverless host (such as Cloudflare Workers) would add another account for no gain.

GitHub's device flow (type a code on github.com) needs no secret, but its addresses don't allow calls from web
pages either, so it would still need the web server piece – and it's clumsier for people.

### 2. What access to ask for

- **OAuth App, `public_repo` access (simplest):** lets Site Starter create public repositories and change the ones
  the person can already change. GitHub's sign-in screen says so plainly, which may worry careful instructors.
- **GitHub App (narrower in name):** asks for repository administration, contents and Pages. People install it on
  their account, and it can only reach the repositories it's given – but a repository it hasn't created yet can't
  be chosen in advance, so in practice it's installed on all repositories, which is no narrower. GitHub's docs
  don't settle whether a new repository joins an install limited to some repositories; worth a quick test.

**Decided: an OAuth App with `public_repo`.** People see one GitHub screen ("Authorize Docsify Site Starter") and
are back; a GitHub App adds an Install step that asks them to choose repositories, which is confusing when the
repository doesn't exist yet. It's also simpler to build – one token, no installations to handle. If
docsify-this.net gets the same button later, it gets its own OAuth App (so each sign-in names its own site),
rather than switching both to a GitHub App.

One OAuth App, registered 12/10 (owner paulhibbitts, transferred to the hibbitts-design organization the same day; Client ID `Ov23lihcQLHiaOYaZ25s`): GitHub now allows up to 10
redirect URIs per OAuth App, so the live site and local testing at http://localhost:8790 share it, each with its
own redirect URI (no wildcard matching, Device Flow off).

### 3. Publishing (GitHub's REST API, from the browser)

1. **Check the name:** if `owner/name` already exists, suggest `name-2` (never write into an existing repository).
2. **Create the repository:** public, with `auto_init: true` – GitHub's Git API can't add files to a completely
   empty repository, so it starts with GitHub's own README, which the next step replaces.
3. **Add every file in one commit:** each file as a blob (images as base64), one tree, one commit, then move
   `main` to it. One commit means no 100-file limit, no unzipping and no wrong folder level. `docs/.nojekyll`
   goes in like any other file.
4. **Starter Kit only – switch on Pages:** `POST /repos/{owner}/{repo}/pages` with
   `{"source": {"branch": "main", "path": "/docs"}}`. `.nojekyll` still matters: Pages publishing from a branch
   runs Jekyll, which skips files starting with `_` (the sidebar, navbar and footer).
5. **Show the result:** "Your site will be live in a minute or two" with its address. For a Starter Kit, Site
   Starter asks GitHub's API every few seconds whether Pages has finished building (`GET
   /repos/{owner}/{repo}/pages/builds/latest`) – it can't reliably tell from its own page whether a github.io
   address is ready, but it can ask the API. Docsify-This links work straight away.

The zip is already made in the browser (`makeFileList` and the zips' helpers), so the same files feed the API
instead of the zip.

### 4. What people see (decided)

- **Before:** the repository name (prefilled from the title, editable, shown as `github.com/your-name/` + the name
  once signed in) and the button, with one line under it:
  > **Publish to GitHub**
  > Creates a public repository on your GitHub account with your site. Site Starter doesn't keep your sign-in.
- **No separate sign-in step:** the popup opens when they choose Publish. People new to GitHub should be able to
  create an account on GitHub's sign-in page in the popup (to confirm in the first test), so "New to GitHub? Sign
  up free" stays as a small line.
- **While it works:** one line that changes – "Creating your repository…", "Adding your files…", "Switching on
  Pages…" – not a detailed log.
- **When it's done:** "Your site is live at …" with Open and Copy buttons, "To change a page, edit it on GitHub",
  and a link to revoke Site Starter's access.
- **The manual steps** move under "Or upload it yourself", folded.

### 5. What changes in Site Starter

- the download card: the Publish to GitHub button and its line, above the manual steps (folded under "Or upload it yourself")
- `publishToGitHub()`: sign-in popup, name check, the API steps, progress ("Creating the repository… Adding 87
  files… Switching on Pages…") and plain error messages (name taken, sign-in cancelled, connection lost)
- the repository address field fills itself in after publishing, so the README's links have the real address
- `tests/check.html`: a check that the files for publishing match the zip's (the API itself can't run in the test)
- a new repository on GitHub for `token.php`, or a folder in grav-converters (tools.hibbittsdesign.org)

## Codeberg (assessed 12/10)

The same button can work on the Codeberg tab. Checked against codeberg.org (Forgejo, API 17.0 / Gitea 1.22):

**Simpler than GitHub**
- **No web server piece.** Codeberg supports sign-in without a secret (PKCE, S256) and its token step answers
  requests from any web page (`Access-Control-Allow-Origin: *`), as does its API. The popup returns to a small
  static page in this repository (such as `codeberg-return.html`), which hands the token to Site Starter, its own
  page, with `postMessage`. No `token.php`, no secret.
- **Changed 2026-12-31:** Codeberg closed `raw.codeberg.page` and the `@main/docs/` addresses below. Docsify-This now reads
  Codeberg's API (`codeberg.org/api/v1/repos/owner/name/raw`), and Starter Kits published to GitHub only for a while, as
  Codeberg Pages now needs a webhook or an Action for each repository.
- **Changed 2027-01-01:** Starter Kits publish to Codeberg again. Site Starter adds the webhook itself (see "A Starter Kit on
  Codeberg Pages" in MAINTAINING.md). Tested with a real course: live in about 20 seconds, and an edit in 7.
- **No Pages step.** Codeberg Pages shows any branch, so a Starter Kit is live at
  `username.codeberg.page/name/@main/docs/` with nothing switched on (as Site Starter's Codeberg steps already
  say). Docsify-This works at once through `raw.codeberg.page`.
- **One request for the files.** Forgejo's "change files" endpoint (`POST /repos/{owner}/{repo}/contents`) adds
  many files, text and images (base64), in one commit.

**Weaker than GitHub**
- **No revoking.** Codeberg lists no revocation endpoint, so the token can't be cancelled after publishing. It
  expires (an hour by default in Forgejo – Codeberg's setting to check); people can also remove the app in
  Codeberg's Settings → Applications. The help line needs Codeberg wording, such as "Site Starter's access ends
  within an hour".
- **Probably full account access.** Codeberg's sign-in lists only `openid profile email groups` scopes; Forgejo's
  sign-in tokens likely act as the whole account (private repositories too), not just public ones as on GitHub.
  If confirmed: sandboxing the preview (deferred step 2 of the security fixes) matters more, and Codeberg's
  Authorize screen will look broader.

**Proof test results (12/10, scratch page, Paul's Codeberg account):**
- Sign-in with PKCE and the token step straight from the page: works (3 s); token lasts 3600 s; Codeberg also
  offers a refresh token (not kept).
- **Full account access, confirmed:** the token listed a private repository. Narrower permissions are refused at
  sign-in (`write:repository` alone, or `public-only write:repository read:user` → `server_error`), so there's
  no way to ask for less. No revoking either: access ends when the token expires (1 hour).
- A brand-new **empty** repository (no `auto_init`) takes all files in **one commit** through "change files":
  7 files in 2.7 s; 35 files / 10 MB in one request in 16 s – no splitting needed.
- The Starter Kit site is live at `username.codeberg.page/name/@main/docs/` within seconds, nothing to switch on.
- A taken name answers 409 "already exists".

**Decision (recommended):** build Codeberg publishing only **after sandboxing the preview**, the one place outside
code could run in Site Starter's page while a full-access token is there. Wording for Codeberg: "Codeberg asks
to allow full access to your account; Site Starter uses it only to create this repository, and its access ends
within an hour." The Done box adds "You can remove Site Starter's access any time in Codeberg's Settings →
Applications."

**How it fits Site Starter:** `automaticSites` gains `'codeberg'`; sign-in and publishing get a Codeberg version
(sign in with PKCE, `GET /api/v1/user`, the name check, `POST /api/v1/user/repos`, one "change files" request);
the confirm step, status boxes and Done box are shared. Codeberg needs its own "create an account" link (its
sign-up confirms an email too).

## First-version limits (decided)

- **New repositories only.** A taken name suggests `name-2`; nothing ever overwrites existing work, so there's no
  "are you sure?" to design. Publishing again into the same repository waits for a later version.
- **Personal accounts only.** Publishing into a department's GitHub organisation needs its owners to allow the
  app – a support question not needed yet.
- **GitHub and Codeberg.** Codeberg added 12/10, after sandboxing the preview (see above).
- **Both downloads.** Docsify-This is the simplest case (no Pages step), so it's in from the start.

## Still open

- Whether a new GitHub user can sign up inside the sign-in popup and come back to authorise (Phase 1 test).

## Rough size

- `token.php`: small, plus registering the app on GitHub (name, callback address, secret).
- Site Starter: one new section in `index.html` (sign-in, the API steps, progress and errors), and the card's
  layout change.
- Testing: a test GitHub account for real publishes (a course over 100 files, a guide, a Starter Kit and a
  Docsify-This site).
