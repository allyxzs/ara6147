# Cronista de Cielo Nocturno · ARA 6147

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Cielo Nocturno logo">

**Planifica noches despejadas bajo las estrellas, localmente y sin prisa.** Crystal, local-first, trilingual (EN/PT/ES). Family 61xx — Vacation, Leisure & Free Time; theme: Cielo Nocturno y Estrellas; role: Cronista. Unique `mosaic` interface in accent #2dd4bf.

## Qué hace

Planifica noches despejadas bajo las estrellas, localmente y sin prisa. The demo is offline and deterministic: same input, same output, every time.

- La Luna es una lámpara: planifica noches de cielo profundo lejos de la luna llena.
- Los ojos piden veinte minutos de oscuridad; la luz roja preserva la visión nocturna.
- Escribe lo que viste, no solo lo que fotografiaste.
- Tu diario del cielo nunca sale de este dispositivo; ninguna ubicación se envía.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make build    # build bin/ara6147
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:61470> — EN by default, PT/ES in the selector (preference saved). GitHub Pages serves `index.html` from `main`/root with the same trilingual page.

## Ejemplo real (demo determinista)

Inputs (see `exemplo/entrada.json`):

- **Noches de observación planificadas** = `24.0`
- **Noches ya disfrutadas** = `7.0`
- **Noches por mes** = `2.0`
- **Meses restantes** = `8.0`

Outputs:

- **Noches restantes**: `17.0`
- **Necesario por mes**: `2.12`
- **Noches proyectadas**: `23.0`
- **Progreso hasta aquí (%)**: `29.17`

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

## Privacidad

Local-first and private: no account, no cloud, no telemetry, no external requests. Your leisure notes never leave this machine.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. En una emergencia, llama a los servicios de emergencia.
