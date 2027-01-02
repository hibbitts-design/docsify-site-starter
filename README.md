# Docsify Site Starter

[![View as web page](https://docsify-this.net/images/view-as-web-page.svg)](https://docsify-this.net/?basePath=https://raw.githubusercontent.com/hibbitts-design/docsify-site-starter/HEAD&homepage=README.md&sidebar=true&searchbox=true)

**Docsify Site Starter** is an open-source web app that sets up your own guide, textbook, course, project documentation or workshop website. Answer a few questions, see it take shape in a live preview, then publish it to GitHub or Codeberg right from your browser (a free GitHub or Codeberg account is all you need) – or download it for your own web server – ready for your content. Your pages stay plain Markdown files, with room to grow and the freedom to leave.

**Try it:** [docsify-site-starter.net](https://docsify-site-starter.net/)

## What You Get

- **A guide or textbook** – a cover, sections and pages, read from start to finish, with an optional Preface and a Glossary, built on the [Docsify Open Publishing Starter Kit](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit)
- **Project documentation** – for a software project, open-source tool, initiative or any other project: a home page, groups of pages in the sidebar and search, in the style of [docsify.js.org](https://docsify.js.org), with an optional cover page, also built on the Docsify Open Publishing Starter Kit
- **A course** – weekly pages or modules, a schedule and a syllabus, built on the [Docsify Open Course Starter Kit](https://github.com/hibbitts-design/docsify-open-course-starter-kit)
- **Course dates and assignments** – each week's dates, and assignments with due dates on their week's page and in the schedule
- **A workshop** – session pages, an agenda, a welcome page and resources for a workshop from one session to a few days, also built on the Docsify Open Course Starter Kit
- **Two ways to publish** – as plain Markdown files shown with [Docsify-This](https://docsify-this.net), the simplest to look after, or as a complete Starter Kit site on GitHub Pages, Codeberg Pages or your own web server, with its own web address and style. Pages can move from one to the other later
- **Ready for your LMS** – links in the sidebar, an optional Schedule whose links go to your LMS's modules, and extra styles for embedded pages, such as a different font, size and colour inside Canvas or Moodle
- **Math and diagrams** – Mermaid diagrams everywhere, and LaTeX math always available in Docsify-This and ready to enable in a Starter Kit
- **Publish to GitHub or Codeberg in one step** – sign in and Site Starter creates the repository, and your site is live on Docsify-This, or on GitHub Pages or Codeberg Pages for a Starter Kit; or follow the step-by-step help for GitHub, Codeberg or your own web server
- **Pick up where you left off** – save a copy of your setup and open it on another computer, or share it as a link

Everything runs in your browser – nothing you add is uploaded unless you choose Publish to GitHub or Codeberg, which sends your site's files straight to your new repository.

## What's Kept Private and What's Counted

- **Your setup and pictures stay in your browser**, and in any copy you save or setup link you share, until you publish.
- **Publishing sends your site's files** to your own public repository on GitHub or Codeberg.
- **Visits to Site Starter itself are counted with Google Analytics** – including when someone starts using the form, and the links they choose there, which can include your published site's address. What you type in the form isn't sent.
- **The sites you make have no analytics** unless you add your own.

## Updating a Published Site

To update a site that Site Starter published on GitHub, choose **Update your guide** (or course, documentation or workshop) below the published box, or add `?replace=` and your repository's name to Site Starter's address (`#replace=` works too):

```
https://docsify-site-starter.net/?replace=your-name/your-repo
```

With your setup open – in the same browser, or from **Open a saved copy** – make your changes and choose **Replace on GitHub**. Site Starter replaces every file in that repository with your site's latest files, in one commit, and your site updates within a few minutes.

- **It replaces only your own repositories** that Site Starter published, on their `main` branch.
- **You confirm first.** Site Starter says how many changes were made in the repository since it last published, such as pages edited on GitHub. Those are replaced too, and stay in the repository's history.
- **Starter Kit or Docsify-This.** Replacing a Docsify-This site with a Starter Kit switches GitHub Pages on, and replacing a Starter Kit with Docsify-This switches its GitHub Pages site off, as Docsify-This shows your site instead. Either way your site gets a new address, so you're asked first – then update any links to it, such as in your LMS.
- **Keep going.** Change anything after replacing and the **Replace on GitHub** button comes back, ready to update your site again.
- **New pictures may take a moment.** Your browser can keep its saved copy of a picture, such as a cover or banner in your old colour, for up to 10 minutes – reload with Shift held down to see the new one.
- **A shared site setup link always creates a new repository**, so someone else's setup can't replace your site.
- **Replacing works with GitHub** for now.

## How Signing In Works

Publish to GitHub or Codeberg uses **OAuth**, the standard way to let an app do one job for you without giving it your password.

- **You sign in on GitHub's or Codeberg's own page**, in a popup. Site Starter never sees your password.
- **You're asked to allow it.** GitHub asks to let Site Starter create public repositories. Codeberg asks for full access to your account – it has no narrower choice – and Site Starter uses it only to create the new repository.
- **It does one job.** Site Starter creates one new public repository with your site's files – or, when updating a site, replaces the files in the repository you named – and nothing else.
- **Its access doesn't last.** GitHub's access is cancelled as soon as publishing ends. Codeberg's ends within an hour.
- **You can remove it any time** in GitHub's [Authorized OAuth Apps](https://github.com/settings/applications) or Codeberg's [Applications](https://codeberg.org/user/settings/applications) settings. GitHub explains more in [Authorizing OAuth apps](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/authorizing-oauth-apps).

For the technically curious: GitHub's sign-in passes once through a small page on tools.hibbittsdesign.org (`github-publish/` in the [grav-converters](https://github.com/paulhibbitts/grav-converters) repository) without being saved. Codeberg's goes straight between your browser and Codeberg (`codeberg-return.html` here).

## Running It Yourself

It's a single web page (`index.html`) – its only web server piece is the GitHub sign-in page mentioned above. The live preview doesn't work from a `file://` page, so serve the folder instead:

```bash
python3 -m http.server 8790
```

Then open http://localhost:8790/. The Starter Kits are read from their latest releases on jsDelivr.

To check that the downloads are still right, open http://localhost:8790/tests/check.html – every line should say "passed".

For how it works, what it relies on in each Starter Kit and what to keep in mind when changing it, see
[MAINTAINING.md](MAINTAINING.md).

## Credits

Uses [Tailwind CSS](https://tailwindcss.com), [JSZip](https://stuk.github.io/jszip/) and [Coloris](https://github.com/mdbassit/Coloris) (all MIT licence), plus [fake-indexeddb](https://github.com/dumbmatter/fakeIndexedDB) (Apache 2.0 licence) for search in the preview.

## License

MIT – see [LICENSE](https://github.com/hibbitts-design/docsify-site-starter/blob/main/LICENSE). By [Paul Hibbitts](https://hibbittsdesign.org).
