# moomoo Quote Pagination

Quote commands return one page unless otherwise specified. Use `--format json`, keep filters unchanged, and pass returned cursors back exactly. Use the command’s `--help` to see which cursor flag it accepts.

- `--next-key`: commonly takes `pagination.next_key`. If `has_more` is present, stop when it is false.
- `--page-flag`: used by commands such as `crypto-institution-holding-list`. Read `pagination.page_flag` or the endpoint's `page_flag`. If `completed` is present, stop when it is true.
- `--next-time`: used by `history-kline` and `capital --view history`. Prefer `data.next_time`, then `pagination.next_time` or top-level `next_time`; use `extra.next_time` only if a legacy response exposes it. For `history-kline`, a nonzero millisecond cursor takes precedence over `--end`.
- `etf-screen` uses `--offset` and `--limit` (default `20`), not a returned cursor. Start at offset `0` and advance to the next range with filters and sorting unchanged.
- Follow the specific response’s cursor and completion fields. If more pages are indicated but the cursor is missing, invalid or repeated, stop and report the inconsistency.
- `--limit`, `--count`, `--num` and `--page-size` control the number of results; they are not cursors.

Examples:

```bash
moomoo shareholders US.AAPL --view changes --limit 30 --format json
moomoo shareholders US.AAPL --view changes --limit 30 --next-key '<pagination.next_key>' --format json
moomoo crypto-institution-holding-list --symbol CC.BTC --page-flag '<pagination.page_flag>' --format json
moomoo history-kline US.AAPL --num 20 --format json
moomoo history-kline US.AAPL --num 20 --next-time '<data.next_time>' --format json
```
