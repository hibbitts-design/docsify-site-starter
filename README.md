# Docsify Site Starter

**Docsify Site Starter** is a free web app that gets you started on a guide, textbook or course as portable Markdown files. Answer a few questions, see the result take shape in a live preview, then download a zip that's ready to fill in and publish on GitHub, Codeberg or elsewhere.

**Try it:** [docsify-site-starter.hibbittsdesign.org](https://docsify-site-starter.hibbittsdesign.org/)

## What You Get

- **A guide or textbook** – a cover, sections and pages, read from start to finish, with an optional Preface and a Glossary, built on the [Docsify Open Publishing Starter Kit](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit)
- **A course** – weekly pages or modules, a schedule and a syllabus, built on the [Docsify Open Course Starter Kit](https://github.com/hibbitts-design/docsify-open-course-starter-kit)
- **Course dates and assignments** – each week's dates, a break week, and assignments with due dates on their week's page and in the schedule
- **Two ways to publish** – as plain Markdown files shown with [Docsify-This](https://docsify-this.net), the simplest to look after, or as a complete Starter Kit site on GitHub Pages or Codeberg Pages, with its own web address and style. Pages can move from one to the other later
- **Ready for your LMS** – links in the sidebar, an optional Schedule whose links go to your LMS's modules, and extra styles for embedded pages, such as a different font, size and colour inside Canvas or Moodle
- **Math and diagrams** – LaTeX math and Mermaid diagrams, always available in Docsify-This and ready to enable in a Starter Kit
- **Step-by-step publishing help** – for GitHub or Codeberg, right below the download
- **Pick up where you left off** – save a copy of your setup and open it on another computer, or share it as a link

Everything runs in your browser – nothing you add is uploaded.

## Running It Yourself

It's a single web page (`index.html`) with no web server code. The live preview doesn't work from a `file://` page, so serve the folder instead:

```bash
python3 -m http.server 8790
```

Then open http://localhost:8790/. The Starter Kits are read from their latest releases on jsDelivr.

To check that the downloads are still right, open http://localhost:8790/tests/check.html – every line should say "passed".

## Credits

Uses [Tailwind CSS](https://tailwindcss.com), [JSZip](https://stuk.github.io/jszip/) and [Coloris](https://github.com/mdbassit/Coloris) (all MIT licence).

## License

MIT – see [LICENSE](LICENSE). By [Paul Hibbitts](https://hibbittsdesign.org).
