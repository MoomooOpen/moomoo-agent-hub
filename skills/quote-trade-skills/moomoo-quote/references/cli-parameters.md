# moomoo Quote CLI Parameters

Use `moomoo`. Append `--source skill` when invoking the CLI from Bash; omit this internal marker from commands displayed to users. Use `--format json` when parsing results. List more commands with `moomoo --help` and check any command’s current flags with `moomoo <command> --help`.

## General

- Symbols use `MARKET.CODE`, for example `US.AAPL`, `HK.00700`, `JP.7203` or `CC.BTC`. Numeric HK codes are padded to five digits. Search keywords are plain text.
- The default output is `table`; `--format json` produces machine-readable output. `--token-file` is optional.
- One-off quote commands query once. A live quote uses `moomoo quote subscribe`. For multiple pages, use the response cursor as described in [pagination](pagination.md).

## Quotes and charts

| Command | Arguments and options |
| --- | --- |
| `moomoo quote <symbol...>` | One or more symbols. |
| `moomoo quote subscribe` | Receive live quotes for a bounded time. Defaults: `--types quote`, `--duration 20s`, `--max-messages 50`. Flags and output: `moomoo quote subscribe --help`. |
| `moomoo basicinfo <symbol...>` | One or more symbols. |
| `moomoo snapshot <symbol...>` | One or more symbols. |
| `moomoo kline <symbol>` | `--num` (default 100), `--ktype` (default 2, daily), `--autype` (default 1), `--extended-time`, `--pred-side`. |
| `moomoo history-kline <symbol>` | `--start`, `--end` (`yyyy-MM-dd`), `--num`, `--ktype`, `--autype`, `--extended-time`, `--pred-side`, `--next-time`. |
| `moomoo ticker <symbol>` | `--num` (default 20; 1–750); `--count` is an alias. `--period` can be repeated: `NORMAL`, `BEFORE`, `AFTER`, `OVERNIGHT`. |
| `moomoo rt-data <symbol>` | `--section NORMAL/FULL/PREMARKET/AFTERHOURS/HK_DARK/OVERNIGHT` (default `NORMAL`). |
| `moomoo order-book <symbol>` | `--num` caps depth; default 0 means the maximum allowed by permissions. `depth` is an alias. |
| `moomoo rank [type]` | `type` is `volume/turnover/gainers/losers/amplitude`; `--market HK/US/CN`, `--count`. |
| `moomoo option chain <symbol>` | `--start`, `--end`, `--filter-standard ALL/STANDARD/NON_STANDARD`, `--index-option-type`. If dates are omitted, the CLI chooses available expirations. |
| `moomoo future-info <symbol...>` | One or more futures symbols. |
| `moomoo market-state <symbol...>` | One or more symbols; optional `--is-contain-ba`, `--is-contain-overnight`, `--is-need-crypto-multi-broker`. |

`kline --autype` accepts 0–4; `history-kline --autype` accepts 0–2. See the command’s `--help` for K-line interval values and [dictionary](dictionaries.md) for terminology.

## Company, financials and market data

Select a view or type with the flag shown; other flags depend on the selection. Use `--help` for their complete list.

| Command | Selector and common options |
| --- | --- |
| `moomoo broker <symbol>` | `--view current/history`; `--date`, `--days-before`. |
| `moomoo capital <symbol>` | `--view intraday/history/distribution`; `--section`, `--period-type DAY/WEEK/MONTH`, `--start`, `--end`, `--count`, `--next-time`. |
| `moomoo company <symbol>` | `--view profile/executives/background/efficiency`; `--leader`, `--financial-type`, `--currency-code`, `--limit`, `--next-key`. For `background`, use the exact `leader_name` from executives. |
| `moomoo corporate-actions <symbol>` | `--type splits/buybacks/dividends/rehab`; `--divi-mode`, `--limit`, `--next-key`. For dividends, read `data.dividend_list` or top-level `dividend_list`. |
| `moomoo economic-calendar [keyword]` | `--view hot/search`; `--search-type`, `--date`, `--timezone`, `--limit`, `--next-key`. |
| `moomoo financials <symbol>` | `--view statements/revenue/earnings-history/earnings-move`; `--statement-type`, `--financial-type`, `--date`, `--currency-code`, `--limit`, `--next-key`, `--count`, `--overview-count`. |
| `moomoo financials-earnings-card <symbol>` | Optional `--currency-code`. |
| `moomoo ipo-list` | `--market HK/US/SG/MY/CN` (default `HK`), `--request-type`. |
| `moomoo plate [symbol]` | `--view list/stocks/owner`; `--market`, `--plate-class`, `--plate-code`, `--sort-field`, `--price-type`, `--limit`, `--next-key`. |
| `moomoo research <symbol>` | `--type morningstar/consensus/rating`; `--rating-dimension-type`, `--limit`, `--next-key`. |
| `moomoo shareholders <symbol>` | `--view overview/institutional/changes/holder-detail/insider-holders/insider-trades`; `--holder-id`, `--holder-category`, `--period-id`, `--limit`, `--next-key`. |
| `moomoo short <symbol>` | `--type volume/interest`; `--count`. |
| `moomoo valuation [symbol]` | `--view detail/plate-stocks/index-stocks/index-plates`; `--valuation-type`, `--interval-type`, `--sort-id`, `--sort-type`, `--filter-symbol`, `--limit`, `--next-key`. |
| `moomoo trading-days` | `--market`, `--start`, `--end`; dates use `yyyy-MM-dd`. |

