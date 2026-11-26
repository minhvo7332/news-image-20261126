# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/minhvo7332/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/minhvo7332/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

Thursday 26 November 2026: 35 stories, 6 continents, one front page and a map v1

A single image summing up the world's news of Thursday 26 November 2026,
drawn as a newspaper front page. The masthead carries the date and the
story count; the lead is Trump unveiling new tariffs on 14 trading
partners, with the tariff rates charted; a Thanksgiving storm slams the
Northeast; a plotted world map sits beside them; three illustrated
features follow (the Nasdaq's 3.8% plunge, Shenzhou-24 carrying the
first Pakistani astronaut, police freeing 20 hostages in Cartagena);
then a dense grid of 29 further stories. 35 stories in all, across six
continents (North and South America, Europe, Africa, Asia, Oceania).

## Run it

```sh
python3 main.py
```

## Building it

```sh
python3 draw_image.py   # paints entry.png (1024x1024, deterministic)
python3 main.py         # copies entry.png to $MAKEFUN_OUTPUT_DIR
```

`main.py` only copies the baked-in bytes, so repeated runs are
byte-identical. The drawing is pure Pillow; the delivery program is
standard library only. No network, no randomness, no model calls ($0).

## Stories in the picture

- Lead (1–2): Trump unveils new tariffs on 14 partners (20% cap on
  China, 15% on the EU, Japan and South Korea); a Thanksgiving storm
  slams the Northeast, Macy's parade postponed, 4,500+ flights delayed.
- Features (3–5): Nasdaq plunges 3.8% as AI sells off, Nvidia -8%
  intraday, GDP revised up to 4.3%; Shenzhou-24 carries the first
  Pakistani astronaut to Tiangong; police free 20 hostages in
  Cartagena after a 17-hour supermarket siege.
- Grid (6–35): Russia's own figures put its Ukraine war dead near
  500,000; the EU's 22nd sanctions package; the Solomon Islands–
  Australia security treaty; the Mississippi plane crash (six dead);
  the Cairo tanker fire (30 dead); Sudan drone strikes (19 civilians);
  the Gaza strike; Bangladesh's 36% garment wage rise; Lebanon's
  second airport; Ramaphosa's court win; the MoD writing to 100,000
  reservists; North Korea expelling a Swiss diplomat; the Indonesia
  gold mine flood (nine dead); Malaysia suing Google for $146m;
  Anthropic below its $83 IPO price; CrowdStrike buying Zscaler for
  $43.9bn; BepiColombo reaching Mercury; the asteroid-defence crater;
  Gukesh drawing Sindarov; Andy Taylor's death at 65; Canada's
  inflation line; Petrobras' $122bn plan; Colombia's peace accord at
  ten years; Venezuela's $237.5bn debt; Ireland's neutrality fight;
  France's mineral independence; Poland's airspace alarm; Tempus
  buying Personalis for $600m; India's 6,000 new IIT tech seats.
- Map: Washington, New York, Mississippi, Cartagena, Caracas, London,
  Brussels, Cairo, Khartoum, Gaza, Dhaka, Beijing, Jiuquan and Honiara
  plotted.

## Date discipline

Every fact was checked against reporting dated Thursday 26 November
2026 (Reuters, AP, BBC, European Commission, US Bureau of Economic
Analysis, NOAA, national press). Items first reported late on 25
November in the West but carried as the day's news in 26 November
morning press are worded as reported, not as happening today. Nothing
from earlier reporting is presented as 26 November news.

## Verification

- `draw_image.py` run twice produces identical bytes.
- `main.py` run three times produces identical bytes.
- entry.png digest: sha256:e47e617f108ce7d41c8aed8189d2ca71571d6d58b5b1c14e540ee647f147f53a
- entry.png size: 182,527 bytes (1024x1024 PNG, under the 1 MiB cap).

---

<sub>Entered on [make.fun](https://make.fun/?ref=vtp8qmbj&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
