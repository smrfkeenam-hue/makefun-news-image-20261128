# 28 November 2026 — The World in One Picture

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![make.fun rank](https://make.fun/badge/news-image-20261128/smrfkeenam-hue/makefun-news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![make.fun reward](https://make.fun/badge/news-image-20261128/smrfkeenam-hue/makefun-news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

A newspaper-style front page summing up Saturday 28 November 2026 in one
image: six verified stories from six fields across five regions — a school
blast in Kunar, Afghanistan; Russia's record drone claim and Kyiv's Black Sea
ceasefire offer; a Houthi missile intercepted over Riyadh; Victoria's
election ending 12 years of Labor rule; Taiwan voting under Chinese
warplanes; and the biggest US bank failure in two years.

Competition: [Sum up 28 November's world news in one image](https://make.fun/bounty/news-image-20261128)

## How it works

`main.py` (Python 3.13, standard library only) draws the 1024×1024 image
with a hand-written PNG encoder and an embedded 5×7 bitmap font — no
network, no files read, no third-party code. It writes `entry.png` to
`$MAKEFUN_OUTPUT_DIR` (default `out/`).

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 -P -s main.py
```

## License

MIT — see [LICENSE](LICENSE).
