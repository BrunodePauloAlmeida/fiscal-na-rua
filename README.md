# Fiscal na Rua

**Patrol routes for parking enforcement in Rio: a team orienteering engine with time windows and uncertain rewards, solved exactly on small cases and with proved bounds city-wide, on the real street network with generated demand.**

Illegal parking is the most common complaint on Rio's 1746 service line: about 190,000 reports in 2025 alone, peaking late in the morning on weekdays. Inspectors cannot be everywhere. Where should each team go, in what order and at what time, so that the most violations are caught and the most complaints answered while they still matter? Fiscal na Rua is the engine that plans those patrols.

## The hard problem

1. **The street network as a routing graph.** Real Rio streets (from the City's master data), with one-way rules, travel times on foot and by car, and segments grouped into patrol areas.
2. **Uncertain, time-dependent rewards.** A violation on a street at a given hour is worth something only while it lasts. Demand is a seeded model of arrivals and durations by street and hour. It is generated with its shape set only from public aggregate counts per year, bairro and hour of the week; no individual reports are used.
3. **Team orienteering with time windows.** Choose routes for several teams over a shift to maximise expected value, with shift length, breaks and team bases. The problem is NP-hard. It is solved exactly by branch-and-price on small instances and by adaptive large neighbourhood search on full districts, with column-generation upper bounds to report the gap.
4. **Re-planning during the shift.** When new complaints arrive, routes are updated within seconds without sending teams back and forth.
5. **Evaluation by simulation.** A separate simulator draws actual violations and complaints from the demand model and replays each plan. It measures catches, answered complaints and time to response against fixed beats and nearest-complaint dispatch.
6. **A planning page.** Routes on the map by shift, with the expected and simulated results.

## How it is checked

- Branch-and-price is compared with brute force on tiny instances.
- Every heuristic route carries an upper bound and passes an independent feasibility checker.
- Plans are compared in the separate simulator with common random numbers and confidence intervals.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

- **Streets and areas:** from the City of Rio de Janeiro's open master data (Data.Rio, public BigQuery project `datario`, `dados_mestres`).
- **Demand:** made up. A generator produces violations and complaints, using only published aggregate counts (per year, bairro and hour of the week) to set its overall shape.
- **What is not used:** no 1746 request rows are uploaded, stored or used.

This is a personal project, not for or derived from work for the City.

## Rules this project follows

- No real request records; generated demand only.
- No machine learning: integer programming, column generation, heuristics and simulation.
- Every route passes the feasibility checker and carries a bound.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, HiGHS (`highspy`), FastAPI and a TypeScript map page.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
