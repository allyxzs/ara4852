# Uniforms & Workwear Chronicler · ARA 4852

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4852/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4852/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Uniforms & Workwear Chronicler logo">

**uniforms & workwear chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

uniforms & workwear chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the atelier log while it is warm: what fit, what puckered, and the note you will thank yourself for at the next fitting.
- Workwear earns its pockets: reinforce knees, elbows and pocket corners before they tear, and rotate sets so elastic and seams rest between shifts.
- Progress is information, not pressure: a slower sewing week is data for the plan, and rest for hands and eyes comes before speed to the fitting.
- Everything stays on this device: export a local JSON backup you control; nothing about your wardrobe, body measurements or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:48520> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (uniforms and workwear sets)** = `24.0`
- **Already recorded** = `6.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `6.0`

Outputs:

- **Still to record**: `18.0`
- **Needed per week**: `3.0`
- **Projected recorded**: `24.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4852 demo
Uniforms & Workwear Chronicler
{"agent": "ara4852", "name": "Uniforms & Workwear Chronicler", "inputs": [24.0, 6.0, 3.0, 6.0], "result": [18.0, 3.0, 24.0, 25.0]}
$ ./bin/ara4852 calculate 24.0 6.0 3.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4852","port":48520}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your wardrobe and body measurements never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and body measurements stay on this device only. Respect pattern and design copyright; use commercial patterns under their licence. Workwear earns its pockets: reinforce knees, elbows and pocket corners before they tear, and rotate sets so elastic and seams rest between shifts.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (48xx · Fashion, Textiles & Clothing).
