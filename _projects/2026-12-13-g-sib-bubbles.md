---
title: "The World's 29 Most Important Banks"
date: 2026-12-13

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
article: "https://polbrun.substack.com/p/why-the-worlds-biggest-banks-shrink"
article_label: "Read the article"
code: ""
report: ""
---
Each year, global regulators name the banks whose failure would shake the whole financial system. Today there are 29, and each must hold extra capital as a safety cushion, called a surcharge: the more important the bank, the higher the surcharge.

This chart shows all 29, sized by what they own (total assets) and coloured by their surcharge. You can group them by region or by surcharge level. The biggest bank, China's ICBC, doesn't face the highest surcharge: JPMorgan does, because size is only one of five things regulators score.
