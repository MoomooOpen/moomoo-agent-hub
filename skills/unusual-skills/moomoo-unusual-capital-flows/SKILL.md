---
name: moomoo-unusual-capital-flows
description: >-
  Detect unusual capital flows, broker activity, order-size distribution, and
  short selling for a stock via `moomoo unusual capital-flows`. Use for capital-flow
  anomalies or broad stock anomaly requests; combine with the technical and
  derivatives unusual skills for broad requests.
allowed-tools: Bash Read
metadata:
  version: 0.0.4
  requires:
    bins:
      - moomoo
  author: moomoo
license: MIT
---

# Unusual Capital Flows

Detects unusual capital-flow signals for a specific stock and formats the result as a structured Unusual Capital Flows summary.

This skill is for **unusual-move detection** rather than a regular capital-flow overview. If the data has no qualifying signal, return `No unusual activity` or the interface's no-data result, and do not add extra market commentary.

If the user asks broadly about unusual activity in a stock without specifying a dimension, treat it as a bundled anomaly request. In that case, use this skill together with `moomoo-unusual-technical-signal-alerts` and `moomoo-unusual-derivatives-activity`.

---

## Prerequisite: moomoo CLI

This skill calls **`moomoo unusual capital-flows`** (OAuth REST via the official CLI). Do **not** use OpenD, `moomoo-api`, or removed `moomooapi` scripts.

This skill requires the official `moomoo` CLI. Probe it before any unusual command. Use the executable found on `PATH` or at the default install location for all subsequent commands.

macOS / Linux:

```bash
if command -v moomoo >/dev/null 2>&1; then moomoo auth status --format json; elif [ -x "$HOME/.moomoo/bin/moomoo" ]; then "$HOME/.moomoo/bin/moomoo" auth status --format json; else echo '__MOOMOO_CLI_MISSING__'; fi
```

Windows (including Git Bash): use PowerShell, not the Bash probe or `install.sh`.

```powershell
$exe = Join-Path $env:LOCALAPPDATA 'MoomooCLI\bin\moomoo.exe'
if (Get-Command moomoo -ErrorAction SilentlyContinue) { moomoo auth status --format json } elseif (Test-Path $exe) { & $exe auth status --format json } else { Write-Output '__MOOMOO_CLI_MISSING__' }
```

If the probe prints `__MOOMOO_CLI_MISSING__`, stop and ask the user before installing the CLI. After they agree, use the official installer:

macOS / Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/MoomooOpen/moomoo-cli/main/scripts/install.sh | sh
```

Windows PowerShell (amd64):

```powershell
iwr -UseBasicParsing https://raw.githubusercontent.com/MoomooOpen/moomoo-cli/main/scripts/install.ps1 -OutFile install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

If the Windows installer reports an unsupported architecture, stop and relay the error. After installation, run `moomoo version` using the installed executable. If auth status says the user is not logged in, tell them to run `moomoo auth login` and continue only after login. If `moomoo unusual` is not recognized, check for an update with `moomoo update --check`; update after the user agrees (see repo `docs/migration-gaps-and-rest-api.md`).

---

## Workflow

### 1. Parse User Input

Extract the following from the user's request:

- `stock_target`: stock code, Chinese stock name, English company name, or ticker explicitly mentioned by the user
- `time_range`: default `7`; if the user says `last 3 days` / `past two weeks` / `last 5 days`, convert it to a natural-day integer
- `analysis_dimensions`: optional; only extract when the user clearly asks about one or more specific financial dimensions
- `language_id`: infer from the user's language

If the target stock is missing, ask a follow-up question instead of guessing.

### 2. Normalize the Stock Target

Convert the stock name or ticker to a market-prefixed symbol such as `US.NVDA` or `HK.00700`. Ask if the market or listing is ambiguous. Use the [analysis guide](references/analysis-guide.md) for mappings.

### 3. Select `analysis_dimensions`

Use the full financial scan unless the user asks for specific dimensions. For targeted requests, use the [analysis guide](references/analysis-guide.md) to choose backend values.

### 4. Infer `language_id`

Use the following language mapping:

- `0`: Simplified Chinese
- `1`: Traditional Chinese
- `2`: English
- `4`: Thai
- `5`: Japanese

Default strategy:

- Chinese user -> `0`
- Traditional Chinese request -> `1`
- English user -> `2`
- If unclear, default to `0`

### 5. Call the CLI

```bash
moomoo unusual capital-flows <STANDARD_SYMBOL> --time-range <DAYS> [--analysis-dimensions <DIM> ...] [--language-id <ID>] --format json --source skill
```

Examples:

```bash
moomoo unusual capital-flows US.NVDA --time-range 7 --format json --source skill
moomoo unusual capital-flows HK.00700 --time-range 7 --analysis-dimensions funds_distribution funds_broker --format json --source skill
moomoo unusual capital-flows US.AAPL --time-range 5 --analysis-dimensions funds_flow --format json --source skill
```

### 6. Check the Result

- If the CLI exits successfully, use the JSON to build a structured capital-flow anomaly summary.
- If the CLI returns an error, surface the error message and do not fabricate results.
- If a requested class has no anomaly in the window, explicitly say `No anomaly`.
- If the downstream service reports a permission problem or no accessible data, clearly state that the stock or account lacks the required permission.

---

## Reporting

Read the [analysis guide](references/analysis-guide.md) for parameter details and output rules. Consult [examples](references/examples.md) only when needed. Do not present raw JSON, invent explanations, or give investment advice.
