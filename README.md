# Hongyu Xia

[English homepage](https://xiahy23.github.io/) · [中文主页](https://xiahy23.github.io/zh.html)

GitHub Pages serves the root of `main`. Edit `index.html` and `zh.html` together. Both use `site.css` and the same portrait. No build step is required.

To preview the site, run `python -m http.server 8000 --bind 127.0.0.1` from this directory and open [localhost](http://127.0.0.1:8000/).

## 2027-01-01

The homepage lists academic affiliations, research interests, education and honors in English and Chinese. Links below the portrait lead to email, GitHub and X. The News section describes the team’s silver medal in Power Tool Assembly at the 2026 World Humanoid Robot Games and the roles of the control software and the operator.

The design uses plain HTML, local assets and one stylesheet. Local Chromium checks covered both languages, narrow and wide layouts, portrait loading, contact destinations and language switching. The retired subpage and its assets now return HTTP 404 in local tests.
