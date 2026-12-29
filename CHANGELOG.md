# Changelog
## 2026-12-29

### Added

#### `GET /fapi/v3/positionLongShortRatio` and `GET /fapi/v3/openOrderLongShortRatio` — Long/Short User Ratio / 多空人数比

Two new public endpoints returning, per symbol, the long/short ratio by **number of users**, for open positions and for open orders respectively. `symbol` is optional and the response is always an array. Data is refreshed every 30 seconds. Weight 1 with `symbol`, 10 without.

Documented as "Position Long/Short Ratio" / "持仓多空人数比" and "Open Order Long/Short Ratio" / "挂单多空人数比" in the Market Data section of the EN and CN, mainnet and testnet futures API references.

---

## 2026-12-23

### Added

#### `marginModeRestriction` in `GET /fapi/v3/exchangeInfo` — Margin Mode Restriction / 保证金模式限制

Each object in `symbols` now carries a `marginModeRestriction` field indicating which margin modes the symbol supports. The same field is also returned by `GET /fapi/v1/exchangeInfo`.

| Value | Meaning |
|---|---|
| `NORMAL` | Both CROSSED and ISOLATED margin are allowed / 全仓、逐仓都可以 |
| `ISOLATED_ONLY` | ISOLATED margin only; isolated position margin can be added or reduced manually / 仅逐仓，可以手动增减逐仓保证金 |
| `STRICT_ISOLATED` | ISOLATED margin only; isolated position margin cannot be added or reduced manually / 仅逐仓，且不能手动增减逐仓保证金 |

Documented in the `/exchangeInfo` response example and in "ENUM definitions" / "枚举定义" of the EN and CN, mainnet and testnet futures API references.

---

## 2026-12-03

### Added

#### `POST /fapi/v3/updateChase` — Modify Chase Order / 修改追单

A new endpoint that **modifies an active Chase order in place**: its total `quantity` (with `quantityUnit`), `chaseOffset` and/or `maxChaseOffset` (`0` removes the boundary). `maxChaseOffsetType` cannot be modified. A `QUOTE` chase can also be modified with a `BASE` quantity: it stays a `QUOTE` chase and its quote amount becomes the new quantity × mark price. A boundary-only change applies immediately; a `quantity` / `chaseOffset` change is applied when the matching engine confirms the amend, and a modify not confirmed within about 2.5 seconds returns a "result unknown" failure that can be checked with `query=true`. **Setting a new `maxChaseOffset` recalculates the boundary from the BBO at the time of the `updateChase` request, not from the BBO at placement.** Weight 1, also counted toward the order rate limit.

Documented as "Modify Chase Order" / "修改追单" after the Chase order section of the EN and CN, mainnet and testnet futures API references.

---

## 2026-11-09

### Changed

#### `POST /fapi/v3/chase` — `quantityUnit = QUOTE` conversion rules

For `quantityUnit = QUOTE`, the quote amount is converted to a BASE quantity at the current mark price and rounded down to the symbol's `stepSize`, then re-validated. Newly documented rejections: converted quantity ≤ 0 or below `minQty` → `QTY_LESS_THAN_MIN_QTY`; above `maxQty` → `QTY_GREATER_THAN_MAX_QTY`; for entry orders, converted quantity × `markPrice` below `minNotional` → `MIN_NOTIONAL` (rounding down to `stepSize` can reduce the order's value below `minNotional` even if the amount you sent was above it); mark price unavailable → `-4125 STRATEGY_ORDER_TRIGGER_FAILURE`.

Documented in the "Validation rules" of the Chase order section of the EN and CN, mainnet and testnet futures API references.

---

## 2026-11-06

### Added

#### `nonceWindow` — Optional Request Deadline

New optional parameter on V3 signed requests that sets a deadline for the request. `nonceWindow` is an integer in milliseconds (`1`–`60000`), counted from the time encoded in the request's `nonce`. If the request has not been processed by the sequencer by `nonce + nonceWindow`, it is rejected, is never included in blocks, and an explicit failure `-4227` (`Request was not processed within the nonceWindow`) is returned. Once the deadline has passed the request will not be executed later. A non-integer or out-of-range value is rejected as `INVALID_PARAMETER` (HTTP 400). Omitting `nonceWindow` leaves the request behavior unchanged. It is part of the signed parameter string, applies to requests submitted through the sequencer (for example orders and transfers) and has no effect on read-only endpoints. For the guarded cancel endpoints the deadline is measured from the original order's `nonce`.

