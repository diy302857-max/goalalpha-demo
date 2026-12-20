# GoalAlpha — Football Pricing Research Terminal (Demo)

[中文说明](README.zh-CN.md)

GoalAlpha is a football (soccer) match-pricing research project. It compares
model probabilities against market prices, tracks where they diverge, and
records every research position in an auditable ledger so results can be
reviewed after the fact — wins and losses alike.

This repository contains **only the offline demo**: a single self-contained
HTML file (`index.html`) with synthetic data. Open it in any browser; no
build step, no server, no network calls.

## What's in the demo

- **Matches** — fixture list with model probabilities (home / draw / away),
  tier tags, search, filters, and a compact grid view.
- **Match detail** — five markets (1X2, handicap, half-time/full-time,
  correct score, total goals), each option showing model probability,
  observed price, a value line, and expected value.
- **Compare** — model probability vs. prediction-market price over time,
  with a divergence matrix and an interactive chart probe.
- **Ledger** — simulated research positions with stake caps, settlement,
  closing-line value (CLV), and an equity curve.
- **Report** — settled/unsettled summary, attribution by league, and risk
  notes that state plainly when a sample is too small to compute a metric.

All fixtures, prices, volumes, orders, and ledger entries in the demo are
**synthetic**, generated locally in the page. They are not real matches,
real prices, or real income.

## Method in brief

See [docs/method-overview.md](docs/method-overview.md). In short: de-vigged
market prices form a baseline, a Poisson goal model produces score-line
distributions, probabilities are shrunk toward the market before any value
judgement, and positions are sized under hard per-match and per-day caps.
The production model, its parameters, and its data pipelines are **not**
part of this repository.

On a 10,930-match historical benchmark the underlying approach recorded a
log loss of 0.9654, in line with the closing market. That is a calibration
result, not a promise of profit; closing-line value has not yet been shown
to be positive, and the project says so openly.

## Responsible use

This is a research tool. It does not sell lottery tickets, place bets,
accept stakes, handle betting funds, or guarantee any outcome. Nothing here
is investment or betting advice. 18+ only where applicable.

## License

The demo code in this repository is released under the [MIT License](LICENSE).
That license covers only the files in this repository. It does not cover the
GoalAlpha production system, model, parameters, data, or brand, which remain
proprietary.
