# Hongyu Xia

[English homepage](https://xiahy23.github.io/) · [中文主页](https://xiahy23.github.io/zh.html)

GitHub Pages serves the root of `main`. Edit `index.html` and `zh.html` together. Both use `site.css` and the same portrait. No build step is required.

To preview the site, run `python -m http.server 8000 --bind 127.0.0.1` from this directory and open [localhost](http://127.0.0.1:8000/).

## 2027-01-01

The homepage lists academic affiliations, research interests, education and honors in English and Chinese. Links below the portrait lead to email, GitHub and X. The introduction outlines the research focus on the limits of robotic hands. A single news item highlights the team’s silver medal in Power Tool Assembly at the 2026 World Humanoid Robot Games.

The design uses plain HTML, local assets and one stylesheet. Local Chromium checks covered both languages, narrow and wide layouts, portrait loading, contact destinations and language switching. The retired subpage and its assets now return HTTP 404 in local tests.

## 2027-01-02

Both pages include a teaching assistant section between Education and Selected Honors. The Fall 2026 Calculus A(2) English section links to Prof. Xiaoling Guo’s faculty profile.

Both homepages list each award year for the National Scholarship (2024, 2025, 2026) and the Huang Yicong Scholarship (2025, 2026). Local Chromium checks passed in English and Chinese at nine viewport widths from 320 to 1280 pixels.

Robotics and Engineering Competitions replaces News. The new section follows Teaching Assistant Experience and lists the World Humanoid Robot Games, the Embodied AI Challenge and the Electronic Design Competition. Selected Honors retains five entries. Local checks verified order, awards, dates and no duplicates in both languages across nine widths.

Each competition now lists team size and personal contributions, including on-site integration, debugging and troubleshooting at the World Humanoid Robot Games. Both languages match the approved preview. Layout and navigation checks passed at nine viewport widths.

Competition descriptions now start collapsed. Each summary shows the event, date, award and team size. Native HTML details elements support independent expansion without JavaScript. Local Chromium checks covered both languages, pointer and keyboard controls, and narrow and wide layouts.

Research now follows the introduction on both pages. The ongoing Heuristic Learning project lists its title and authors without links or media. Local tests verified author order, visibility, and the absence of project links in both languages. Layout checks passed at nine widths.
Both homepages now use the same illustrated portrait. Experience lists the BIGAI and ManuPraxRobotics internships, including the change of advisor at BIGAI. Local Chromium checks passed in both languages at nine viewport widths. The new portrait loads and the retired image path returns HTTP 404 locally.

The bilingual [HL field notes](https://xiahy23.github.io/blog/hl-sponge/) and [Chinese article](https://xiahy23.github.io/blog/hl-sponge/zh.html) are linked between Research and Experience. The article includes the public code archive, a shared frame slider for two independent clips, and the trial selection notes. The two pages share one stylesheet and five local images. Local browser checks passed in both languages at 320, 375, 390, 768 and 1280 pixels, including navigation, replay, expandable notes and image loading.

Both homepages now place Blog directly after the introduction and omit the separate Research section. Select the title to read the article or the subtitle and circular arrow to expand its one-sentence summary. Local browser checks passed at six viewport widths from 320 to 1280 pixels, including keyboard, pointer, article links and independent competition disclosures.

Both [English](blog/hl-sponge/index.html#contributions) and [Chinese](blog/hl-sponge/zh.html#contributions) field notes credit Hongyu Xia and Pengkun Wei for building the system together and Siyuan Huang for advising the project. The four days cover HL experiments and debugging on the existing system. Local Chromium checks covered the byline and layout at seven widths from 320 to 1280 pixels, plus contribution text, links, language switching and the replay slider in both languages.

The [English](index.html#education) and [Chinese](zh.html#education) education sections now show GPA and rank below the degree. Local Chromium checks confirmed the figures fit on one line at seven widths from 320 to 1280 pixels.
