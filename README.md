# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/wzcxvip/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/wzcxvip/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks the pre-token protocols of a sealed DefiLlama snapshot by what their launch would be worth, and shows how to farm each one. 200 rows: the 40-protocol watchlist plus 160 early finds below the $50M floor. The dashboard is a static page with a sortable, filterable board, a detail view per protocol, a live-token view set aside, and a sandbox that re-ranks the board on the reader's own model constants.

## The model (radar-2)

One function scores every protocol, from the snapshot's own figures only. No name is special-cased.

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -50, +150) / 100 x 0.60)
  x (0.55 + min(age_days, 1095) / 1095 x 0.45)
  x (1 + 0.02 x min(chains, 10)) )
```

- **TVL** is the size of the business a token would claim a share of.
- **Seven-day growth** is the only momentum the snapshot carries, clamped so one wild week cannot dominate.
- **Age** is how long the protocol has run with no token; the curve flattens after three years. An unlisted age counts as 365 days.
- **Chain count** is reach: more chains means more users to reward and more places to farm, so a small breadth bonus, capped at ten chains.

A protocol is pre-token when its snapshot record carries no token at all (no market cap, no CoinGecko id, no symbol). Protocols whose token already trades are set aside with their market cap shown, never scored. A protocol on the board records no token in the snapshot; that is the record, not proof it has none. Implied value is this entry's own claim, not a price, and it does not predict whether or when a token is issued.

## Farm plans

Every row carries six concrete steps, each with a cost and a time, derived from the protocol's own record: its category decides the action, its TVL decides the capital ($60–$300), its age decides the hold (45–90 days), and its chains decide whether the plan repeats on a second chain.

## Run it

```sh
# from the repository root, with the sealed snapshot beside it
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

`main.ts` is Node 22, standard library only, nothing installed. It reads `/input/snapshot.json` by default (or `--input <file|dir>`), writes `board.json` and `data.js` to the output directory, copies `dashboard/` and `screenshots/` there, and writes `dossier.json` with the vendored library. Two runs write identical bytes.

## Layout

- `main.ts` — entrypoint: read the snapshot, score the board, write the outputs
- `lib/model.ts` — the radar-2 model, the farm plans and the board checks
- `vendor/makefun-board.ts` — the dossier writer (`buildDossier`)
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js` (no network, data from `data.js`)
- `screenshots/` — the board, a protocol detail view, a filtered view

---

Entered on [make.fun](https://make.fun/?ref=jf6qfgnd&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
