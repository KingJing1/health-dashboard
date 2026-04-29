# health-dashboard

Turn an Apple Health daily-summary CSV into trends, interpretation, and a two-week prescription — single-file, browser-local, no upload.

导入数据，看见趋势，理解自己。

![landing](./assets/readme1.png)
![dashboard](./assets/readme2.png)
![charts](./assets/readme3.png)

## What This Does

**health-dashboard** reads a daily-summary CSV exported from Apple Health and renders a single-page panel: a composite score, recovery vs. output balance, sleep × resting-heart-rate scatter, multi-metric correlations, and concrete two-week suggestions. Everything happens in your browser. No backend, no account, no upload.

It exists because raw Apple Health data is technically available but rarely actionable. The native app shows numbers; this one shows what the numbers mean — whether you're recovering enough, whether your output is real or compensatory, whether your body is trending younger or quietly aging faster.

### Key Features
- **Composite score** — recovery and output blended on a 0–100 scale, weighted from Walker, Attia, WHO movement guidelines, and the Whoop Healthspan paper
- **Recovery × output map** — every day is a dot, upper-right is the destination
- **Sleep regression** — sleep duration vs. resting heart rate, with the recommended 7–9h band drawn in
- **Centenarian Decathlon view** — VO2 Max, strength reserves, bone density, balance, projected against your last decade of life
- **Two-week prescription** — small adjustments you can actually keep, instead of three-day overhauls
- **Shareable snapshot** — a one-card export, with or without your numbers
- **Local-only** — CSV parsed in the browser via FileReader. No `fetch`, no server, no telemetry.

## Installation

Open `index.html` in a browser. That's it.

```bash
open index.html
# or, if you prefer a local server
python3 -m http.server 8000
```

## Usage

The landing page offers three paths:

| Path | What you do |
|---|---|
| Demo | Click **用示例数据体验** — see every feature with synthetic data |
| AI conversion | Export the Apple Health ZIP from your iPhone, hand it to Claude or ChatGPT with the bundled prompt, get a CSV back |
| Direct CSV | Use Health Auto Export (iOS) and upload the file directly |

Expected CSV columns: `date, steps, sleep_h, rhr, active_kcal, exercise_min, stand_h, hrv, vo2max`. Missing values are fine — leave them blank.

Tip: if you've never seen your own data charted past Apple's 30-day window, run a full year. The annual view is where the stories actually appear.

## Files

```
health-dashboard/
├── index.html         # the entire app — HTML, CSS, JS in one file
├── assets/            # README screenshots
├── README.md
├── LICENSE
└── .gitignore
```

## Philosophy

1. **Data should translate into agency, not anxiety** — a dashboard that only shows numbers is a stricter version of the original problem. This one tries to end on a recommendation, not a chart.
2. **Healthspan over lifespan** — the goal isn't to live longer, it's to still be capable at 80. Attia's Centenarian Decathlon framing is built into the panel because it changes which numbers matter.
3. **Local by default** — health data is the most sensitive data most people own. A useful tool should be answerable to that fact, not just compliant with it.
4. **Small enough to keep** — the prescriptions are deliberately modest. A two-week change you actually finish beats a three-day overhaul that collapses.

## License

All Rights Reserved — view and study the source freely; redistribution, modification, mirror deployment, or substantially-similar derivative work requires written permission from the author.

## Author

[@一龙小包子](https://x.com/KingJing001) · 关心 AI，更关心人类
