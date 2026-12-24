# Sim Trading CLI Parameters

Use the high-level `moomoo sim ...` commands for simulated trading. The `sim-trade-*` endpoint names are not CLI commands.

## Global conventions

- Simulated trading requires OAuth. Check `moomoo auth status --format json` before authenticated commands.
- `--account` takes a simulated trading account ID (`acc_id`) from `accountId` in `moomoo sim account list` output. Select the account explicitly when one is needed.
- Symbols use `MARKET.CODE`, such as `HK.00700` and `US.AAPL`. The CLI normalizes `HK.700` to `HK.00700`. Resolve bare symbols and legacy forms such as `700.HK` before use.
- All commands accept the global `--format table|json` option. The default is `table`; use `--format json` when parsing the response.
- Historical orders use `--next-key`. Pass the previous response's `pagination.next_key` unchanged.
- `--start` and `--end` use Unix timestamps in microseconds.
- Simulated orders change the simulated account. Resolve the account, market, symbol, side, quantity, order type, price, and order ID as applicable before placing, modifying, or canceling an order.

## Command overview

| CLI command | BFF ID | API | Purpose |
| --- | --- | --- | --- |
| `moomoo sim account list` | `sim_trade.account_list` | `GET /api/v1.0/sim-trade/accounts` | List available simulated accounts. |
| `moomoo sim account funds` | `sim_trade.cash_info` | `GET /api/v1.0/sim-trade/{acc_id}/cash-info` | Get cash, assets, buying power, and profit or loss. |
| `moomoo sim position` | `sim_trade.position_list` | `GET /api/v1.0/sim-trade/{acc_id}/positions` | Get simulated positions. |
| `moomoo sim order list` | `sim_trade.order_list` | `GET /api/v1.0/sim-trade/{acc_id}/orders` | Get current simulated orders. |
| `moomoo sim order history` | `sim_trade.history_order_list` | `GET /api/v1.0/sim-trade/{acc_id}/history-orders` | Get historical orders with time filters and pagination. |
| `moomoo sim order max-qty <symbol>` | `sim_trade.max_buy_sell` | `GET /api/v1.0/sim-trade/{acc_id}/max-buy-sell` | Get maximum buy, sell, short-sell, and related quantities. |
| `moomoo sim order buy <symbol> <qty>` | `sim_trade.input_order` | `POST /api/v1.0/sim-trade/{acc_id}/orders` | Place a simulated buy order. |
| `moomoo sim order sell <symbol> <qty>` | `sim_trade.input_order` | `POST /api/v1.0/sim-trade/{acc_id}/orders` | Place a simulated sell order. |
| `moomoo sim order place <qty>` | `sim_trade.input_order` | `POST /api/v1.0/sim-trade/{acc_id}/orders` | Place an order with `--symbol` and `--side`. |
| `moomoo sim order modify <order-id>` | `sim_trade.modify_order` | `POST /api/v1.0/sim-trade/{acc_id}/orders/{order_id}/modify` | Change a simulated order. |
| `moomoo sim order cancel <order-id>` | `sim_trade.cancel_order` | `POST /api/v1.0/sim-trade/{acc_id}/orders/{order_id}/cancel` | Cancel a simulated order. |

## Enums and defaults

### Market

The CLI maps market strings to backend numeric values.

| CLI value | API `market` | Meaning |
| --- | --- | --- |
| `HK` (default) | `1` | Hong Kong stocks. |
| `US` | `100` | US stocks. |
| `US_OPTION` / `OPTION` | `100` | US options. |
| `HKCC` / `CN` | `4` | China Connect simulated market. |

### Order type

| CLI value | API `order_type` | Meaning |
| --- | --- | --- |
| `market` (default) | `3` | Market order. |
| `limit` | `1` | Limit order; usually requires `--price`. |

### Side

| CLI value | API `order_side` | Meaning |
| --- | --- | --- |
| `BUY` | `1` | Buy. |
| `SELL` | `2` | Sell. |

### Trading session

| CLI value | API `order_trade_time_type` | Meaning |
| --- | --- | --- |
| Omitted | Omitted | Use the backend default. |
| `RTH` | `1` | Regular trading hours. |
| `EXTENDED` | `2` | Include pre-market and after-hours sessions, mainly for US simulated accounts. |

## Command parameters

### `moomoo sim account list`

No command-specific parameters.

```bash
moomoo sim account list --format json
```

### `moomoo sim account funds`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |

```bash
moomoo sim account funds --account <sim-account-id> --format json
```

### `moomoo sim position`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |

```bash
moomoo sim position --account <sim-account-id> --market US --format json
```

### `moomoo sim order list`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |

```bash
moomoo sim order list --account <sim-account-id> --market US --format json
```

### `moomoo sim order history`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |
| `--start` | Omitted | Start time as a Unix timestamp in microseconds. |
| `--end` | Omitted | End time as a Unix timestamp in microseconds. |
| `--page-size` | `50` | Number of results per page. |
| `--next-key` | Empty | Pagination cursor. |

