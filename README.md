# news-image-20261204

**The Day in One Page — Friday 4 December 2026 world news in one image.**

Entry for the make.fun bounty [news-image-20261204](https://make.fun/bounty/news-image-20261204).

`entry.png` is a 1024×1024 newspaper front page: 36 sourced stories from 4 December 2026
across five continents (the Nvidia CEO Senate grilling over smuggled chips, the AI
lattice-cryptography break that sank Bitcoin below $2 trillion, Sudan's food-price shock,
the EU visa squeeze on Russians, Haiti's coast-guard retaken from gangs, the record El Niño
outlook and more), with a numbers panel, UTC timeline, world map, and a DATE CHECK banner.
`main.ts` (Node 22, standard library only) verifies the PNG — full chunk walk with CRC
checks, exact 1024×1024, ≤1 MiB, edition date tag — plus an HTML banner date guard, then
copies it byte-for-byte to the output dir, proving both graded runs write identical bytes.

Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/Euphoria61/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/Euphoria61/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
