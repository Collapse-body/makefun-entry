# Token Radar — radar-2 peer-multiple model

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Collapse-body/makefun-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Collapse-body/makefun-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for [`token-radar-01` on make.fun](https://make.fun/bounty/token-radar-01). It reads the sealed DefiLlama snapshot,
ranks every rankable pre-token protocol by an implied launch value, and shows a
reader how to farm each one.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`,
`dashboard/`, `screenshots/` and `dossier.json` into the output directory.

## The model (radar-2)

Implied value is a peer multiple, not a flat TVL multiple:

- **Peer multiple** — for each category, the median market-cap / TVL of the
  tokenized protocols in that category. Each peer ratio is winsorized to
  [0.005, 5] so one outlier (for example a 400x ratio) cannot set the price.
- **Shrinkage** — the peer median is clamped to [0.04, 0.65] and shrunk toward
  the global median (about 0.20x in this snapshot) with a prior of 6 peers:
  `effective = (n * peer + 6 * global) / (n + 6)`, clamped to [0.03, 0.70].
  A category with one peer is pulled hard toward the global median; a category
  with fifteen peers is trusted on its own median.
- **Growth** — `1 + clamp(change_7d, -30, 60) / 100 * 0.5`, i.e. 0.85 to 1.30.
- **Maturity** — `0.85 + 0.15 * min(age_days, 1095) / 1095`, or 0.925 when the
  listing date is unknown. Age is time since DefiLlama first listed the
  protocol: how long it has run with no token on record.
- **Breadth** — `1 + 0.02 * min(chains - 1, 5)`, up to 1.10 for multi-chain
  protocols.

`implied = round(tvl_usd * effective * growth * maturity * breadth)`.

No protocol name is special-cased; the same function scores every row, and the
dashboard recomputes each row from the same figures and checks it against
`board.json`.

## Who is ranked

A protocol is rankable when it records no token (`mcap_usd`, `gecko_id` and
`symbol` all null) and is not a wrapped, staked or bridged derivative: its
category is not Bridge, Canonical Bridge, Liquid Staking, Liquid Restaking,
Restaked BTC or CEX, its name carries no whole word wrapped / staked /
staking, does not end in a version marker, and does not begin with an exchange
name. The watchlist (40 protocols) is the floor: every watchlist slug is
ranked, and every other rankable protocol is ranked too — 198 rows in this
snapshot. Protocols whose token already trades are set aside in a separate
Live token view with their market caps, never mixed into the ranking.

The snapshot records no token; it does not prove a protocol has none. Implied
value is this entry's own estimate, not a price and not a prediction that a
token will be issued.

## Farm plans

Each row carries six steps derived from the protocol's own category, chains,
TVL and age: the action, the capital ($50–$250 by TVL), the gas cost, the
weekly qualifying action, and the hold period (30–60 days by age).

## Dashboard

Static, no network: `dashboard/index.html`, `app.css`, `app.js` read
`data.js` written beside the page. Search, category filter, sortable columns,
a pre-token / live-token toggle, and a detail view for every protocol with
its peer breakdown and farm plan.
