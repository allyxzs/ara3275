# Candle & Soap Making Project Planner · ARA 3275

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans how much wax and oils a candle & soap making project needs, with waste allowance and cost.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans how much wax and oils a candle & soap making project needs, with waste allowance and cost. The demo is offline and deterministic: same input, same output, every time.

- Measure twice, cut once: check the gross figure before ordering.
- The waste allowance covers offcuts, defects and one honest mistake.
- Round up to whole units: suppliers rarely split a unit for you.
- Keep leftovers labelled; they become the next small project.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:32750> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Pieces to make** = `12.0`
- **Material per piece (yield units)** = `0.35`
- **Waste allowance (%)** = `4.0`
- **Price per unit of wax and oils** = `11.5`

Outputs:

- **kg to buy**: `5.0`
- **Material cost**: `57.5`
- **Gross material (yield units)**: `4.2`
- **Bench hours**: `6.0`

```console
$ ./bin/ara3275 demo
Candle & Soap Making Project Planner
{"agent": "ara3275", "name": "Candle & Soap Making Project Planner", "inputs": [12.0, 0.35, 4.0, 11.5], "result": [5.0, 57.5, 4.2, 6.0]}
$ ./bin/ara3275 calculate 12.0 0.35 4.0 11.5 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3275","port":32750}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a planning aid, not a substitute for bench experience: yields, waste and prices are your inputs, and real material varies. Check critical figures against a test piece before committing expensive stock. Currency is unitless — use your own.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