Documented in the "V3 Nonce Mechanism" section of the EN and CN, mainnet and testnet futures and spot API references.

---

## 2026-11-02

### Removed
   #### `future v1 api`
   #### `prediction api`

### Changed

#### `GET /fapi/v3/incomePage` — Get User Income Histories by page
#### `GET /fapi/v3/income` — Get User Income Histories
#### `GET /api/v3/transactionHistory` — Get User Transaction Histories

## incomeType  
  #### add: `DEPOSIT` `WITHDRAW`
  #### remove: `TRANSFER_SPOT_TO_FUTURE`  `TRANSFER_FUTURE_TO_SPOT`

---
## 2026-10-27

### Added

#### `GET /fapi/v3/builder/userCommissions` — Get Builder User Commissions

New USER_DATA endpoint (weight 5) returning the builder fees earned on trades of users trading under the caller's builder code, page by page. It takes the same parameters as `GET /fapi/v3/builder/userTrades` (`userAddresses` up to 50, `startTime`/`endTime`, `page`, `limit` default `50` max `1000`) and covers the same trades. Each row only contains `tradeId`, `insertTime`, `orderId`, `symbol`, `feeAsset`, `marginAsset`, `builderFee` (`"0"` when none was charged) and `userAddress`. Users' privacy mode does not apply, so trades of users who enabled privacy mode are returned too. Requires the V3 authentication parameters `nonce`, `signer`, and `signature`.

Documented in EN and CN mainnet futures API references.

---

## 2026-10-26

### Added

#### `POST /aster-chain/v3/batch-transfer` — Batch Transfer to Addresses