In history JSON, read `data.orders` and `pagination.next_key`; also accept top-level `orders` for an unwrapped response. Account and order IDs may be `accountId`/`account_id` and `orderId`/`order_id`.

```bash
moomoo sim order history --account <sim-account-id> --market US --page-size 50 --format json
moomoo sim order history --account <sim-account-id> --market US --page-size 50 --next-key '<pagination.next_key>' --format json
```

### `moomoo sim order max-qty <symbol>`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `<symbol>` | Required | Symbol in `MARKET.CODE` format. |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |
| `--type, -t` | `market` | `market / limit`. |
| `--price` | Empty | Reference price for a limit-order query. |
| `--order-id` | Empty | Existing order ID for a modification query. |

```bash
moomoo sim order max-qty US.AAPL --account <sim-account-id> --market US --format json
moomoo sim order max-qty HK.00700 --account <sim-account-id> --type limit --price 380 --format json
```

### `moomoo sim order buy <symbol> <qty>`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `<symbol>` | Required | Symbol in `MARKET.CODE` format. |
| `<qty>` | Required | Quantity greater than zero. |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |
| `--type, -t` | `market` | `market / limit`. |
| `--price` | Empty | Limit-order price. |
| `--text` | Empty | Order note. |
| `--session` | Empty | `RTH / EXTENDED`. |

```bash
moomoo sim order buy US.AAPL 2 --account <sim-account-id> --market US --type limit --price 180.5 --format json
```

### `moomoo sim order sell <symbol> <qty>`

Uses the same parameters as `sim order buy`, with the side fixed to `SELL`.

```bash
moomoo sim order sell US.AAPL 2 --account <sim-account-id> --market US --format json
```

### `moomoo sim order place <qty>`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `<qty>` | Required | Quantity greater than zero. |
| `--symbol` | Required | Symbol in `MARKET.CODE` format. |
| `--side` | Required | `BUY / SELL`. |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |
| `--type, -t` | `market` | `market / limit`. |
| `--price` | Empty | Limit-order price. |
| `--text` | Empty | Order note. |
| `--session` | Empty | `RTH / EXTENDED`. |

```bash
moomoo sim order place 2 --symbol US.AAPL --side BUY --account <sim-account-id> --market US --type limit --price 180.5 --format json
```

### `moomoo sim order modify <order-id>`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `<order-id>` | Required | Existing simulated order ID. |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |
| `--qty` | Required | New quantity. |
| `--price` | Required | New price. |

Pass both `--qty` and `--price`. When changing only price, pass the current quantity; when changing only quantity, pass the current price. Use the same simulated account and market for lookup and modification. The CLI reads back the modified order from that account. Simulated writes do not use `--execute`.

```bash
moomoo sim order modify <order-id> --account <sim-account-id> --market US --qty 3 --price 181 --format json
```

### `moomoo sim order cancel <order-id>`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `<order-id>` | Required | Existing simulated order ID. |
| `--account, -a` | First simulated account | Simulated trading `acc_id`. |
| `--market, -m` | `HK` | `HK / US / US_OPTION / HKCC`. |

```bash
moomoo sim order cancel <order-id> --account <sim-account-id> --market US --format json
```

## Response examples

### Accounts

```json
{
  "accounts": [
    {
      "accountId": "1234567890123456789",
      "accountTitle": "Paper Trading Account",
      "accountType": 1,
      "brokerId": 1,
      "intraAccountId": "88888888",
      "marketId": 2
    }
  ]
}
```

### Funds

```json
{
  "cash_info": {
    "balance": "1000000",
    "hold": "0",
    "maxPowerLong": "1000000",
    "totalAsset": "1000000",
    "mv": "0",
    "unrealizedProfit": "0",
    "realizedProfit": "0"
  }
}
```

### Orders

```json
{
  "orders": [
    {
      "orderId": "900000001",
      "symbol": "US.AAPL",
      "stockName": "Apple",
      "market": 2,
      "side": 1,
      "orderType": 1,
      "qty": "2",
      "price": "180.5",
      "cumQty": "0",
      "avgFillPrice": "0",
      "status": 1,
      "createTime": 1760227200000000,
      "updateTime": 1760227200000000,
      "text": "paper test"
    }
  ]
}
```

### Place, modify, or cancel an order

```json
{
  "orderId": "900000001"
}
```

### Maximum tradable quantity

```json
{
  "maxCashBuyQtyRoundLot": "500",
  "maxMarginBuyQtyRoundLot": "500",
  "maxSellQtyRoundLot": "100",
  "maxSellShortQty": "0",
  "maxBuyBackQty": "0",
  "requiredImLong": "0",
  "requiredImShort": "0"
}
```

### Positions

```json
{
  "positions": [
    {
      "symbol": "US.AAPL",
      "stockName": "Apple",
      "market": 2,
      "qty": "2",
      "costPrice": "180.5",
      "marketVal": "365.0",
      "plVal": "4.0",
      "plRatio": "0.011"
    }
  ]
}
```
