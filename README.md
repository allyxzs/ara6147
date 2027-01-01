# Night Sky Chronicler · ARA 6147

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Night Sky Chronicler logo">

**Plan clear nights under the stars, locally and calmly.** Crystal, local-first, trilingual (EN/PT/ES). Family 61xx — Vacation, Leisure & Free Time; theme: Stargazing & Night Sky; role: Chronicler. Unique `mosaic` interface in accent #2dd4bf.

## What it does

Plan clear nights under the stars, locally and calmly. The demo is offline and deterministic: same input, same output, every time.

- The Moon is a lamp: plan deep-sky nights away from full moon.
- Eyes need twenty dark minutes; a red light keeps your night vision.
- Write down what you saw, not only what you photographed.
- Your sky diary never leaves this device; no location is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make build    # build bin/ara6147
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:61470> — EN by default, PT/ES in the selector (preference saved). GitHub Pages serves `index.html` from `main`/root with the same trilingual page.

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Stargazing nights planned** = `24.0`
- **Nights already enjoyed** = `7.0`
- **Nights per month** = `2.0`
- **Months left** = `8.0`

Outputs:

- **Nights left**: `17.0`
- **Needed per month**: `2.12`
- **Projected nights**: `23.0`
- **Progress so far (%)**: `29.17`

```console
$ ./bin/ara6147 demo
Night Sky Chronicler
{"agent":"ara6147","name":"Night Sky Chronicler","inputs":[24.0, 7.0, 2.0, 8.0],"result":[17.0, 2.12, 23.0, 29.17]}
$ ./bin/ara6147 calculate 24.0 7.0 2.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6147","port":61470}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Export/import are local JSON files you control.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your leisure notes never leave this machine.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. In an emergency, call the emergency services.
