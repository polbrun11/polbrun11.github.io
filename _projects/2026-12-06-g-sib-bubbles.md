---
title: "The 29 Banks in the Photo"
date: 2026-12-06

methods: ["Python", "pandas", "SEC XBRL data", "JavaScript"]

results:                             # from the 29 banks' filings, end-2025 (FSB reporting dates)
  - value: "$78tn"
    label: "of total assets held by the 29 global systemically important banks"
  - value: "$7.6tn"
    label: "held by ICBC, the biggest of them"
  - value: "1"
    label: "bank in the top surcharge bucket: JPMorgan, the fifth biggest"

kind: "Interactive chart"                  # small label under the date
image: "/assets/img/projects/gsib-bubbles-thumb.png"   # 16:9 picture shown beside the text
chart: "/assets/img/projects/gsib-bubbles.png"
chart_caption: "The 29 G-SIBs, sized by total assets and coloured by capital surcharge. FSB 2026 list, end-2025 data."

demo: "/projects/g-sibs/"
demo_label: "Explore the chart"
article: ""
article_label: "Read the article"
code: ""
report: ""
---
Once a year, regulators take a photo of the world's 29 most important banks, and it sets how much extra capital each must hold. This interactive chart shows who is in the photo: one bubble per bank, sized by total assets and coloured by surcharge. Switch between all 29, by region and by surcharge bucket.

Size is only one of five things the score counts, so the biggest bank, ICBC, doesn't pay the highest surcharge: JPMorgan does.
