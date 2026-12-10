# Publish to GitHub – plan

Draft, 12/10/2026. Goes with [publish-to-github-design.md](publish-to-github-design.md). Nothing is built yet.

**Goal:** a Publish to GitHub button on Site Starter's download card that creates the repository, adds every file
and (for a Starter Kit) switches on Pages, then shows the live address. The manual steps stay as the fallback.

**Who does what:** steps marked **Paul** need your GitHub account or web server; the rest I draft locally for you
to review and commit, as usual.

## Phase 0 – Decisions (decided 12/10)

1. **Sign-in type:** an OAuth App with `public_repo` – one Authorize screen for people, one token to handle. If
   docsify-this.net gets the button later, it gets its own OAuth App.
2. **Where `token.php` lives:** tools.hibbittsdesign.org (the grav-converters repo), secret in a file outside the
   public folder.
3. **Wording and flow:** one button that does everything – an editable repository name (prefilled from the title),
   **Publish to GitHub**, and under it "Creates a public repository on your GitHub account with your site. Site
   Starter doesn't keep your sign-in." Sign-in happens on the click; progress is one changing line; the manual
   steps fold under "Or upload it yourself". Details in the design note's "What people see".
4. **First-version limits:** new repositories only (a taken name suggests `name-2`), personal accounts only,
   GitHub only, both Docsify-This and Starter Kit downloads.

## Phase 1 – Proof of the risky parts (about half a day)

A scratch test page (not in Site Starter) and a **test GitHub account**, to confirm what GitHub's docs leave open:

- the sign-in's last step can't be done from a browser page (so `token.php` is needed)
- a new repository needs `auto_init: true` before files can be added
- text files can go straight into the tree (`content`), so only images need separate uploads – this keeps a long
  course well under GitHub's limit on requests that create content (about 80 a minute)
- Pages can be switched on for `main` + `/docs` right after the commit, and `docs/.nojekyll` keeps the sidebar,
  navbar and footer showing
- how long a new Pages site takes to build, and that `GET /repos/{owner}/{repo}/pages/builds/latest` reports when
  it's done (for the "live in a minute or two" wording)
- whether someone new to GitHub can create an account inside the sign-in popup and come back to authorise

**Paul:** OAuth App registered 12/10 (Client ID `Ov23lihcQLHiaOYaZ25s`). Still to do: add the two redirect URIs
(live and `local/`), generate the client secret (kept for `token.php`, never in a repo or chat), and create the
test GitHub account.

**Stop here if** any of these fails in a way that needs more than `token.php` – then revisit the design.

**Results (12/10, test page + accounts paulhibbitts and hibbittsdesign):** all proven.
- sign-in through `token.php` with the secret works; people already signed in to GitHub go straight to Authorize
  (it publishes to whichever account the browser is signed in to – say so on the card)
- `auto_init: true`, then one tree with text files inline and images as blobs, one commit, `main` moved: works
- Starter Kit: Pages on `main` + `/docs` straight after the commit; `_sidebar.md`, `_navbar.md`, `_footer.md` served
  (with `.nojekyll`); the no-`.nojekyll` run was skipped (long-standing GitHub behaviour, and the zip always has it)
- Docsify-This: the link works from the new repository at once
- long course: 157 files (30 images) in one commit, about 17 s; text-only sites about 7 s; the site works to its last page
- not tested: signing up for a new account inside the popup (doesn't change the design)

## Phase 2 – `token.php` (done 12/10)

The page GitHub returns to after sign-in. It:

1. checks the `state` value (sent by Site Starter, against forged sign-ins)
2. trades GitHub's code for a token, adding the client secret (read from a file outside the public folder, never
   in the repo)
3. hands the token to the Site Starter tab that opened the popup (`postMessage`, to Site Starter's own address
   only – or localhost:8790 when it came through the `local/` redirect URI), then closes the popup

The token never appears in an address, a log or the browser's history, and the web server keeps nothing.

**Paul:** upload it and the secrets file through cPanel; test the sign-in popup end to end.

## Phase 3 – Site Starter (the main work)

1. **Files from one place:** split `buildZip()` so a new `buildSiteFiles()` fills the JSZip (as now) and the zip
   download and publishing both use it. What's published is then exactly what's downloaded, `docs/.nojekyll`
   included (the zip already has it).
