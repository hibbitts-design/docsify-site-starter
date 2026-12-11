# This page as Markdown link – plan for the Starter Kits

12/11/2026. Done: in the four kits (course kit v2.3.11, -local v2.3.9, Open Courses v1.2.8, publishing kit v2.3.7)
and in Site Starter (commit 2b12e81).

**Goal:** a kit setting that turns the Edit this Page link into a link to the page's Markdown, shown as plain text
in the browser – handy for anyone reusing or adapting open material, and hard to set up by hand. Site Starter
then offers it by switching one line, as it does for `mermaidDiagrams`.

**Where:** the four active kits – Open Course (and its -local variant), Open Courses and Open Publishing – whose
Edit this Page code is word for word the same. The MultiCourse kit is retired and left out. The change goes into the
test copies first (`~/GitHub/test-docsify-open-…-starter-kit`); applied there on 12/11 (Phase 1 code only).

**Who does what:** steps marked **Paul** are releases and anything needing your accounts; the rest I can draft in
the kits' folders for you to review and commit.

## Phase 0 – Decisions

1. **The setting:** `var editThisPageLinkTo = 'edit';`, or `'markdown'`. `'edit'` is the default, so every existing
   site stays as it is.
2. **Link text:** stays its own setting (`editThisPageLinkText`); the README says to change it too, such as to
   "This page as Markdown (.md)", the same text as the Quark2 Open Publishing theme's link in Grav Open Course Space
   and Open Publishing Space. The kits' 📝 icon stays as it is; Site Starter shows 📄 for this link instead (see the
   end).

## Phase 1 – The kits' code (each kit)

**1. The setting**, after `editThisPageLinkText` (line 58):

```js
// What the Edit this Page link opens: 'edit' (the page's file, ready to edit) or 'markdown' (its plain text)
var editThisPageLinkTo = 'edit';
```

**2. The address**, in `hook.beforeEach` (lines 307–312). Today's lines stay where they are, with one new name
(`isCodeberg`); one plain step after them swaps in the Markdown address when it's chosen. A `github.dev` address
(which the README suggests for its web editor) gives the same raw link as `github.com`.

```js
var repoURL = gitLinkRepoURL.replace(/\/+$/, ''); // no trailing /
var isCodeberg = repoURL.includes('codeberg.org');
if (isCodeberg) {
  url = repoURL + '/src/branch/main/docs/' + vm.route.file
} else {
  url = repoURL + '/blob/main/docs/' + vm.route.file
}
// The page's Markdown as plain text, such as https://raw.githubusercontent.com/owner/repo/main/docs/page.md
if (editThisPageLinkTo === 'markdown') {
  if (isCodeberg) {
    url = repoURL + '/raw/branch/main/docs/' + vm.route.file
  } else {
    var rawURL = repoURL.replace('https://github.com/', 'https://raw.githubusercontent.com/')
    rawURL = rawURL.replace('https://github.dev/', 'https://raw.githubusercontent.com/')
    url = rawURL + '/main/docs/' + vm.route.file
  }
}
```

Everything else stays as it is: the comment above these lines, the first branch (for the rare site whose pages are
read from `raw.githubusercontent.com` – its link still opens the GitHub page), the link text and its `[ ]` lines,
top or bottom placement, `?hidegitlink` and the `edit-link` class.

## Phase 2 – Docs

- **README**, at the end of the "Activating the Edit this Page" section (course kit line ~87, publishing kit ~124): a
  short paragraph – to link each page to its Markdown instead, set `editThisPageLinkTo` to `'markdown'` and change
  `editThisPageLinkText`, such as to "This page as Markdown (.md)". Add that GitHub may take a few minutes to show the latest
  text after a change (its raw files are cached for about 5 minutes).
- **CHANGELOG:** a New line in v2.3.11 (course), v2.3.9 (course local), v1.2.8 (courses) and v2.3.7 (publishing):
  "The Edit this Page link can open each page's Markdown as plain text instead (`editThisPageLinkTo`), like the This
  page as Markdown link in Grav Open Publishing Space".

## Phase 3 – Testing (each kit, served locally)

With `gitLinkRepoURL` set to the kit's own repository (its pages are public), check each page link opens:

| Setting | Address in `gitLinkRepoURL` | Should open |
|---|---|---|
| `'edit'` | `https://github.com/hibbitts-design/<kit>` | `…/blob/main/docs/<page>.md`, as today |
| `'markdown'` | same | `raw.githubusercontent.com/…/main/docs/<page>.md` as plain text |
| `'markdown'` | `https://github.dev/hibbitts-design/<kit>` | the same raw address |
| `'markdown'` | a Codeberg copy (**Paul**: a test repository there) | `codeberg.org/…/raw/branch/main/docs/<page>.md` |

Also: a page in a folder (such as a guide section's `README.md`), the link at the top with a full-width header
image, `?hidegitlink=true` hiding it, and `?embedded=true` pages.

## Phase 4 – Release (**Paul**)

Commit and tag v2.3.11 (course) and v2.3.7 (publishing). jsDelivr may take a few hours to serve the new tags.

## Afterwards – Site Starter (done, commit 2b12e81)

- Edit this Page became a menu in More options, "Link to each page's Markdown": None, Edit this Page, or This page
  as Markdown (.md) – for guides (Edit this Page at first) and courses (None at first), each kind keeping its own
  choice. A setup saved while it was an on/off box opens as Edit this Page or None.
- **Kits:** switch `var editThisPageLinkTo = 'edit';` and set the link text – the text only when the setting line
  was found, so a site never says "This page as Markdown (.md)" while opening the edit page during jsDelivr's lag.
  The kits' `'[:memo:' + linkText` becomes `'[:page_facing_up:' + linkText`, so the link shows 📄 instead of 📝.
- **Docsify-This:** the `edit-link` points at the raw `home.md` (its `getPageEditLink` keeps the raw kind of link
  for every page), with `&edit-link-text=This%20page%20as%20Markdown%20(.md)&edit-link-emoji=page_facing_up`.
- **The preview** shows the link before a repository address is entered, using the stand-in `YOUR-NAME/YOUR-REPO`
  address (not on your own web server, and never in the download).
- Courses' README no longer has the "Want an Edit this Page link?" note, now that they have the choice.
- Rows in CLAUDE.md's table of what Site Starter relies on in each kit, and the lines in each kit's check in
  `tests/check.html`.

**Possible later (kits):** a site set up by hand with `'markdown'` still shows 📝. The kits could show 📄 themselves
in that mode; Site Starter's 📄 swap and its check would then come out.
