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

## Phase 2 – `token.php` (small)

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

## Later

- **Codeberg:** test whether Forgejo's sign-in without a secret (PKCE) works from Site Starter's page; if it
  does, add the same button on the Codeberg tab with no web server piece.
- **docsify-this.net:** the same button in the Web Page Builder (switch to a GitHub App first).
- **Publishing again** into the same repository (needs care not to overwrite edits made on GitHub).

## Rough size

| Phase | Size |
|---|---|
| 0 Decisions | done 12/10 |
| 1 Proof | about half a day, mostly waiting on GitHub |
| 2 `token.php` | small |
| 3 Site Starter | the bulk – one new section in `index.html` plus the card |
| 4 Checking | a test addition plus an hour of real publishes |
| 5 Words | small |