2. **The card:** the repository name field, the Publish to GitHub button and its line, above the manual steps
   (folded under "Or upload it yourself"); hidden on the Codeberg tab.
3. **`publishToGitHub()`:**
   - sign-in popup → token in memory only
   - read the user's name (`GET /user`), check the repository name is free (suggest `name-2` if not)
   - put the address in the repository field and rebuild, so the README and steps use the real address
   - create the repository, upload the images, add the tree and commit, move `main` to it
   - Starter Kit: switch on Pages; then ask the API every few seconds whether Pages has finished building
   - Docsify-This: show the Docsify-This link straight away
4. **Progress and errors:** one changing line – "Creating your repository…", "Adding your files…", "Switching on
   Pages…"; plain messages for a
   cancelled sign-in, a taken name, a lost connection, and a half-finished publish (with a link to the repository
   and the manual steps to finish).
5. **Afterwards:** the live link, Copy the link, "Edit it on GitHub" (as the README says), and a link to revoke
   Site Starter's access.

**Done 12/10 (live by 62e5ee5):** Publish to GitHub first, with an "Or view steps to download the zip and set it up yourself" link to the manual steps (Paul's idea, in place of folding the manual
steps; Codeberg is always Manual); confirm-the-account step ("Publish to github.com/owner/name? Your pages are public
as soon as they're published.", with "Not your account? Sign out of GitHub"); token kept inside `publishToGitHub`
and revoked straight after through `github-publish/revoke.php` (grav-converters); `buildSiteFiles()` feeds both the
zip and publishing; a check in `tests/check.html` that publishing sends exactly the zip's files.

## Phase 4 – Checking it

- **`tests/check.html`:** the files for publishing match the zip's, for a course and a guide, Docsify-This and
  Starter Kit (the API itself can't run in the test).
- **Real publishes on the test account:** a 12-week Starter Kit course, a 52-week one (over 100 files), a guide,
  a Docsify-This course and guide, a name already taken, a sign-in cancelled halfway.
- **Then on your own account** with the live site before announcing it.

## Phase 5 – Words around it

- Site Starter's `README.md` and `CLAUDE.md` (the one web server piece, the tests)
- the README's "View it" / "Publish it" steps say the repository was made for them when published this way
- the tools page and hibbittsdesign.org: "publish to GitHub in one step"

## Codeberg (next, assessed 12/10 – see the design note)

1. **Paul registers an app on Codeberg** (Settings → Applications → OAuth2): name "Docsify Site Starter",
   "Confidential client" unchecked (a public app, no secret), return addresses
   `https://docsify-site-starter.hibbittsdesign.org/codeberg-return.html` and `http://localhost:8790/codeberg-return.html`.
   Under the hibbitts-design organisation if Codeberg allows organisation apps, else his own account.
2. **Proof test** (scratch page, the Codeberg test account – Paul signs in himself):
   - what a token can do (try reading a private repository) and how long it lasts;
   - "change files" on a brand-new repository: without `auto_init`, or replacing its README; a course with
     30 images in one request (size limit?) – split into a few commits if needed;
   - how soon `username.codeberg.page/name/@main/docs/` and the Docsify-This link work;
   - signing up inside the popup.
3. **Decide:** if tokens are full account access, publish anyway (with wording) or sandbox the preview first.
4. **Build:** `codeberg-return.html`, the Codeberg sign-in and publishing in Site Starter, `'codeberg'` in
   `automaticSites`, Codeberg wording (access ends within an hour; create an account link), a check that the files
   match the zip's.

## Later

- **docsify-this.net:** the same button in the Web Page Builder (switch to a GitHub App first).
- **Publishing again** into the same repository (needs care not to overwrite edits made on GitHub).

## Rough size

| Phase | Size |
|---|---|
| 0 Decisions | done 12/10 |
| 1 Proof | done 12/10 |
| 2 `token.php` | done 12/10 (grav-converters 0f5e666 + 4b6251e, secrets file on the web server) |
| 3 Site Starter | done 12/10 (5173119 … 62e5ee5, live) |
| 4 Checking | a test addition plus an hour of real publishes |
| 5 Words | small |
