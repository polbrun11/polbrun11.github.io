# How to update your website

Everything you'd ever want to change lives in plain text files. You never need to touch the design.

| I want to change…                     | Open this file                     |
|---------------------------------------|------------------------------------|
| A research paper / article            | a file in the `_research` folder   |
| A quant project                       | a file in the `_projects` folder   |
| Anything on the About page            | `_data/about.yml`                  |
| Email, LinkedIn, GitHub, Substack     | `_config.yml`                      |
| My photo                              | replace `assets/img/headshot.jpg`  |

## Add a new research paper

1. Open the `_templates` folder and copy `research-template.md`.
2. Paste the copy into the `_research` folder.
3. Rename it to the date and a few words, e.g. `2027-03-15-volatility-and-rates.md`.
4. Open it and fill in the parts between the quotes: title, date, summary, link.
5. Got a PDF? Put it in `assets/papers/` (create the folder the first time) and write its name in the `pdf:` line, e.g. `pdf: "/assets/papers/volatility-and-rates.pdf"`.

6. Got a cover picture (like the Substack illustration)? Put it in `assets/img/research/` and write its name in the `image:` line. It shows as a small picture to the right of the title.

The newest paper appears at the top automatically.

## Add a new quant project

Same idea, with `project-template.md` and the `_projects` folder. You can fill in:

- **what it does**: the short text at the bottom of the file
- **methods**: e.g. `["Python", "pandas", "GARCH"]`
- **results**: a few key numbers. Only ever put real results here.
- **chart**: an image in `assets/img/projects/`
- **code**: your GitHub link
- **demo**: a page where people can try the project, e.g. `/projects/gpu-hedge/`, with **demo_label** as the button text
- **article**: a link to a Substack article about it

Any part you leave empty (`""`) is simply hidden. The "In preparation" note disappears as soon as the first project exists.

## Maths formulas

Write formulas between double dollar signs: `$$ \mu = \frac{1}{n}\sum r_i $$`. They're displayed properly on the site.

## Add your GitHub later

Open `_config.yml` and paste your link between the quotes on the `github:` line, e.g. `github: "https://github.com/yourname"`. "In progress" on the Contact page becomes a real link.

## Rules of thumb

- Keep the quotes `"..."`, the dashes `-` and the spaces at the start of lines exactly as they are. That's how the site reads the files.
- Once the site is online, every change you save to GitHub goes live by itself within about a minute.
- The easiest way of all: open Claude Code in this folder and say *"add this paper"* and attach the PDF or link.
