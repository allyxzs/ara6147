# Cronista de Céu Noturno · ARA 6147

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6147/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Céu Noturno logo">

**Planeje noites claras sob as estrelas, localmente e sem pressa.** Crystal, local-first, trilingual (EN/PT/ES). Family 61xx — Vacation, Leisure & Free Time; theme: Céu Noturno & Estrelas; role: Cronista. Unique `mosaic` interface in accent #2dd4bf.

## O que faz

Planeje noites claras sob as estrelas, localmente e sem pressa. The demo is offline and deterministic: same input, same output, every time.

- A Lua é um lampião: planeje noites de céu profundo longe da lua cheia.
- Os olhos pedem vinte minutos de escuro; luz vermelha preserva a visão noturna.
- Escreva o que você viu, não só o que fotografou.
- Seu diário do céu nunca sai deste aparelho; nenhuma localização é enviada.

![Screenshot](assets/print.png)

## Como rodar

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make build    # build bin/ara6147
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:61470> — EN by default, PT/ES in the selector (preference saved). GitHub Pages serves `index.html` from `main`/root with the same trilingual page.

## Exemplo real (demo determinística)

Inputs (see `exemplo/entrada.json`):

- **Noites de observação planejadas** = `24.0`
- **Noites já aproveitadas** = `7.0`
- **Noites por mês** = `2.0`
- **Meses restantes** = `8.0`

Outputs:

- **Noites restantes**: `17.0`
- **Necessário por mês**: `2.12`
- **Noites projetadas**: `23.0`
- **Progresso até aqui (%)**: `29.17`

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

## Privacidade

Local-first and private: no account, no cloud, no telemetry, no external requests. Your leisure notes never leave this machine.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Em emergência, ligue para os serviços de emergência.
