# Pol Brun Martí — portfolio website

Personal portfolio for Pol Brun Martí, CFA (MSc Finance, Bayes Business School, London). Built with Jekyll; hosted free on GitHub Pages (repo polbrun11/polbrun11.github.io) at the custom domain https://polbrun.com (bought at Porkbun; DNS: 4 A records to 185.199.108-111.153 + www CNAME to polbrun11.github.io).

## About the owner
- Not technical with websites. Explain everything in plain English, step by step, no jargon.
- Works in finance / quantitative research.

## Hard rules
- Exactly 4 pages: About (home, `/`), Research, Projects, Contact. Don't add pages.
  - Planned (Dec 2026): he may later add a 5th **Photography** tab (vintage-camera photos, a curated 12–20, placed last or before Contact) once Projects/Research have more content. Only build it when he asks and supplies the photos.
- Use only real information from his files or messages. Never invent content, results or numbers. If something is missing, ask.
- **No CV download** and **no phone number** anywhere on the site. `CV.pdf` and `Headshot.PNG` are private originals: they're excluded in `_config.yml` and `.gitignore` and must stay that way.
- No dissertation on the site.
- His Substack is the personal one, https://substack.com/@polbrun. Don't mention or credit "Meridian Research" anywhere.
- Make a git commit (checkpoint) each time something works.

## Design preferences (decided Dec 2026)
- Colour scheme (Dec 2026): **bold orange `#ff8a1f` only for the sticky menu bar and the first view** (About hero; the title block on other pages), as a full-width band. **Everything below is pure white `#ffffff`** (he tried warm off-white `#f5f2ec` first). All text is near-black `#0b0a08`; divider lines are see-through black. The orange must be one even shade (no glows or tints). He rejected a softer apricot. Paragraphs use weight 400. Earlier tried: black/white monochrome, black with amber, full-page orange.
- He rejected mint green ("tacky") and the "code/terminal" look (monospace labels, `~/paths`, `$ commands`). Don't reintroduce them.
- Layout: **"Editorial"**, like a magazine profile: big serif headlines, photo beside the name, thin divider lines, lots of space.
- Font: he wants **Neue Haas Grotesk** everywhere (no serif). It is a paid font, so the stack is "Neue Haas Grotesk Display/Text Pro" (only shows if licensed, e.g. via Adobe Fonts) → "Helvetica Neue" (built into Apple devices, its direct descendant) → "Inter Tight" (free Google font for Windows/Android). Headlines weight 500, tight letter-spacing. Earlier rejected: Instrument Serif, then Source Serif + Roboto.
- All text is one colour (no grey text); hierarchy comes from size and weight.
- Header name shows as "[Pol Brun Martí]". Menu tabs show brackets around the current page and on hover (no underline). The brackets are his personal mark; the [P] icon matches.
- His name always reads on one line as **"Pol Brun Martí, CFA"**, never with CFA on a separate line.
- Animations matter a lot to him. Keep them smooth and quiet: headline lines rise into place, the photo unveils, content fades up on scroll, lines draw across, underlines slide in on hover, soft fades between pages. Always respect `prefers-reduced-motion`.
- Must look good on phones (no sideways scrolling; checked at 375px wide).
- Tone of written copy: humble and accurate.
- About page must stay **synthesised**: short intro, then one-line rows (name, role, one-sentence summary, years) for Experience and Education, two Highlights, and one compact Tools / Languages / Interests strip. No long bullet lists. High school and volunteering were dropped (they are still in CV.pdf).

## How the site is organised
- `_config.yml`: name, contact links (GitHub is empty until he creates an account; Contact then shows "In progress").
- `_data/about.yml`: all About-page content (from his CV).
- `_research/*.md`, `_projects/*.md`: one file per item, made by copying `_templates/*-template.md`. Projects page shows "In preparation." while `_projects` is empty.
- `HOW-TO-UPDATE.md`: beginner guide for him.
- Maths: KaTeX, loaded on Research and Projects (`math: true`); write `$$ ... $$`.
- Layout `_layouts/default.html`, styles `assets/css/style.css`, animations `assets/js/site.js`.
- GitHub Pages builds Jekyll 3.x, so avoid Jekyll 4-only Liquid filters (e.g. `remove_last`).

## Local preview
Jekyll 3.10 is installed via Homebrew Ruby:
`export PATH=/opt/homebrew/opt/ruby/bin:/opt/homebrew/lib/ruby/gems/4.0.0/bin:$PATH && jekyll serve --port 4000`
The desktop preview launcher can't read the Desktop folder, so start the server from the shell; `.claude/launch.json` only attaches to http://localhost:4000.