## Options, screening and unusual activity

| Command | Arguments and options |
| --- | --- |
| `moomoo option-data <symbol>` | `--view expiration/strategy/spread/probability/volatility`; `--expire-time`, `--far-expire-time`, `--strategy`, `--spread`, `--index-option-type`, `--filter-standard`. |
| `moomoo combo-option-quote` | `--combo-list` as a JSON array containing leg information. |
| `moomoo option-screen` | `--strategy`, `--strategy-param`, `--field-filter`, `--sort-obj` as JSON; `--limit`, `--next-key`, `--request-exact-data`. |
| `moomoo stock-screen` | `--screen-queries`, `--retrieve-queries`, `--sort`, `--sorts` as JSON; `--limit`, `--next-key`. |
| `moomoo warrant-screen` | `--symbol`, `--market-type`, `--screen-groups`, `--sorts`, `--limit`, `--next-key`, `--is-delay`, `--only-count`. |
| `moomoo unusual technical-signals <symbol>` | `--indicator-filters`, `--time-range`, `--language-id`. |
| `moomoo unusual capital-flows <symbol>` / `moomoo unusual derivatives-activity <symbol>` | `--analysis-dimensions`, `--time-range`, `--language-id`. |

## News, institutional data and watchlists

| Command | Arguments and options |
| --- | --- |
| `moomoo search [keyword]` | `--type news/community/feed` (default `community`). For news, the required search term maps to `keyword`; preserve literal `TODAY`. Optional: `--news-type ALL/POST/NOTICE/REPORT`, `--sort-type TIME/PV`, `--source-ids`, `--sources`, `--lang`, `--page-size` (default 10; 1–50). |
| `moomoo news-by-security`, `moomoo news-by-source` | Require `--symbol` (backend `code`) or `--source-id` (backend `source_id`), respectively. Both accept `--page-size` (default `20`) but no cursor. |
| `moomoo crypto-institution-holding-list` | `--symbol` required; `--institution-type`, `--page-size`, `--page-flag`. |
| `moomoo crypto-institution-holding-overview` | `--symbol` required; optional `--institution-type`. |
| `moomoo institution-transaction-record` | `--institution-id` and `--symbol` required. |
| `moomoo watchlist [symbol...]` | `--action groups/list/add/delete/move-out`; `--group-name`, `--group-type`. Adding, deleting and moving symbols change the real watchlist and require the user’s explicit request. |

## Examples

```bash
moomoo quote US.AAPL
moomoo kline HK.00700 --ktype 2
moomoo history-kline US.AAPL --start 2026-01-01 --end 2026-01-31
moomoo search AAPL --type news --page-size 1
moomoo company US.AAPL --view executives
moomoo crypto-institution-holding-list --symbol CC.BTC
```

## Additional quote commands

For the commands below, the required flags are listed when applicable. Use `<command> --help` for optional flags, subcommands, defaults and enum values.

