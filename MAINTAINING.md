# Maintaining Docsify Site Starter

How Site Starter works, what it depends on, and what to keep in mind when changing it. For what it does for the
people who use it, see the [README](README.md).

Site Starter is a single web page (`index.html`) that asks a few questions, previews the result as a live Docsify
site, and then publishes it to GitHub or Codeberg or downloads it as a zip – for Docsify-This, or as a complete
Docsify Starter Kit. Everything runs in the browser. Nothing leaves it unless someone chooses Publish, which sends
the site's files straight to their new repository.

- **Courses** use the [Docsify Open Course Starter Kit](https://github.com/hibbitts-design/docsify-open-course-starter-kit).
- **Guides** use the [Docsify Open Publishing Starter Kit](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit).

Both are read from their latest release on jsDelivr.

## What's in this folder

| File or folder | What it is |
|---|---|
| `index.html` | The whole app: the page, its styles in one `<style>` block, and its code in one `<script>` |
| `signing-in.html` | How Signing In Works, linked from the publish step |
| `codeberg-return.html` | Where Codeberg sends people back after signing in; it hands the sign-in to Site Starter and closes |
| `tests/check.html` and `tests/expected/` | The checks to run before each commit, and the pages they expect |
| `assets/favicon.png` and `assets/apple-touch-icon.png` | The seedling favicon as PNG files, for search results, older browsers and phone home screens. Browser tabs use the SVG in each page's `<head>`, so change all three together |
| `assets/vendor/` | Site Starter's own copies of Tailwind 3.4.17, Coloris and fake-indexeddb, so they can't change under it |
| `notes/` | Plans and designs written while building features |
| `CNAME` | The live site's address, docsify-site-starter.net |

## Trying it

The preview runs the kit's page in a frame made in the browser, which doesn't work from a `file://` page. Serve the
folder instead:

```bash
python3 -m http.server 8790
```

Then open http://localhost:8790/. Keep to that port: on `http://localhost:8790`, Publish to GitHub signs in through
its own local sign-in page (see [What it depends on outside this folder](#what-it-depends-on-outside-this-folder)).

The frame's page is a `srcdoc` page, so its links resolve against Site Starter's own address while its location is
`about:srcdoc`. `previewMessenger` makes up for that: in-site links change the page's `#/…` and start at the top or
scroll to their heading, and a `#/…` link's `href` gives the frame's own address, so Docsify (5.1 and on) marks the
sidebar's current page and shows its headings below it. A preview that differs from a published site is worth
checking there first.

## Checking it

Before each commit, with the folder served as above, open http://localhost:8790/tests/check.html. Every line should
say "passed". It:

- builds the example course (also with assignments), guide (also with a Preface), workshop (for
  Docsify-This and a Starter Kit) and project documentation from fixed answers, which `tests/check.html` lists, and compares
  their pages with `tests/expected/course.json`, `course-assignments.json`, `guide.json`, `guide-preface.json`,
  `workshop.json`, `workshop-kit.json` and `project.json`;
- checks that each README's headings are in order, and compares the READMEs and the download steps with
  `readmes.json` and `steps.json`;
- checks that each kit still has the lines in [What it relies on in each kit](#what-it-relies-on-in-each-kit);
- tries Publish to GitHub and Replace with made-up GitHub answers, so nothing is really published.

When pages change on purpose, save the new ones with the link under the failed check and replace the file in
`tests/expected/`.

If a check fails with a network error, reload: Python's web server sometimes drops a request.

## What it depends on outside this folder

| What | Where | Used for |
|---|---|---|
| The two Starter Kits | jsDelivr (`cdn.jsdelivr.net` and `data.jsdelivr.com`) | The kit's files, and which release is the latest |
| JSZip 3.10.1 | cdnjs.cloudflare.com | Making the zip |
| `shared.css` | hibbittsdesign.org, from the hibbittsdesign-org repository | Design tokens and fonts, shared with hibbittsdesign.org |
| `tools.css` | tools.hibbittsdesign.org, from the grav-converters repository | The look shared by the Docsify and Grav Site Tools |
| GitHub's sign-in | `github-publish/token.php` on tools.hibbittsdesign.org (grav-converters repository) | Holds the GitHub app's secret; `github-publish/local/token.php` is the copy for `localhost:8790` |
| Codeberg's sign-in | codeberg.org, with `codeberg-return.html` here | A public app with no secret (PKCE), so no web server piece |
| GitHub's and Codeberg's APIs | api.github.com, codeberg.org/api/v1 | Creating and replacing repositories, and switching on Pages |
| Codeberg Pages | `https://your-name.codeberg.page/your-repo/` (git-pages) | Showing a Starter Kit published to Codeberg |
| Docsify-This | docsify-this.net | Showing a published Docsify-This site |

`shared.css` and `tools.css` each have one copy, in their own repository. This page links them with a `?v=` number;
after changing either one, bump that number on every page that links it.

## How it uses the Starter Kits

### Kit releases

Site Starter looks up each kit's latest release on jsDelivr, so unreleased changes on a kit's `main` branch never
reach a course or guide. jsDelivr can take a few hours to notice a new tag; until then the preview and downloads
keep using the previous release. That's expected, not a bug. To have it notice straight away, purge the "latest"
copies on jsDelivr, such as https://purge.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@latest
(and the same address ending `@latest/docs/index.html`). Site Starter asks jsDelivr afresh each visit (`no-cache` in
`loadKitVersion`), so browsers don't keep showing the previous release for up to an hour.

To hold a kit at one release, set its `fixedVersion` in the `kits` list in `index.html`.

### What it relies on in each kit

The kits stay unchanged: Site Starter changes its own copy of their files as it builds a course or guide. So these
lines are kept here. If a kit changes one of them, change the `kits` list and the code that uses it in `index.html`
too. Otherwise Site Starter carries on without an error, but courses or guides lose the change. The kit check in
`tests/check.html` looks for each of them.

| In the kit | Course kit | Publishing kit | What Site Starter does with it |
|---|---|---|---|
| Site name line in `docs/index.html` | `name: 'CPT-363 User Interface Design',` | `name: 'Open Education Essentials',` | Puts the course or guide name there |
| `var footer = false;` in `docs/index.html` | ✓ | ✓ | Switches it to `true` when there's a license |
| `docsify@5/dist/docsify.min.js` script tag | ✓ | ✓ | The preview adds its settings just before it |
| `assets/css/custom.css` link | ✓ | ✓ | Colours and custom CSS go into that file; the preview adds them right after the link |
| `assets/favicon/favicon.png` link | ✓ | ✓ | A favicon chosen in More options replaces that file (the preview swaps the link) |
| Keep My Place script line and its `<!-- Keep My Place Plugin … -->` comment | ✓ (commented out from v2.3.4) | ✓ | Guides: both taken out when the Continue reading link is switched off. Courses: always off, the line left commented out so it's easy to turn on (an earlier kit's active line is commented out) |
| `keepMyPlace: { … },` in `docs/index.html`, and the `page` and `remember` settings of `docsify-keep-my-place.js` (from course kit v2.3.24) | ✓ | | Last viewed link (off at first, under Modules list page): `kitLastViewed` fills in the settings and switches the script line on. Docsify-This gets the same settings in its link (`keepMyPlaceSetting`) |
| `var gitLinkRepoURL = '';` in `docs/index.html` (the page link, GitHub or Codeberg from kit v2.3.x with the Codeberg fix) | ✓ | ✓ | Filled in with the repository's address when Link to each page's Markdown (More options) isn't None and an address is entered |
| `var editThisPageLinkTo = 'edit';` and `var editThisPageLinkText = 'Edit this Page';` (course kit v2.3.11, publishing kit v2.3.7) | ✓ | ✓ | Switched to `'markdown'` and `'This page as Markdown (.md)'` for the This page as Markdown link – the text only when the setting line is there, so an older kit keeps a matching Edit this Page link. Their `'[:memo:' + linkText` becomes `'[:page_facing_up:' + linkText` (📄 instead of 📝). Docsify-This gets the raw `home.md` as its `edit-link`, with `edit-link-text` and `edit-link-emoji=page_facing_up` |
| `editThisPageLinkTo === 'repo'` (course kit v2.3.13, publishing kit v2.3.9: the link goes to the repository itself, with 📁) | ✓ | ✓ | For The repository, the default for courses: `editThisPageLinkTo` becomes `'repo'` and `editThisPageLinkText` "Course files on GitHub" (or Guide, Workshop or Documentation, or Codeberg), set even before there's an address. With an earlier kit release there's no link at all, rather than an Edit this Page link that asks students to suggest edits, and the README doesn't ask for `gitLinkRepoURL`. Docsify-This gets the repository itself as its `edit-link` (not a `.md` file, so it's used as given), with `edit-link-text` and `edit-link-emoji=file_folder` |
| `var editThisPageLinkPosition = 'bottom';` in `docs/index.html` | ✓ | ✓ | Switched to `'top'` when the Bottom | Top switch under the page link menu is on Top (the kit puts the link below a full-width header image; Site Starter's banners and guide cover aren't those, so the link goes above them). Docsify-This gets `&edit-link-top=true` |
| `var standalone = false;` in `docs/index.html` | ✓ | ✓ | Switched to `true` in the preview's Embedded view (as `?embedded=true` does on a real site) |
| `<link rel="stylesheet" href="assets/css/custom.css">` exactly | ✓ | ✓ | With styles in the Embedded view tab, a few lines right after it load `assets/css/embedded.css` on embedded pages (`?embedded=true`). Docsify-This loads one CSS file, so there `embedded.css` starts with a copy of `custom.css` and the embed link uses `loadCSS=embedded.css` |
| `getURLParameterByName('toc')` | ✓ | ✓ | The README says to add `&toc=true` after `?embedded=true` for an "On this page" box (Docsify-This has the same `toc=true`) |
| `var ToC = false;`, `subMaxLevel: 2,`, `"assets/css/toc.css"` and `"assets/js/toc.js"` in `docs/index.html` | ✓ | ✓ | Page Table of Contents (More options, off at first): `kitPageToC` switches `ToC` on, sets `subMaxLevel` to 0 so the sidebar lists only pages, and loads the plugin from a fixed docsify-toc version (`pageToCPlugin`), as the kits' latest releases have an earlier one. **Once the kits are released with that version, take `pageToCPlugin` and its two lines out.** Docsify-This gets the same settings in its link (`pageToCSetting`) |
| `var mermaidDiagrams = ` (`true` from course kit v2.3.12 and publishing kit v2.3.8, `false` before) and the two commented math lines (`<!-- <script src="…mathjax…"></script> -->`, `…docsify-latex…`) | ✓ | ✓ | Diagrams are always on: an older release's `false` is switched to `true`, in the download and the preview. The LaTeX math option (under the Starter Kit card, kits only) uncomments the two math lines; Docsify-This always has both |
| `<script src="assets/js/search.min.js"></script>`, commented out or not | ✓ (commented out) | ✓ (on) | Switched on in the download and the preview when the Search box option (courses and workshops, More options, on at first) is ticked – the same choice adds `searchbox=true` to the Docsify-This links; guides always have search. `insertBefore: '.sidebar-nav'` is added after `search: {` when missing (the course kit), so the box goes below the site name |
| `homepage: 'home.md',` in `docs/index.html` | ✓ | ✓ | A project's cover page adds `coverpage: '_coverpage.md',` after it |
| `<script src="assets/js/docsify-pagination.min.js"></script>` and `<html lang="en" class="sticky-pagination">` | ✓ | ✓ | Project documentation and workshops: the class is taken off, so there's no Previous/Next bar on phones. Workshops: the script line is commented out too, so there's no Previous/Next (`kitPagination`). Docsify-This gets `sticky-pagination=false` for all but guides, and leaves out `pagination=true` for workshops (`paginationSetting`) |
| `announcement-card` rules in `assets/css/docsify-v5-core.css` (the course home's This Week box: `###` labels bold at text size) | ✓ | – | Course homes use `class="announcement announcement-card"`; with a kit release that lacks the rules, the box simply keeps the classic announcement look |
| `guide-cover-portrait` rules in `assets/css/docsify-v5-core.css` (a portrait cover shown whole) | – | ✓ | A guide's own cover photo that's portrait gets `class="guide-cover guide-cover-portrait"` in `home.md`; without the rules, the cover is simply cropped like a landscape one |
| The heading **Editing Your Docsify Site Pages on GitHub** in the kit's `README.md` | ✓ | ✓ | The README's Edit it, for GitHub, says the kit's README below shows the same steps with pictures under that heading |
| About 40 files of the kit's own, once its sample pages and images are left out | ✓ (40) | ✓ (35) | Counted in `publishSteps` to tell when a download goes over GitHub's 100-files-per-upload limit; then the steps upload the `images` folder on its own |

### What's left out, and what's drawn instead

- The kit's `CHANGELOG.md` and `CODE_OF_CONDUCT.md` (its contact line is a placeholder) are left out of the zips
  (`leaveOutOfKit`).
- The kits' sample images (outside `assets/`) are all left out, and so are their README screenshots (the
  `screenshots/` folder, and any `screenshot…` file at the top). The kit's README in the zip shows its screenshots
  from the kit's own copies on jsDelivr, for the same kit version.
- Instead, the images are drawn in the browser in the site's colour: a guide's cover (`images/cover.jpg`), each
  course week's banner (`images/module-01.jpg` and so on) and the Course Welcome page's banner
  (`images/course-welcome.jpg`). The preview shows them as `data:` addresses and the zip saves them as files, so
  there are no photo files or credits in this folder.

### The pages it makes

The generated pages follow each kit's layout: one page per week or module for courses, and for guides a cover
(`home.md`), a folder per section, and a `_footer.md` copy in each section folder
(Docsify's footer plugin only looks in the current page's folder).

File and folder names come from titles (`slugify`). Accented letters keep their plain letter
("Évaluation" is `evaluation`), and a title with no Latin letters or numbers, such as one in Japanese, gets `page`, `page-2` and so on.
The repository's suggested name, also used for the web folder and downloads, comes from the site's title the same way (`suggestedName`), but it's
`my-guide`, `my-course`, `my-docs` or `my-workshop` when there are no Latin letters or numbers, and at most 90 characters.

A chosen color gets a lighter shade in dark mode (`darkModeShade`), as the swatches are only about 3:1 on Docsify's dark
background: in `custom.css` for a Starter Kit (its buttons keep the chosen color, for their white text), and as
`link-color-dark-mode` for Docsify-This. Embedded pages stay light, with the chosen color. The kits' own blue has no lighter
shade in dark mode, as that's commented out in their `theme.css`.

With the Page Table of Contents on, a course's or workshop's `home.md` ends with a comment and a `<style>` line that hide
it there (`hidePageToC`), as the sidebar already does that page's job. The Grav Docsify Bridge looks for the same
comment and style to leave them out in Grav (`Helpers::withoutHidePageToC`), so **change both together**.

### The README it makes

The README is the repository's front page, and visitors see it too – such as students following a course's
repository link. So it starts with a line for them: **View the course** (or **Read the guide**) with the site's link,
once its address is known, then what it was made with and its license. It uses Docsify-This's and the kits' own
names where they overlap, such as URL parameters, so people can look them up there. Everything else is under one heading,
Working on this course (or guide), with its sections one level down: View it or Publish it, Edit it, Before you
share it, Each week (courses), When you want more, Teaching it again (courses with dates), Good to know (the rarer
tips) and, for Docsify-This, its settings. A Starter Kit's own README follows below a `---` line.

## How things behave

### Courses

Course Topics Outline and Workshop Outline set how many weeks or sessions there are, one a line (`countLines`; an emptied box makes
one), and start filled in, so the box and the preview match. "Week 7" alone is a week without a topic yet, and "3. Review"
puts a topic in week 3 (`readTopicBox`). A line without a number between "Week 1" and "Week 2" belongs to week 1, and a
pasted table keeps just its week and topic (`topicFromRow`). Setups and links
made while How many was a box of its own have no `titles-version`: they get a line for each of their weeks
(`addMissingLines`), or the examples if the course or workshop was never used (`isUnused`).
Lines under a topic or session title ("- Reading") are headings on its page (`readTopicBox`): they take the place of the
usual headings (`weekHeadings`), or of a session's sample activity, and the Agenda lists them. The learning objectives
stay. A change to a line opens its page in the preview (`openChangedLine`).
Pasted bullets are left out of every one-per-line box (`withoutBullet`). More than 52 weeks
or 12 sessions gets a message below the box (`showTitlesHelp`).

- A week's page is headed by just its topic, as in the Open Course Starter Kit; without one, "Week 1 (Jan 4 – 10)".
- With dates, the sidebar keeps "Week 1 (Jan 4 – 10)" with no topic, as both are often long for the narrow sidebar.
  Without dates, it shows the topic, as in "Module 1: Introduction".
- The Modules page is a dropdown in Weeks, modules or units (`modules-page`): None, In the navbar (after the
  Syllabus, where the Schedule usually is, `modulesInNavbar`) or In the sidebar (after Course Welcome). It's None at first,
  In the navbar once the unit is changed to Modules or Units and None for Weeks, until it's chosen by hand.
  `coursePages()` adds it to the course's pages after the Welcome page; setups and links from when it was a box in
  Other pages carry over (`oldModulesPage`). Units for a course of units (`modulesPageTitle`). It puts every week on
  a card (`makeModulesPage`): its full title, a line to describe it, then its name and dates in small type at the
  bottom, with `card-titles-plain` and the `cubes` icon.
- The home page's This Week box and "Looking Ahead" use the full name, "Week 1: Introduction (Jan 4 – 10)".
  A self-paced course (modules or units without dates, `isSelfPaced`) has "Start Here" and "Up Next" instead, and no
  weekly step to update the box.
- The schedule is a list, as in the Open Course Starter Kit (a table overflowed on phones): each week is an h2
  linking to its page with its short name, then the bold topic and an assignment line with a "Due …" badge.
  `scheduleIcons` gives it the same calendar and keyboard icons as a workshop's Agenda.
- Assignments typed in (each line starts with its week's number, read like the topics) replace the example
  "Add an assignment" lines: on the week's page under Activities (or its last heading), in both schedules (a week
  without one shows just its topic), and week 1's as the home page's reminders. Each is due on the week's Friday,
  whatever day the course starts on.
- Add dates (ticked at first) shows First day; unticked, `readForm` gives no start, and the First day
  stays in its box for when it's ticked again. Setups and links from before it with an empty First day open unticked.
- A full week off, such as a reading week, is counted as one of the weeks (the course README's Teaching it again part says how).

### Guides

- **The outline lists everything a guide or project documentation gets** (`readOutline`): a line is a section, `-` a page in
  it, and a `-` indented further than that page a heading on it. No other pages are added, and sample text is only on the
  example outline's own pages, matched by title (`guideSampleText`, `projectSamplePages`). Headings listed under a
  page take the place of its sample text.
- A section's first page called Overview is its folder's `README.md`, as is a section with no pages
  (`readGuideOutline`). A section without an Overview has just its name in the sidebar, and its card goes to its first page.
- Setups and links from before the outline worked this way have no `outline-version`: `updateOldOutline` adds their
  Overview lines and keeps indented lines as pages, so updating a published site doesn't remove any.
- A guide's Preface (off by default) is `preface.md`: first in the sidebar and the first card, and Start Reading
  goes to it.

### Project documentation

- The Project documentation card (kind `project`) uses the Open Publishing Starter
  Kit and its own outline box (`project-outline`), read by the same `readOutline`: a section with pages is a heading in the
  sidebar (a folder), and a section with none is a page of its own, such as `contributing.md`
  (`makeProjectPages`). `home.md` is a plain page with the sidebar showing, not a cover.
- `tidyOutline` rewrites an outline pasted in another style (Markdown headings, a list in a list, or numbers such as
  1.1) in Site Starter's own, before `readOutline` reads it. The box itself keeps what was pasted.
- A list copied from Google Docs, Word for the web or a web page can lose its indents as plain text, so `pasteOutline` takes them from the
  formatted copy instead (all four boxes). It's used only when the plain text has no indents and every line is there.
- A list pasted into an outline box that still has its example replaces the example (`replacesExample`). A single line, or a
  paste into an edited box, goes in where the cursor is.
- The example outline is grouped like most documentation sites and the Project Documentation templates: Getting
  Started, Guides (how to do things) and Reference (what to look up), then Contributing and Changelog. Pages with common
  names get sample text (`projectSamplePages`). `_navbar.md` has the
  additional pages chosen, then the navbar links typed in; with neither it's empty, so there's no navbar.
- Home page layout's Show sections and pages as menu has Cards, 1 or 2 per row (2 at first), or A simple list (`projectList`, a line each).
  Cards puts a card for each group (to its first page) or page of its own on
  `home.md`, in Docsify-This's `card-list` layout, or `card-list-rows` with 1 per row, where icons sit beside the titles (`projectCards`). A Changelog page stays in the
  sidebar only: it's rarely where people start, and the example's other four cards make two even rows on a wide screen. Icons on the cards (a Font Awesome icon before each title, matched to its words by `cardIcon`,
  a folder for a section or file-lines for a single page when none match; in Docsify's short form at the start of the title's link, such as `[:fas fa-rocket: Getting Started](...)`, which the list's `card-icons-above`
  class shows on its own line above the title, a little larger, in the theme colour) is a sub-choice shown with the cards, on at first. Each card starts with a line matched to its title the same way (`cardLine`), or "Describe this part here."
  The list's `card-titles-plain` class (in `docsify-v5-core.css`) shows the linked titles in the heading colour; while a
  card is hovered or focused, its title is underlined and its border takes the theme colour. `<!-- {docsify-ignore} -->` keeps the card titles out of the sidebar.
- A guide's home page has the same three choices (Show sections as; 1 card per row at first, `guideSectionCards` and `guideSectionList`). The Bridge reads these lists as cards, from
  lines such as `- **[Title](page.md)** – text`, so keep that form in both.
- The Cover page step's tick box (before Home page layout, off at first) adds Docsify's own `_coverpage.md`, laid out like docsify.js.org's: a drawn
  placeholder logo (`images/logo.png`, `logoPlaceholder`), its Cover title (left empty, it's the site name without a "Docs" at the end, `defaultCoverTitle`, such as My Project for the starting My Project Docs; its `:id=` is the home page heading's, as on docsify.js.org, so a click on it goes down to the home page), the description as a
  tagline, three sample features and two buttons, with the home page below it unchanged. The buttons' names and
  addresses are optional fields (`readCoverButtons`, `coverButtons`): empty, they're Get started (down to the home
  page's heading, its Docsify id from `docsifyHeadingId`) and GitHub or Codeberg once the repository's address is
  known, so the pages are made again when it changes (`remakeWorkshopPages`).
  Docsify-This gets `coverpage=_coverpage.md`; the kit gets `coverpage: '_coverpage.md',` after its homepage line (`kitCoverPage`).
- The steps, messages and README call it "your documentation" (`siteWord`), as "your project" would mean the project itself.
- Search is always on, Previous/Next is at the end of each page, Continue reading is off, the page link starts as Edit this Page, and the
  license starts as Choose later. There are no pictures, and no move to Grav in the README (Open Publishing Space is for guides).

### Workshops

- The workshop card (kind `workshop`) uses the Open Course Starter Kit, laid out like the Docsify-This Workshop Site Template and the kit's workshop variation:
  `home.md`, `welcome.md`, `agenda.md`, `session-01.md` and on, `resources.md` and `contact.md` (Keep Going), with Workshop
  Feedback as a Quick Link. Its settings: title, description, number of sessions and titles (times are added by hand on the Agenda, which has a sample line for each), plus the
  Quick Links under More options: four rows like a course's (`readLmsLinks('workshop')`), starting with
  Workshop Feedback, which the Keep Going page links to. A row with "notes" in its name is linked from the Welcome and session
  pages (`findQuickLink`). Until its address is changed, the sidebar calls the feedback link "Add your feedback form" (`workshopLinkName`).
  A workshop of one session has no Agenda page or session number, and singular wording (`oneSession` in
  `makeWorkshopPages`). Its Home page icon step shows six icons and None at first, the rest with More icons (`showMoreIcons`). Its Search box is on at first, as a course's is; each keeps its own (`showSearchChoice`). It has no Previous/Next, as each page ends with a button to the next step.
- Each session's **Present this session** link (`presentLink`) opens it on Docsify-This in large type and dark mode. It holds
  the repository's or folder's address, so the pages are made again when that, the tab or the kind of site changes
  (`remakeWorkshopPages`). Without one, the links use YOUR-NAME and YOUR-REPO (or YOUR-WEB-ADDRESS), as the README's do.
- In the preview, a Present link opens its page in a new tab, made the same way as View it in a new tab, with the
  link's settings applied (`openPresentingTab`, `presentingCSS`), since Docsify-This can't reach unpublished pages.
- The README's Good to know says the Grav Docsify Bridge moves a workshop to Grav as an Open Course Space site, as it
  does for a course: the Bridge makes a workshop's sessions a course.

### Saving, sharing and coming back

- **Answers are kept in the browser** (localStorage, key `docsify-course-and-guide-jumpstart`). `loadAnswers()`
  reads the page's own answers before anything is filled in, so it has to run before saved or linked answers are
  applied.
- **Save a copy and Open a saved copy** keep every answer, photos, favicon and repo address included (but not the
  repository published from here), in a `<title>.site-starter.json` file (`{type: 'docsify-site-starter', answers}`).
  Opening one puts its answers in localStorage, with no published repository, and reloads, as Start over does.
  Both links are at the end of the publish card, beside Copy a setup link; Open a saved copy is also beside Start
  over, under the form's heading.
- **The site setup link** lists only the answers that differ from the page's own, as readable parameters after a `#`
  (never sent to the web server, so they stay private). It leaves out the favicon (too long), the repo address (the
  sharer's own repository) and the repository published from here.

### Publishing

- **After Publish**, the repository is kept with the answers (`published-guide` or `published-course`, with its site
  and destination). Coming back shows "Your guide is published" and Publish as a separate guide instead of a fresh Publish
  button – while the kind, tab and destination are the ones it was published with. A note under the form's heading
  then says it's published and links down to that card, as someone coming back looks there first.
- **The first edit link.** Right after publishing, the box links to the first page's Markdown file on GitHub or Codeberg
  (`firstEditNote`). A later visit leaves it out, as the form may no longer match the published pages, and so does Replace.
- **A Starter Kit on Codeberg Pages.** It shows a repository's `pages` branch, from the top, each time its webhook says the
  files changed. So the files go on a branch named `pages` (`codebergBranch`), the webhook is added before them
  (`connectCodebergPages`), and a small `index.html` at the top goes on to `docs/` (`kitZipForCodeberg`). There
  are no steps by hand (`publishButtonOnly`), as Codeberg's upload page takes 5 files at a time and a kit has about 50.
- **Your pages.** The box ends with a link to where the pages are: the repository for Docsify-This, or its `docs` folder
  for a Starter Kit.
- **Sample Quick Links.** While a course's links still go to example.edu, or a workshop's feedback link to Google Forms, a step
  says to replace them (`quickLinksStep`): in the steps by hand, or in Making it yours for people using Publish.
- **The update link.** For a repository published to GitHub from here (not one typed in by hand), the README's tips
  give its update link (`?replace=…`), and Save a copy says to open that link, then the saved file, to update it
  from another browser. Once published, "Changed the form above?" sits just below the box, with two choices that
  use the form as it is now: Update your guide (GitHub only; replaces all the files, right there, with the same checks
  and confirm step as `?replace=…`, in `updatePublishedSite`) and Publish as a separate guide (a new repository). A link
  below them downloads the files as a zip, such as to upload only the new ones.
- **Replace** (GitHub only): with `?replace=your-name/your-repo` (or `#replace=…`) in the address, Publish replaces
  every file in that repository in one commit instead of creating one. It only works on the signed-in person's own
  repository, on `main`, with a "Publish from Docsify Site Starter" commit among its latest 100. The confirm step
  starts with how many changes were made on GitHub since, and in which files (they stay in the repository's history).
  With any, its button says Replace my edits and Cancel has the focus. If the repository changes while the confirm
  step is open, nothing is replaced (`latestCheckedCommit`). Replacing a Starter Kit with
  Docsify-This switches off the repository's GitHub Pages site when it's built from `docs` (otherwise every build
  fails), and the confirm step says so.
- **Only in its own tab.** Publish only starts in Site Starter's own tab (`insideAnotherSite()`). Shown in a frame on
  another site, it offers a link to open it on its own instead, so another page can't hide it under its own
  buttons. A frame on this same site, such as `tests/check.html`'s, still publishes.

### History worth knowing

- The home page's preview card (an Embedly link) was taken out of More options on 2026-12-05. It's one line in
  `home.md`, so the download's README gives that line ready to copy, and the preview no longer draws cards.

## Conventions

### Code

- Keep code readable for junior and intermediate developers: plain steps, clear names, brief comments – plain
  if/else steps, no `??`, arrow functions or template literals.
- A page's own styles stay in its `<style>` block.
- Keep extra files in this folder, not in the Starter Kits.

### Words

- Use en dashes (–), never em dashes, in anything people read. Say "web server", never a bare "server".
- Word things positively: say what people get, not what they're spared ("publish right from your browser", not
  "no web server needed").
- Describe the projects as open source, not free. Keep "free" for accounts, hosting and icons, or to compare with the
  paid Grav Premium Helios theme.
- List Docsify before Grav, and the other Grav projects before the Grav Premium Helios ones.

### The form

- A new form field must save work that's tedious or easy to get wrong in Markdown – changes across many files, or
  tricky syntax (like the embedded styles' loader). Something typed once on one page (an instructor's name, office
  hours) stays out, so the form stays short. Optional extras go in More options.
- "Use the example" links are for Custom CSS (they fill the box from its placeholder) and Quick Links (they bring the
  sample rows back), and only show while the field is empty. Other boxes just show their example in grey, as sample
  topics or assignments could be published by mistake.

### The look

Site Starter belongs to the [Docsify and Grav Site Tools](https://tools.hibbittsdesign.org/) family, with the
converters and the Bridge: the same type and card styles. Docsify things are green, Grav things purple, the Bridge
blue. As it has its own address, its name comes first: only "by HibbittsDesign.org" is above it, as on Docsify-This,
and the link to the other tools is at the end of the page.

Many people arrive from docsify-this.net, so unlike the other tools it also looks like Docsify-This's sibling:

- the Docsify logo, and "Docsify" and the version in Docsify-This's green (#16a34a);
- its soft background, and the device's own font (system-ui, where the other tools use Public Sans);
- panels with 16px corners and a soft shadow;
- the Publish and Download buttons in its style, in a slightly darker green (#158740) so their white text meets
  WCAG AA contrast; the comments at the top of `index.html` list each green and why.
