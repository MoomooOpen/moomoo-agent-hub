# moomoo Quote Pagination

Quote commands return one page unless otherwise specified. Use `--format json`, keep filters unchanged, and pass returned cursors back exactly. Use the command’s `--help` to see which cursor flag it accepts.

- `--next-key`: commonly takes `pagination.next_key`. If `has_more` is present, stop when it is false.
- `--page-flag`: commonly takes `pagination.page_flag`. If `completed` is present, stop when it is true.
- `--next-time`: used by `history-kline` and `capital --view history`. For `history-kline` it is a millisecond timestamp and takes precedence over `--end`.
- Follow the specific response’s cursor and completion fields. If more pages are indicated but the cursor is missing, invalid or repeated, stop and report the inconsistency.
- `--limit`, `--count`, `--num` and `--page-size` control the number of results; they are not cursors.

Examples:

```bash
moomoo shareholders US.AAPL --view changes --limit 30 --format json
moomoo shareholders US.AAPL --view changes --limit 30 --next-key '<pagination.next_key>' --format json
moomoo crypto-institution-holding-list --symbol CC.BTC --page-flag '<pagination.page_flag>' --format json
```
