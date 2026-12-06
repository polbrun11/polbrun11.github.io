---
title: "How Much of an AI Chip's Income Can Be Locked In?"
date: 2026-12-04

methods: ["Python", "pandas", "Bloomberg", "Polymarket data", "JavaScript"]

results:                             # the calculator's default case (H100, real-market path, 6-year life)
  - value: "58%"
    label: "of an H100's income falls in the 3 years GPU futures would cover"
  - value: "50%"
    label: "of the chip's cost still to pay off when the futures run out"
  - value: "$28,200"
    label: "of income per chip that no futures contract can lock in"

kind: "Calculator"                  # small label under the date
image: "/assets/img/projects/gpu-hedge-thumb.png"   # 16:9 picture shown beside the text
chart: "/assets/img/projects/gpu-hedge-calculator.png"
chart_caption: "Default case: an H100 rented at the Ornn index price (3 December 2026), following the chip's real price path since 2023."

demo: "/projects/gpu-hedge/"
demo_label: "Try the calculator"
article: "https://polbrun.substack.com/p/can-you-hedge-an-ai-chip"
article_label: "Read the article"
code: ""
report: ""
---
AI chips like Nvidia's H100 are rented out by the hour, and the rental price swings a lot. CME, the world's biggest futures exchange, plans to launch futures that would let chip owners fix that price up to three years ahead. But a chip is expected to earn money for about six years.

This calculator shows how much of a chip's income those futures could protect, and how much is left exposed. Pick a chip, a price path and how long the chip lasts. Built for my Substack article [*Can You Hedge an AI Chip?*](https://polbrun.substack.com/p/can-you-hedge-an-ai-chip).