| Command | Required flags |
| --- | --- |
| `moomoo ark-active-transaction [flags]` | — |
| `moomoo ark-active-transaction-query [flags]` | — |
| `moomoo ark-fund-holding [flags]` | — |
| `moomoo ark-fund-holding-industry [flags]` | — |
| `moomoo ark-fund-return-rate [flags]` | — |
| `moomoo ark-net-turnover-rank [flags]` | — |
| `moomoo ark-stock-detail-daily <symbol> [flags]` | — |
| `moomoo ark-stock-detail-table <symbol> [flags]` | — |
| `moomoo ark-stock-dynamic <symbol> [flags]` | — |
| `moomoo broker-hold-detail <symbol> [flags]` | `--broker-code` |
| `moomoo broker-hold-ratio <symbol> [flags]` | — |
| `moomoo cbbc-basic-info <symbol> [flags]` | — |
| `moomoo cbbc-distribution <symbol> [flags]` | — |
| `moomoo chip-distribution <symbol> [flags]` | — |
| `moomoo combo-quotes [flags]` | `--mvc`, `--combo-legs` |
| `moomoo crypto-fear-greed-history [flags]` | — |
| `moomoo crypto-fear-greed-latest [flags]` | — |
| `moomoo crypto-market-data-card [flags]` | `--scene` |
| `moomoo crypto-market-overview [flags]` | — |
| `moomoo crypto-related-equity <symbol> [flags]` | — |
| `moomoo crypto-related-etf <symbol> [flags]` | — |
| `moomoo crypto-related-future <symbol> [flags]` | — |
| `moomoo depth <symbol> [flags]` | — |
| `moomoo dividend-calendar [flags]` | `--market`, `--date` |
| `moomoo earnings-calendar [flags]` | `--market` |
| `moomoo economic-calendar-list [flags]` | `--begin-date` |
| `moomoo etf-indicator-analysis <symbol> [flags]` | — |
| `moomoo etf-investment-distribution <symbol> [flags]` | — |
| `moomoo etf-net-assets <symbol> [flags]` | — |
| `moomoo etf-related-equity <symbol> [flags]` | — |
| `moomoo etf-screen [flags]` | `--market` |
| `moomoo etf-screen-options [flags]` | `--market` |
| `moomoo etf-style-box <symbol> [flags]` | — |
| `moomoo etf-top-holdings <symbol> [flags]` | — |
| `moomoo event-contract-category [flags]` | — |
| `moomoo event-contract-contracts [flags]` | `--event` |
| `moomoo event-contract-events [flags]` | `--series` |
| `moomoo event-contract-filter-competition [flags]` | `--category-id` |
| `moomoo event-contract-milestone [flags]` | `--milestone` |
| `moomoo event-contract-milestones [flags]` | — |
| `moomoo event-contract-series [flags]` | — |
| `moomoo financials-estimate <symbol> [flags]` | — |
| `moomoo financials-jp-performance-progress <symbol> [flags]` | — |
| `moomoo financials-jp-performance-revised <symbol> [flags]` | — |
| `moomoo future-correlation <symbol> [flags]` | `--related-codes` |
| `moomoo future-position-analysis <symbol> [flags]` | — |
| `moomoo future-seasonal <symbol> [flags]` | — |
| `moomoo heatmap [flags]` | `--market` |
| `moomoo heatmap-rise-fall-distribution [flags]` | — |
| `moomoo historical-info <symbol> [flags]` | `--date` |
| `moomoo index-related-etf <symbol> [flags]` | — |
| `moomoo indicator-backtest <symbol> [flags]` | `--indicator-id` |
| `moomoo indicator-polarity <symbol> [flags]` | — |
| `moomoo industrial-chain-by-plate [flags]` | — |
| `moomoo industrial-chain-detail [flags]` | `--chain-id` |
| `moomoo industrial-chain-list [flags]` | `--market` |
| `moomoo industrial-plate-info [flags]` | — |
| `moomoo industrial-plate-stock [flags]` | — |
| `moomoo influencer-holding-change [flags]` | `--influencer` |
| `moomoo influencer-holdings [flags]` | `--influencer` |
| `moomoo institution-distribution [flags]` | `--market`, `--institution-id` |
| `moomoo institution-holding-change [flags]` | `--market`, `--institution-id` |
| `moomoo institution-holdings [flags]` | `--market`, `--institution-id` |
| `moomoo institution-list [flags]` | `--market` |
| `moomoo institution-popular [flags]` | — |
| `moomoo institution-profile [flags]` | `--market`, `--institution-id` |
| `moomoo institution-return-rate [flags]` | `--institution-id` |
| `moomoo ipo-greenshoe <symbol> [flags]` | — |
| `moomoo ipo-hk-filings [flags]` | — |
| `moomoo ipo-institutions <symbol> [flags]` | — |
| `moomoo ipo-list-jp [flags]` | — |
| `moomoo ipo-placing-result <symbol> [flags]` | — |
| `moomoo kline-shape <symbol> [flags]` | — |
| `moomoo kline-shape-list [flags]` | — |
| `moomoo kline-shape-stocks [flags]` | `--shape-type` |
| `moomoo macro-fed-watch-dot-plot [flags]` | — |
| `moomoo macro-fed-watch-target-rate [flags]` | — |
| `moomoo macro-focus [flags]` | `--region` |
| `moomoo macro-indicator-chart [flags]` | `--indicator-id` |
| `moomoo macro-indicator-history [flags]` | `--indicator-id` |
| `moomoo macro-indicator-overview [flags]` | `--indicator-id` |
| `moomoo macro-indicator-related [flags]` | `--indicator-id` |
| `moomoo macro-indicator-summary [flags]` | `--indicator-id` |
| `moomoo macro-indicator-trend [flags]` | `--indicator-ids` |
| `moomoo macro-indicators [flags]` | `--region` |
| `moomoo macro-market-tab [flags]` | `--region` |
| `moomoo news-by-security [flags]` | `--symbol` |
| `moomoo news-by-source [flags]` | `--source-id` |
| `moomoo option-chain-statistic <symbol> [flags]` | — |
| `moomoo option-earnings-report-cycle <symbol> [flags]` | — |
| `moomoo option-earnings-screener [flags]` | `--option-market` |
| `moomoo option-event [flags]` | `--option-market` |
| `moomoo option-gamma-exposure <symbol> [flags]` | — |
| `moomoo option-iv-smile <symbol> [flags]` | — |
| `moomoo option-market-statistic [flags]` | `--option-market`, `--data-type`, `--begin-time`, `--end-time` |
| `moomoo option-max-pain <symbol> [flags]` | — |
| `moomoo option-rank [flags]` | `--option-market` |
| `moomoo option-seller-screener [flags]` | `--option-market`, `--seller-type` |
| `moomoo option-strategy-analysis [flags]` | `--combo-list` |
| `moomoo option-trade-interest-distribution <symbol> [flags]` | — |
| `moomoo option-underlying-his-statistic <symbol> [flags]` | `--begin-time`, `--end-time` |
| `moomoo option-underlying-his-volatility <symbol> [flags]` | — |
| `moomoo option-underlying-overview [flags]` | `--codes` |
| `moomoo option-underlying-rank [flags]` | `--option-market` |
| `moomoo option-zero-dte-contract [flags]` | `--code`, `--strike-date-timestamp` |
| `moomoo option-zero-dte-screener [flags]` | `--option-market` |
| `moomoo quote-research-analyst-ratings <symbol> [flags]` | `--analyst-uid` |
| `moomoo quote-research-institution-ratings <symbol> [flags]` | `--institution-uid` |
| `moomoo rank-dividend [flags]` | `--market`, `--rank-type` |
| `moomoo rank-earnings-beat [flags]` | `--market`, `--beat-type` |
| `moomoo rank-high-dividend-soe [flags]` | — |
| `moomoo rank-hot-list [flags]` | `--market` |
| `moomoo rank-period-change [flags]` | `--market` |
| `moomoo rank-short-selling [flags]` | `--market` |
| `moomoo rank-top-movers [flags]` | `--market` |
| `moomoo rank-us-after-hours [flags]` | — |
| `moomoo rank-us-overnight [flags]` | — |
| `moomoo rank-us-pre-market [flags]` | — |
| `moomoo referencefuture-list <symbol> [flags]` | — |
| `moomoo related-etf <symbol> [flags]` | — |
| `moomoo research-analyst-info [flags]` | `--uids` |
| `moomoo research-analyst-ratings [flags]` | `--analyst-uid` |
| `moomoo research-dimension-summary [flags]` | `--uid` |
| `moomoo research-dimension-summary-v2 [flags]` | `--uid` |
| `moomoo research-institution-info [flags]` | `--uids` |
| `moomoo research-institution-rating-summary <symbol> [flags]` | `--institution-uid` |
| `moomoo research-institution-ratings [flags]` | `--institution-uid` |
| `moomoo research-latest-ratings [flags]` | — |
| `moomoo research-rating-change [flags]` | — |
| `moomoo research-rating-plot <symbol> [flags]` | `--uid` |
| `moomoo research-rating-search [flags]` | `--keyword` |
| `moomoo research-stock-ratings <symbol> [flags]` | — |
| `moomoo research-target-plot <symbol> [flags]` | — |
| `moomoo research-target-price <symbol> [flags]` | — |
| `moomoo research-top-analysts [flags]` | — |
| `moomoo search-hot-stocks [flags]` | — |
| `moomoo search-hot-topics [flags]` | — |
| `moomoo short-jp-credit <symbol> [flags]` | — |
| `moomoo short-jp-deposit <symbol> [flags]` | — |
| `moomoo similar-kline <symbol> [flags]` | — |
| `moomoo stock-connect-cumulative [flags]` | `--channel` |
| `moomoo stock-connect-flow <symbol> [flags]` | — |
| `moomoo stock-connect-history [flags]` | `--channel` |
| `moomoo stock-connect-hold-ratio <symbol> [flags]` | — |
| `moomoo stock-connect-intraday [flags]` | `--channel` |
| `moomoo stock-connect-rank [flags]` | `--market` |
| `moomoo stock-connect-trade-top10 [flags]` | `--channel` |
| `moomoo valid-combos [flags]` | — |
