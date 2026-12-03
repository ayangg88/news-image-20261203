# news-image-20261203 — The World in One Day

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/ayangg88/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

Sum up 3 December's world news in one image — a make.fun bounty entry.

## The image

A clean newspaper front page for **Thursday 3 December 2026**, drawn with
Python (PIL) and shipped as a single 1024×1024 PNG. Big masthead names the
day; the lead story is the death of Warren Buffett, aged 96; eight further
stories fill a clear two-column grid, each with its own drawn scene and a
short legible label; a ticker at the foot names three more stories of the day.

Stories in the image (all happened or first reported on 3 December 2026):

- **Lead — Warren Buffett dies aged 96.** Legendary investor and
  philanthropist; tributes led by Barack Obama and Bill Clinton.
- **Kim Jong Un arrives in Beijing** — first state visit to China, by
  armoured train at Xi Jinping's invitation.
- **Russian strikes hit Kyiv** — civilians killed, an opera house hit, the
  German embassy damaged; Rubio warns the war risks spreading.
- **Magnitude 7.5 quake off Alaska** — tsunami warning after the Aleutian
  Islands quake; a 6.8 quake also rattles southern Mexico.
- **China tested a space weapon** — the Pentagon confirms an in-orbit
  weapon test in October.
- **Michael Caine dies aged 93** — legendary British actor.
- **Israeli strike kills two MSF staff** at a Gaza clinic; a UN report also
  says Israel committed war crimes in Lebanon.
- **EU boards a 'shadow fleet' ship** — a suspected Russian vessel in the
  Arabian Sea.
- **Sinner to have knee surgery** — Jannik Sinner doubtful for the
  Australian Open.
- **Also:** Pantone names 'Aqua Splash' its 2027 Colour of the Year; OpenAI
  countersues Apple; a bus crash in Myanmar kills at least 24.

Every scene is drawn, not photographed. Every fact is as reported on the day;
nothing is invented and no speculation is shown as fact.

## The program

`main.py` (Python 3.13, standard library only) verifies `entry.png` is a
whole 1024×1024 PNG of at most 1 MiB and copies it to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`), printing its
SHA-256. It runs with no network and writes identical bytes on every run.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Referral

Built with make.fun — referral code `ye9vf8mj`.

## License

MIT — see [LICENSE](LICENSE).