New WITHDRAW endpoint (weight 50) that transfers assets from the current account to multiple Aster Chain addresses in one request. `items` is a JSON array of `{toAddress, asset, amount, transferChainId?}` with at most 10 items. `clientTranId` (20–64 characters) is required and makes the request idempotent: resubmitting the same `clientTranId` returns the existing batch. The whole batch is validated before it is submitted, and any invalid item rejects the whole batch. Invalid items are a bad address, an unregistered or own address, a duplicate `toAddress` + `asset` pair, or an `amount` that is ≤ 0 or has more than 8 decimal places. The endpoint is not available while the account is in `PRIVATE` mode. Processing is asynchronous: the response (`clientTranId`, `status`, `totalCount`, `items[]` with `toAddress`/`asset`/`transferId`) only confirms that the batch was accepted. Uses the same `nonce`/`user`/`signature` parameters as `POST /aster-chain/v3/transfer`. A JavaScript demo is linked from the docs: [101_batchTransfer.js](https://github.com/asterdex/API-demo/blob/main/futures-v3-demo/101_batchTransfer.js).

#### `GET /aster-chain/v3/batch-transfer/history` — Batch Transfer History

New USER_DATA endpoint (weight 5) returning the current account's batch transfers with per-item results (`total`, `rows[]` with batch counts, `failedItems` and `details`). Sending only `clientTranId` (no `startTime`/`endTime`) returns that batch regardless of its creation time. Otherwise batches are filtered by creation time, `startTime` inclusive and `endTime` exclusive. The default is the last 7 days and the range is at most 31 days. `status` filters by `I`/`P`/`S`/`F`/`M`, `page` starts at 1, and `limit` defaults to 20 (max 100). Requires the V3 authentication parameters `nonce`, `signer`, and `signature`.

Documented in EN and CN mainnet Aster-Chain API references.

---

## 2026-10-22

### Added

#### `GET /fapi/v3/incomePage` — Get Income History With Pagination

New USER_DATA endpoint (weight 30) returning income history page by page, with `symbol`/`incomeType`/`startTime`/`endTime`/`page`/`limit` filters (`page` starts at 1; `limit` defaults to `100`, max `1000`; `page` × `limit` ≤ 100,000). The response is a paginated object (`total`, `page`, `limit`, `hasMore`, `rows`); each `rows[]` record has the same fields as a `GET /fapi/v3/income` record. `incomeType` accepts the same values as `GET /fapi/v3/income`. Records are sorted by `time` ascending; there is no limit on the time span, and if neither `startTime` nor `endTime` is sent the recent 7-day data is returned. Requires the V3 authentication parameters `nonce`, `signer`, and `signature`.

Documented in EN and CN, mainnet and testnet futures API references.

---

## 2026-08-31

### Changed

#### Spot V3 / Futures V3 authentication requirement: main wallet deposit required

Starting **2026-09-01 00:00 UTC**, all authenticated V3 API endpoints will only be accessible once the main wallet linked to the Aster account has completed a deposit. This applies to endpoints requiring identity authentication, including account, order, trade, and other USER_DATA / TRADE endpoints.

Not affected by this change:
- Agent Wallet create / query / update / delete endpoints
- Builder create / authorize / query / update / delete endpoints
- Public market data endpoints requiring no authentication

Until the main wallet has completed a deposit, affected authenticated V3 requests may fail with:
```json
{"code":-5050,"msg":"This function can only be used after deposit"}
```

Added the new `-5050 DEPOSIT_REQUIRED` error code to the Spot V3 and Futures V3 API references (EN and CN, mainnet and testnet).

---

## 2026-07-16

### Changed

#### `GET /fapi/v3/builder/approvedUserList` — Get Builder Approved User List: added pagination

Added `endTime`, `page`, and `limit` parameters (limit defaults to `100`, max `1000`). The response is now a paginated object (`rows`, `total`, `currentPage`, `totalPages`, `pageSize`, `hasMore`) instead of a bare array; the per-record fields (`userAddress`, `builderAddress`, `maxFeeRate`, `builderName`, `approveTime`) are unchanged, now nested under `rows[]`.

Documented in EN and CN futures API references.

---

## 2026-07-07

### Added

#### `DELETE /fapi/v3/guardedCancelOrder` and `DELETE /fapi/v3/guardedBatchOrders` — Cancel Order / Cancel Multiple Orders (Guarded)

Added guarded variants of the existing cancel endpoints, intended for orders placed/authorized on-chain — the on-chain nonce associated with each order guards against duplicate or out-of-order cancellation. Require `signer`, `nonce`, and `signature`; other request parameters and the response schema are identical to `DELETE /fapi/v3/order` and `DELETE /fapi/v3/batchOrders` respectively.

Documented in EN and CN, mainnet and testnet futures API references.

---

## 2026-07-03

### Added

#### `GET /fapi/v3/builder/userTrades` — Get Builder Trades

New USER_DATA endpoint (weight 5) returning the paginated trade history of users trading under the caller's builder code, with `startTime`/`endTime`/`page`/`limit` filters.

#### `GET /fapi/v3/builder/approvedUserList` — Get Builder Approved User List

New USER_DATA endpoint (weight 5) returning the list of users who have approved the caller's address as their builder, with an optional `startTime` filter.

---

## 2026-06-30

### Changed

#### `POST /fapi/v3/placeStrategyOrder` — Place Strategy Order: added `builder` and `feeRate` parameters

Added two optional top-level parameters:
- `builder` (STRING, optional) — Builder address
- `feeRate` (DECIMAL, optional) — Custom fee rate

---

## 2026-05-26

### Added

#### Prediction API Testnet Documentation / 预测市场 API 测试网文档

Added full API reference documentation for the Prediction API on testnet (`https://papi.asterdex-testnet.com`), covering:

- **Market data**: `GET /api/v3/prediction/ping`, `GET /api/v3/prediction/time`, `GET /api/v3/prediction/exchangeInfo`, depth, trades, klines, tickers, best order book
- **Trading**: `POST /api/v3/order` (Place order), `DELETE /api/v3/order` (Cancel order), `GET /api/v3/order`, open orders, all orders, cancel all open orders
- **Prediction market**: mint (`POST /api/v3/prediction/mint`), burn (`POST /api/v3/prediction/burn`), positions (`GET /api/v3/prediction/positionRisk`), position history, settlement history
- **Account**: perp-spot transfer, withdraw fee, withdraw, account info, trade history
- **WebSocket streams**: trades, klines, tickers, order book depth (limited & incremental), listen key lifecycle, `ACCOUNT_UPDATE` payload

Documentation available in both English (`V3(Recommended)/EN/aster-finance-prediction-api-tesetnet.md`) and Chinese (`V3(Recommended)/中文/aster-finance-prediction-api-testnet.md`).

---

## 2026-05-21

### Added

#### `POST /aster-chain/v3/transfer` — Transfer to Address / 转账至地址

A new WITHDRAW-authenticated endpoint for transferring assets to another registered Aster Chain user address. Returns `transferId`, `asset`, `amount`, `toAddress`, `timestamp`, and `status`.

#### STP Mode APIs / 自成交防止模式接口

- `POST /fapi/v3/stpMode` — Change STP Mode / 更改STP模式 (TRADE, weight 1)
- `GET /fapi/v3/stpMode` — Get Current STP Mode / 查询STP模式 (USER_DATA, weight 30)

Supports `EXPIRE_TAKER`, `EXPIRE_MAKER`, `EXPIRE_BOTH`. Added `stpMode` optional parameter to `POST /fapi/v3/order` for per-order STP override.


### Added

#### `POST /fapi/v3/stpMode` — Change STP Mode / 更改STP模式

A new TRADE endpoint that sets the account-level **Self-Trade Prevention (STP) mode** applied to all orders by default. Accepted values: `EXPIRE_TAKER`, `EXPIRE_MAKER`, `EXPIRE_BOTH`.

#### `GET /fapi/v3/stpMode` — Get Current STP Mode / 查询STP模式

A new USER_DATA endpoint that returns the account's current STP mode.

### Changed

#### `POST /fapi/v3/order` — New Order: added optional `stpMode` parameter

Added `stpMode` (ENUM, optional) to the place-order parameter list. When specified, it overrides the account-level STP default for that individual order.

---

## 2026-05-20

### Added

#### Strategy Order APIs / 策略订单接口

- `POST /fapi/v3/placeStrategyOrder` — Place Strategy Order / 策略下单
- `POST /fapi/v3/updateStrategyOrder` — Update Strategy Order / 更新策略订单
- `GET /fapi/v3/strategyOrder` — Query Strategy Open Order / 查询策略当前挂单
- `GET /fapi/v3/strategyOrder/history` — Query Strategy History Order / 查询策略历史订单

Supports OTO, OCO, and OTOCO strategy types.

---

## 2026-05-19

### Added

#### `POST /fapi/v3/chase` — Place Chase Order / 下追单

A new public endpoint that **places a BBO-pegged GTX limit order with automatic price tracking**. The strategy service polls each tick and re-pegs the order to `bid1 − chaseOffset` (BUY) or `ask1 + chaseOffset` (SELL). The chase auto-cancels when the market moves beyond `maxChaseOffset` from the original BBO. Supports `quantityUnit` (`BASE` / `QUOTE`), and optional `maxChaseOffset` in `ABSOLUTE` or `PERCENTAGE` units.

### Changed

#### `PUT /fapi/v3/order` — Modify Order: clarified BBO-pegged behavior

Added a note that BBO-pegged orders (placed with `pegPriceType = COUNTERPARTY_1 / QUEUE_1`) cannot have their price re-resolved via plain modify — to continuously track the BBO use a Chase order (`POST /fapi/v3/chase`).

---

## 2026-05-12

### Added

#### `POST /fapi/v3/registerAndApproveAgent` — Register and Approve Agent / 注册并授权 Agent

A new public endpoint that **registers an API agent account and grants trading/withdrawal permissions in a single atomic call**.

---

## 2025-xx-xx

### Added

#### `POST /fapi/v3/asset/migrateUser` — Migrate User Assets / 用户资产迁移

#### `GET /fapi/v3/asset/migrateUser/history` — Migrate User Assets History / 用户资产迁移历史
