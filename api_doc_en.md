# OpenAPI

This is the current specification for the public OpenAPI. It replaces the previous GitBook edition. Behavior below follows the services that are running now.

Hosts:

| Product | Base URL |
|---|---|
| Spot | `https://openapi.sparkbit.io` |
| Futures | `https://futuresopenapi.sparkbit.io` |
| Market WebSocket | `wss://ws.sparkbit.io/kline-api/ws` |

## Basic information

- Responses are JSON objects or arrays.
- Timestamps are Unix time in milliseconds.
- Send `Content-Type: application/json`.
- GET parameters go in the query string. POST parameters go in the raw JSON body.
- Parameters may be sent in any order. The signature string must use the same query string and the same raw body that are sent on the wire.
- On failure, `code` is a string, for example `"-1121"`.
- Successful order placement and cancellation usually return the business fields directly, without a wrapping `code`.
- Authentication and rate-limit failures are returned with HTTP 200. Read the JSON `code`. Do not rely on HTTP 429, 410, or 418.

Signed endpoints use these headers:

| Header | Description |
|---|---|
| `X-CH-APIKEY` | API key. Case sensitive. |
| `X-CH-SIGN` | HMAC SHA256 signature, lowercase hex. |
| `X-CH-TS` | Unix timestamp in milliseconds. |

The signed payload is the concatenation:

```text
timestamp + METHOD + requestPath + [?queryString] + [rawBody]
```

`METHOD` is uppercase (`GET` or `POST`). When a query string is present, prefix it with `?`. For POST, append the raw body after the path or query string.

Spot example:

```text
1588591856950POST/sapi/v1/order{"symbol":"BTCUSDT","price":"9300","volume":"1","side":"BUY","type":"LIMIT"}
```

```text
1588591856950GET/sapi/v1/order?symbol=BTCUSDT&orderId=123
```

A request is accepted when:

```text
timestamp < serverTime + 1000
and
serverTime - timestamp <= recvWindow
```

Spot ignores a `recvWindow` field and always uses 5000 milliseconds. Futures reads `recvWindow` from the query string or JSON body. When it is omitted, futures also uses 5000 milliseconds.

There is no request-weight system. The previous per-minute weights of 12000 by IP and 60000 by UID are not enforced. Exceeding a limit does not escalate into an IP ban.

### Authentication errors

| code | When |
|---|---|
| `-1002` | `X-CH-APIKEY` is missing. |
| `-1024` | `X-CH-SIGN` is missing on a signed endpoint. |
| `-1023` | `X-CH-TS` is missing. |
| `-1021` | Timestamp is outside the receive window, or more than 1000 milliseconds ahead of the server. |
| `-1022` | Signature does not match. |
| `-2015` | API key is unknown, or the call is not permitted for this key. |
| `-2200` | Spot only. The key has an IP allowlist and the caller IP is not on it. A super key skips this check. An empty allowlist allows any IP. |

## ENUM

`base asset` is the quantity asset of a symbol. `quote asset` is the price asset.

### Spot order

| Field | Values |
|---|---|
| `side` | `BUY`, `SELL` |
| `type` | `LIMIT`, `MARKET` only. `FOK`, `IOC`, and `POST_ONLY` are rejected with `-1116`. |

Status values returned by order queries are the stored enum names:

| Status | Meaning |
|---|---|
| `NEW_` | New. Status `0` is also returned as `NEW_`. |
| `PART_FILLED` | Partially filled |
| `FILLED` | Fully filled |
| `CANCELED` | Canceled |
| `PENDING_CANCEL` | Cancel in progress |
| `EXPIRED` | Expired or abnormal |

`POST /sapi/v1/order` itself returns the literal status `NEW` on success. Later queries return `NEW_`.

### Spot kline interval

The interval is appended to the history key `kline_history_{symbol}_{interval}`. Intervals used by the market feed:

`1min`, `5min`, `15min`, `30min`, `60min`, `1h`, `4h`, `1day`, `1week`, `1month`

### Futures order

| Field | Values |
|---|---|
| `side` | `BUY`, `SELL`. Case sensitive. |
| `open` | `OPEN`, `CLOSE` |
| `type` | `LIMIT`, `MARKET` |
| `timeInForce` | `IOC`, `FOK`, `POST_ONLY`. When set, it replaces the effective order type. |
| `positionType`, `marginModel` | `1` cross, `2` isolated |
| `positionModel` | `1` one-way, `2` hedge |
| `orderUnit` | `0` contracts, `1` value, `2` coin. Omitted means `0`. |
| `triggerType` | `1` stop loss, `2` take profit, `3` open buy on rise, `4` open sell on fall |
| Contract `side` | `0` inverse, `1` linear |
| Contract `status` | `0` not tradable, `1` tradable |

A futures IOC, FOK, or POST_ONLY order is returned with `type=LIMIT`. The effective instruction is in `timeInForce`.

## Spot

Base URL: `https://openapi.sparkbit.io`

The spot controllers do not apply the old per-endpoint weights or the "100 requests / 2 seconds" figures. Those figures are not a live limit.

### Public

Security: none.

#### GET /sapi/v1/ping

**Request**

None.

**Response**

`{}`

#### GET /sapi/v1/time

**Request**

None.

**Response**

| Field | Type | Description |
|---|---|---|
| `serverTime` | long | Server time in milliseconds |
| `timezone` | string | JVM default time zone name |

#### GET /sapi/v1/symbols

**Request**

None.

**Response**

Only symbols that are open.

| Field | Description |
|---|---|
| `symbols` | Symbol list |

Each symbol:

| Field | Description |
|---|---|
| `baseAsset` | Base asset |
| `quoteAsset` | Quote asset |
| `symbol` | Symbol name, for example `btcusdt` |
| `pricePrecision` | Price scale |
| `quantityPrecision` | Quantity scale |

#### GET /sapi/v1/depth

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | For example `BTCUSDT` |
| `limit` | no | Default 100. A value above 100 is treated as 100. |

**Response**

A missing or unknown symbol returns `-1121`.

| Field | Description |
|---|---|
| `time` | Book timestamp |
| `bids` | Buy levels. Each level is `[price, quantity]`. |
| `asks` | Sell levels. Each level is `[price, quantity]`. |

#### GET /sapi/v1/ticker

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol name |

**Response**

`vol` is a rolling 24-hour window, so it can decrease from one read to the next.

| Field | Description |
|---|---|
| `time` | Market-data timestamp |
| `last` | Last trade price |
| `high` | 24h high |
| `low` | 24h low |
| `vol` | 24h base volume |
| `amount` | 24h quote amount |
| `rose` | 24h change ratio |
| `buy` | Best bid |
| `sell` | Best ask |

#### GET /sapi/v1/trades

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol name |
| `limit` | no | Default 200. There is no upper clamp in this endpoint. |

**Response**

An array, newest first. A missing or unknown symbol returns `-1121`.

| Field | Description |
|---|---|
| `price` | Trade price |
| `qty` | Trade quantity |
| `time` | Trade time, milliseconds |
| `side` | `buy` or `sell`, lowercase |

#### GET /sapi/v1/klines

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol name |
| `interval` | yes | See the interval enum |
| `limit` | no | Default 100, maximum 300 |

**Response**

An array, newest first. A missing or unknown symbol returns `-1121`. A missing `interval` returns `-1102`.

| Field | Description |
|---|---|
| `idx` | Candle open time, milliseconds |
| `open` | Open price |
| `close` | Close price |
| `high` | High price |
| `low` | Low price |
| `vol` | Volume |

### Trade

Security: `TRADE`. API key, timestamp, and signature are required.

#### POST /sapi/v1/order

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol, for example `BTCUSDT`. `symbolName` is not read. |
| `volume` | yes | Order quantity. For a market buy, this is the quote amount. |
| `side` | yes | `BUY` or `SELL` |
| `type` | yes | `LIMIT` or `MARKET` |
| `price` | limit only | Limit price |
| `newClientOrderId` | no | Echoed in the response. This field is not written onto the order, and `GET /sapi/v1/order` cannot look an order up by it. |

**Response**

| Field | Description |
|---|---|
| `orderId` | List of created order ids. This is not a single number. |
| `symbol` | Symbol from the request |
| `clientOrderId` | `newClientOrderId` from the request. Omitted from storage. |
| `transactTime` | Server time when the response is built, milliseconds |
| `type` | Request `type` |
| `side` | Request `side` |
| `price` | Request price. `0` when the request has no price. |
| `origQty` | Request `volume` |
| `executedQty` | `0` |
| `status` | Literal `NEW` |

| Condition | code |
|---|---|
| Symbol missing or unknown | `-1102` or `-1121` |
| Symbol not open for trading | `-1121` |
| Trading frozen | `-2016` |
| Market orders disabled for the symbol | `-1139` |
| Limit price outside `trade.price.range` of the last trade | `-1138` |
| Position or daily trade limit exceeded | `-1140` |

#### POST /sapi/v1/cancel

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol |
| `orderId` | yes | Exchange order id |

**Response**

| Field | Description |
|---|---|
| `orderId` | List of ids accepted for cancel |
| `symbol` | Symbol, lowercased |
| `status` | `PENDING_CANCEL` |

A missing field returns `-1105`. An order that does not belong to this user returns `-1112`. A cancel that throws returns `-1145`. Trading frozen returns `-2016`.

#### POST /sapi/v1/batchCancel

**Request**

| Name       | Required | Description                                           |
| ---------- | -------- | ----------------------------------------------------- |
| `symbol`   | yes      | Symbol. A closed symbol returns `-2100`.              |
| `orderIds` | yes      | Array of order ids. A normal user can send at most 8. |

**Response**

| Field | Description |
|---|---|
| `success` | Ids accepted for cancel |
| `failed` | Boolean written while building the result |

A larger array returns `-1015`. A missing field returns `-2100`. A frozen account returns `-2016`. When the cancel call does not run, the body is `{}`.

#### GET /sapi/v1/order

**Request**

Query parameters, not a JSON body. A client order id is not accepted.

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol |
| `orderId` | yes | Exchange order id |

**Response**

An unknown order returns `{}`.

| Field | Description |
|---|---|
| `orderId` | Order id |
| `symbol` | Symbol |
| `transactTime` | Create time, milliseconds |
| `type` | `LIMIT` or `MARKET` |
| `side` | `BUY` or `SELL` |
| `price` | Order price |
| `origQty` | Original quantity |
| `executedQty` | Filled quantity |
| `avgPrice` | Average fill price |
| `status` | See the spot status enum |

#### GET /sapi/v1/openOrders

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol |
| `limit` | no | Page size. Default 100. |

**Response**

An array of working orders in `INIT`, `NEW_`, `PART_FILLED`, and `PENDING_CANCEL`. An empty result is `[]`. An unknown symbol returns `-1121`.

| Field | Description |
|---|---|
| `orderId` | Order id |
| `symbol` | Uppercase symbol from the request |
| `side` | `BUY` or `SELL` |
| `status` | Spot status name |
| `time` | Create time, milliseconds |
| `price` | Order price |
| `origQty` | Original quantity |
| `executedQty` | Filled quantity |
| `type` | `LIMIT` or `MARKET` |
| `avgPrice` | Average fill price |

#### GET /sapi/v1/myTrades

**Request**

| Name | Required | Description |
|---|---|---|
| `symbol` | yes | Symbol |
| `limit` | no | Default 100, maximum 100 |
| `fromId` | no | Exclusive lower bound. Return trades with `id` greater than this value. |
| `ascending` | no | `true` sorts by id ascending. Default is descending. |

**Response**

An array.

| Field | Description |
|---|---|
| `id` | Trade id |
| `symbol` | Uppercase symbol |
| `time` | Trade time, milliseconds |
| `side` | `BUY` when this user is the buyer, otherwise `SELL` |
| `price` | Trade price |
| `qty` | Trade quantity |
| `fee` | Fee paid by this user |
| `feeCoin` | Fee asset |
| `bidId` | Bid order id |
| `askId` | Ask order id |
| `bidUserId` | Bid user id |
| `askUserId` | Ask user id |
| `isBuyer` | Whether this user is the buyer |
| `isMaker` | Whether this user was the maker |
| `isSelf` | Both sides belong to the same user |

#### GET /sapi/v1/account

**Request**

None.

**Response**

| Field | Description |
|---|---|
| `balances` | One item for each open asset that has a balance row |

Each balance:

| Field | Description |
|---|---|
| `asset` | Asset code, uppercase |
| `free` | Available balance |
| `locked` | Frozen balance, including copy-trading locks |

## Futures

Base URL: `https://futuresopenapi.sparkbit.io`

The gateway limit table `gateway_limit_rule` and the Redis hash `gateway_limit_rule` are empty, so the default limits below are the live limits.

The `futures-version` header is not read. `POST /fapi/v1/edit_position_margin` does not exist.

### Public

Security: none.

#### GET /fapi/v1/ping

**Request**

None.

**Response**

`{}`

#### GET /fapi/v1/time

**Request**

None.

**Response**

| Field | Description |
|---|---|
| `serverTime` | Milliseconds |
| `timezone` | JVM default time zone name |

#### GET /fapi/v1/contracts

**Request**

No query parameters. Optional header `broker-id` limits the list to that broker. Without the header, every contract configuration is considered.

**Response**

An array. Contracts whose symbol configuration is missing are omitted. Leverage bounds and fee rates are not included.

| Field | Description |
|---|---|
| `contractId` | Contract id |
| `symbol` | Contract name, for example `E-BTC-USDT` |
| `status` | `0` not tradable, `1` tradable |
| `type` | Contract type |
| `side` | `0` inverse, `1` linear |
| `multiplier` | Contract size |
| `multiplierCoin` | Size asset |
| `pricePrecision` | Price scale |
| `minOrderVolume` | Minimum order size |
| `minOrderMoney` | Minimum order value |
| `maxMarketVolume` | Maximum market-order size |
| `maxMarketMoney` | Maximum market-order value |
| `maxLimitVolume` | Maximum limit-order size |
| `maxLimitMoney` | Maximum limit-order value |
| `maxValidOrder` | Maximum number of working orders |

#### GET /fapi/v1/depth

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | For example `E-BTC-USDT` |
| `limit` | no | Default 100. A value above 100 is treated as 100. |

**Response**

A missing or unknown `contractName` returns `-1121`.

| Field | Description |
|---|---|
| `bids` | Buy levels, `[price, quantity]` |
| `asks` | Sell levels, `[price, quantity]` |
| `time` | Book timestamp. When no book is cached, this is the server time and both sides are empty arrays. |

#### GET /fapi/v1/ticker

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |

**Response**

A missing or unknown name returns `-1121`.

| Field | Description |
|---|---|
| `time` | Market-data timestamp |
| `last` | Last price, from the 24h close |
| `high` | 24h high |
| `low` | 24h low |
| `vol` | 24h volume |
| `rose` | 24h change ratio |
| `buy` | Best bid |
| `sell` | Best ask |

#### GET /fapi/v1/all_ticker

**Request**

None.

**Response**

One object. Each key is a symbol from the market review.

| Field | Description |
|---|---|
| `time` | Market-data timestamp |
| `last` | Last price, from the 24h close |
| `high` | 24h high |
| `low` | 24h low |
| `vol` | 24h volume |
| `rose` | 24h change ratio |

#### GET /fapi/v1/index

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |

**Response**

A missing or unknown name returns `-1121`.

| Field | Description |
|---|---|
| `indexPrice` | Index price. `0` when none is cached. |
| `tagPrice` | Mark price. `0` when none is cached. |
| `nextFundRate` | Next funding rate. `0` when none is cached. |
| `currentFundRate` | Same value as `nextFundRate` on this endpoint. |

#### GET /fapi/v1/klines

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |
| `interval` | yes | Candle interval |
| `startTime` | no | Milliseconds |
| `endTime` | no | Milliseconds |
| `limit` | no | Default 100. A value above 300 is treated as 300. |

**Response**

An array, newest first. `startTime` and `endTime` drop candles whose `idx` is outside that range, and `limit` is then applied. A missing `interval` returns `-1102`. A missing or unknown `contractName` returns `-1121`.

| Field | Description |
|---|---|
| `idx` | Candle open time, milliseconds |
| `open` | Open price |
| `close` | Close price |
| `high` | High price |
| `low` | Low price |
| `vol` | Volume |

#### GET /fapi/v1/get_all_indexPrice

**Request**

None.

**Response**

| Field | Description |
|---|---|
| `code` | `0` on success |
| `msg` | Success message |
| `data` | Map of symbol to underlying index price |

#### GET /fapi/v1/public_all_index_tag_price

**Request**

None.

**Response**

| Field | Description |
|---|---|
| `code` | `0` on success |
| `msg` | Success message |
| `data` | List of open contracts |

Each item in `data`:

| Field | Description |
|---|---|
| `contract_name` | Contract name |
| `index_price` | Index price. `"0"` when none is cached. |
| `tag_price` | Mark price. `"0"` when none is cached. |

### Limits

Limits count users and IP addresses, not API keys. Order placement has no separate quota. The window starts at the first request and expires on its own. A rejection does not extend the window, and there is no growing ban.

| Subject                             | Limit             | code    | Message                                 |
| ----------------------------------- | ----------------- | ------- | --------------------------------------- |
| One user, all futures OpenAPI calls | 3000 / 30 seconds | `20001` | `Current user frequency limit exceeded` |
| One IP, all futures OpenAPI calls   | 3000 / 30 seconds | `20002` | `Current IP frequency limit exceeded`   |

`20003` and `20004` are reserved for a per-path rule. No such rule is configured, so those codes are not produced by the current defaults.

### Trade

Security: `TRADE`.

#### POST /fapi/v1/order

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | For example `E-BTC-USDT` |
| `volume` | yes | Quantity. For a market open order, this is the quote amount. |
| `side` | yes | `BUY` or `SELL`, case sensitive |
| `open` | yes | `OPEN` or `CLOSE` |
| `type` | yes | `LIMIT` or `MARKET` |
| `price` | limit only | Order price |
| `positionType` | no | `1` cross, `2` isolated. When omitted, the existing mode of this contract is kept. An open position or open order blocks a switch to the other mode (`-1206`). |
| `orderUnit` | no | `0` contracts, `1` value, `2` coin. Default `0`. |
| `clientOrderId` | no | At most 32 characters. A longer value is returned as `-1000`. |
| `timeInForce` | no | `IOC`, `FOK`, or `POST_ONLY` |
| `isCheckLiq` | no | `1` runs the liquidation-price check. `0` or omitted skips it. |

**Response**

| Field | Description |
|---|---|
| `orderId` | Created order id |

| code | Meaning |
|---|---|
| `-1116` | `type` is not `LIMIT` or `MARKET` |
| `-1117` | `side` is not `BUY` or `SELL` |
| `-1102` | `volume` or `contractName` is missing, or a limit order has no `price` |
| `-1121` | Contract does not exist |
| `-1147` | Insufficient available margin |
| `-1148` | Working order volume exceeds the limit |
| `-1149` | Quantity is below the minimum |
| `-1154` | Price is outside the deviation range |
| `-1155` | Price precision is invalid |
| `-1156` | Leverage exceeds the limit |
| `-1158` | Close quantity exceeds the position |
| `-1160` | Trading is frozen |
| `-1163` | Contract configuration is missing |
| `-1173` | Single order quantity exceeds the limit |
| `-1188` | Estimated fill is too far from the last price |
| `-1189` | Estimated fill is below the liquidation price |
| `-1190` | Estimated fill is above the liquidation price |
| `-1193` | Best market price is unavailable |
| `-1197` | The order cannot be submitted |
| `-1198` to `-1203` | Quantity or value is outside the minimum or maximum |
| `-1206` | This contract already has a position or an order, so the margin mode cannot be changed |

The following order-service results are also returned as `-1000` with `An unknown error occurred while processing the request`, because this endpoint does not map their internal codes:

- Illegal parameters, including a `clientOrderId` longer than 32 characters
- Contract not open
- Maximum position exceeded
- Position locked
- Limit quantity is not an integer
- The order could cause liquidation
- ADL is in progress
- Contract trading is suspended
- An exception was thrown while handling the request

#### POST /fapi/v1/conditionOrder

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |
| `volume` | yes | Quantity. A limit order must use a positive integer number of contracts. |
| `side` | yes | `BUY` or `SELL` |
| `open` | yes | `OPEN` or `CLOSE` |
| `type` | yes | `LIMIT` or `MARKET` |
| `price` | limit only | Limit price. A market order must not send a non-zero price. |
| `positionType` | no | `1` cross, `2` isolated |
| `orderUnit` | no | `0` contracts, `1` value, `2` coin. Default `0`. |
| `clientOrderId` | no | Client id stored on the trigger order |
| `timeInForce` | no | `IOC`, `FOK`, or `POST_ONLY` |
| `leverageLevel` | no | Leverage sent with the trigger order |
| `triggerType` | yes | `1` stop loss, `2` take profit, `3` open buy, `4` open sell |
| `triggerPrice` | no | Trigger price forwarded to the order service. The parameter check does not reject a missing value. |

**Response**

Success and business failure both use the order-service wrapper. This endpoint does not remap that wrapper to the negative OpenAPI codes, except for the parameter checks below and an unexpected exception (`-1000`).

| Field | Description |
|---|---|
| `code` | `0` when the order service accepts the trigger order |
| `msg` | Order-service message |
| `data.ids` | Created order ids |
| `data.cancelIds` | Cancel ids. Empty for a new trigger order. |
| `data.triggerIds` | Trigger order ids |

A missing `volume`, `contractName`, `triggerType`, or limit `price` returns `-1102`. An invalid `side` returns `-1117`. An invalid `type` returns `-1116`. An unknown contract returns `-1121`.

#### POST /fapi/v1/cancel

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. The server looks the contract up before canceling. |
| `orderId` | one of | Order id |
| `clientOrderId` | one of | Client order id |

**Response**

| Field | Description |
|---|---|
| `orderId` | First id accepted for cancel |

An empty cancel list returns `-1196`. Any other order-service failure is mapped through the OpenAPI code table. An unexpected exception returns `-1000`.

#### POST /fapi/v1/cancelAll

Cancels working orders for one contract. Only a user id present in the robot allowlist may call it. Any other key receives `-2015`.

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. Missing returns `-1102`. Unknown returns `-1121`. |

**Response**

`{}`

#### GET /fapi/v1/order

**Request**

Query parameters. Send `contractName` and at least one of `orderId` or `clientOrderId`.

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |
| `orderId` | one of | Order id |
| `clientOrderId` | one of | Client order id |

**Response**

One object. A missing pair returns `-2100`. An unknown contract returns `-1163`. A missing order returns `-1196`.

| Field | Description |
|---|---|
| `orderId` | Order id |
| `contractName` | Contract name from the request |
| `price` | Order price |
| `origQty` | Original quantity |
| `executedQty` | Filled quantity |
| `avgPrice` | Average price |
| `status` | Status name: `INIT`, `NEW`, `PART_FILLED`, `FILLED`, `CANCELED`, `PENDING_CANCEL`, `EXPIRED`, `PART_FILLED_CANCELED`, `PLACE_ORDER_EXPIRED`, `CANCEL_ORDER_EXPIRED` |
| `type` | `LIMIT` or `MARKET` |
| `timeInForce` | `IOC`, `FOK`, or `POST_ONLY` when that instruction was used. Otherwise an empty string, and `type` stays `LIMIT` for those three. |
| `side` | `BUY` or `SELL` |
| `action` | `OPEN` or `CLOSE` |
| `transactTime` | Create time, milliseconds |
| `fills` | Fill list. Empty when the order has no trades. |

Each fill:

| Field | Description |
|---|---|
| `tradeId` | Trade id |
| `price` | Trade price |
| `qty` | Trade quantity |
| `commission` | Fee paid by this order |
| `commissionCoin` | Margin asset of the contract |

#### GET /fapi/v1/openOrders

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | no | Contract name. Omitted returns working orders on every contract of this broker. An unknown name returns `-1163`. |

**Response**

Working statuses are `INIT`, `NEW`, `PART_FILLED`, and `PENDING_CANCEL`. When at least one order exists, the response is an array. When none exist, the response is `{"code":"0","msg":"Success","data":null}`.

| Field | Description |
|---|---|
| `orderId` | Order id |
| `contractName` | Contract name |
| `price` | Order price |
| `origQty` | Original quantity |
| `executedQty` | Filled quantity |
| `avgPrice` | Average price |
| `status` | Status name |
| `type` | `LIMIT` or `MARKET` |
| `timeInForce` | Set for IOC, FOK, and POST_ONLY. Otherwise an empty string. |
| `side` | `BUY` or `SELL` |
| `action` | `OPEN` or `CLOSE` |
| `transactTime` | Create time, milliseconds |

#### POST /fapi/v1/orderHistorical

**Request**

Closed orders only: status `FILLED` (2) and `CANCELED` (4).

| Name | Required | Description |
|---|---|---|
| `contractName` | no | Contract name. Omitted returns closed orders across this broker's contracts. An unknown name returns `-1163`. |
| `fromId` | no | Exclusive lower bound. Omitted is treated as `1`, so the first returned id is greater than 1. A negative value returns `-1102`. |
| `limit` | no | Page size. Omitted, `0`, or a value above 1000 is treated as 1000. |
| `page` | no | Used only when `pageSize` is also sent. Then these two replace `limit`. |
| `pageSize` | no | Used only together with `page`. |

**Response**

An array. Liquidation orders omit `price` and `avgPrice`.

| Field | Description |
|---|---|
| `orderId` | Order id |
| `clientId` | Client order id |
| `contractId` | Contract id |
| `contractName` | Contract name |
| `positionType` | `1` cross, `2` isolated |
| `openOrClose` | `OPEN` or `CLOSE` |
| `side` | `BUY` or `SELL` |
| `type` | Order type number |
| `leverageLevel` | Leverage |
| `volume` | Original quantity |
| `dealVolume` | Filled quantity |
| `dealMoney` | Filled value |
| `price` | Order price. Absent on a liquidation order. |
| `avgPrice` | Average price. Absent on a liquidation order. |
| `status` | `2` filled, `4` canceled |
| `ctime` | Create time |
| `ctimeMs` | Create time, milliseconds |
| `realizedAmount` | Realized profit |
| `fee` | Trade fee |
| `source` | Order source |
| `openTakerFeeRate` | Open taker fee rate |
| `openMakerFeeRate` | Open maker fee rate |
| `closeTakerFeeRate` | Close taker fee rate |
| `closeMakerFeeRate` | Close maker fee rate |

#### POST /fapi/v1/profitHistorical

**Request**

Closed positions.

| Name | Required | Description |
|---|---|---|
| `contractName` | no | Contract name. Omitted includes every contract of this broker. An unknown name returns `-1163`. |
| `fromId` | no | Exclusive lower bound on the position id. Omitted is treated as `1`. A negative value returns `-1102`. |
| `limit` | no | Page size. Omitted becomes 1000. `0` or a value above 1000 returns `-1102`. |

**Response**

An array, sorted by position update time.

| Field | Description |
|---|---|
| `id` | Position id |
| `contractId` | Contract id |
| `contractName` | Contract name |
| `positionType` | `1` cross, `2` isolated |
| `leverageLevel` | Leverage |
| `side` | Position side |
| `volume` | Open size, current size plus closed size |
| `openPrice` | Open price |
| `openEndPrice` | Average open price after close. Falls back to `openPrice` when the computed price is `0`. |
| `realizedAmount` | Realized profit stored on the position |
| `historyRealizedAmount` | Historical realized profit |
| `tradeFee` | Trade fee |
| `capitalFee` | Funding fee |
| `closeProfit` | Close profit |
| `shareAmount` | Fee share |
| `ctime` | Open time, milliseconds |
| `mtime` | Update time, milliseconds |

#### GET /fapi/v1/myTrades

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name |
| `limit` | no | Page size forwarded to the trade query |
| `fromId` | no | Exclusive lower bound. Trades with a greater id are returned. |

**Response**

An array. An empty result is `[]`.

| Field | Description |
|---|---|
| `tradeId` | Trade id |
| `contractName` | Contract name from the request |
| `symbol` | Contract symbol |
| `price` | Trade price |
| `qty` | Trade quantity, in contracts |
| `amount` | Trade value. Inverse contracts use size times contract multiplier. Linear contracts use price times size times multiplier. |
| `time` | Trade time, milliseconds |
| `side` | `BUY` when this user is the buyer, otherwise `SELL` |
| `fee` | Fee paid by this user |
| `bidId` | Bid order id |
| `askId` | Ask order id |
| `bidUserId` | Bid user id |
| `askUserId` | Ask user id |
| `isBuyer` | Whether this user is the buyer |
| `isMaker` | Whether this user was the maker |

### Account

#### POST /fapi/v1/edit_user_position_model

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. Missing returns `-1102`. Unknown returns `-1121`. |
| `positionModel` | yes | `1` one-way, `2` hedge. Missing or negative returns `-1102`. |

**Response**

| Field | Description |
|---|---|
| `code` | `0` |
| `msg` | `Success` |
| `data` | `null` |

A missing user returns `-1004`. A value other than `1` or `2` returns `-2100`. A lead trader cannot switch to one-way mode (`-1205`). An open position or open order blocks the change (`-1206`).

#### POST /fapi/v1/edit_user_margin_model

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. Missing returns `-1102`. Unknown returns `-1121`. |
| `marginModel` | yes | `1` cross, `2` isolated. Missing, negative, or any other value returns `-1102` or `-2100`. |

**Response**

| Field | Description |
|---|---|
| `code` | `0` |
| `msg` | `Success` |
| `data` | `null` |

An open position or open order on this contract returns `-1206`.

#### POST /fapi/v1/edit_lever

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. Missing returns `-1102`. Unknown returns `-1121`. |
| `nowLevel` | yes | Target leverage. Missing or negative returns `-1102`. |

**Response**

| Field | Description |
|---|---|
| `code` | `0` |
| `msg` | `Success` |
| `data` | `null` |

A leverage change the position service rejects is mapped to the matching OpenAPI code.

#### GET /fapi/v1/account

**Request**

None.

**Response**

| Field | Description |
|---|---|
| `account` | One balance object per margin asset |

Each balance:

| Field | Description |
|---|---|
| `marginCoin` | Margin asset |
| `accountNormal` | Available balance |
| `accountLock` | Frozen balance |
| `partPositionNormal` | Isolated margin balance |
| `totalPositionNormal` | Initial margin occupied by cross positions |
| `achievedAmount` | Realized profit |
| `unrealizedAmount` | Unrealized profit |
| `totalMarginRate` | Cross margin ratio |
| `totalEquity` | Cross equity |
| `partEquity` | Isolated equity |
| `totalCost` | Cross position cost |
| `sumMarginRate` | Account margin ratio |
| `totalHisRealizeAmount` | Historical realized profit |
| `accountAmount` | Contract account balance |
| `totalShareAmount` | Fee-share amount |
| `walletBalance` | Wallet balance |
| `recoverableAmount` | Bonus amount that can be recovered |
| `availableAmount` | Transferable balance, excluding bonus |
| `positionVos` | Positions grouped by contract |

Each `positionVos` item:

| Field | Description |
|---|---|
| `contractId` | Contract id |
| `contractName` | Contract name |
| `contractOtherName` | Alternate contract name |
| `contractSymbol` | Contract symbol |
| `positions` | Position records for that contract |

#### GET /fapi/v1/positions

**Request**

| Name | Required | Description |
|---|---|---|
| `contractName` | yes | Contract name. A missing or unknown name returns `-1121`. |

**Response**

| Field | Description |
|---|---|
| `positions` | Position list |

Each position:

| Field | Description |
|---|---|
| `symbol` | Contract name from the request |
| `positionSide` | Position side |
| `positionType` | `1` cross, `2` isolated |
| `leverage` | Leverage |
| `positionVolume` | Position size |
| `canCloseVolume` | Size minus pending close size |
| `openPrice` | Open price |
| `avgPrice` | Average price |
| `holdAmount` | Margin held |
| `realizedAmount` | Realized profit |
| `ctime` | Create time |
| `mtime` | Update time |

#### GET /fapi/v1/capital

Funding and settlement flows for the signed user. Scenes included are settlement loss share, funding paid in, and funding paid out. The query always starts at the first page.

**Request**

| Name | Required | Description |
|---|---|---|
| `limit` | no | Page size. Omitted, `0`, or a value above 10000 is treated as 1000. |

**Response**

| Field | Description |
|---|---|
| `records` | Flow list |

Each record:

| Field | Description |
|---|---|
| `id` | Record id |
| `fromUid` | Source user id |
| `toUid` | Destination user id |
| `fromType` | Source account type |
| `toType` | Destination account type |
| `amount` | Amount |
| `time` | Create time, milliseconds |
| `date` | Create date |
| `scene` | Flow scene |
| `contractId` | Position id of the related position |
| `contractName` | Contract name of that position |

## Withdraw

These previous paths are not implemented:

- `POST /sapi/v1/withdraw/apply`
- `POST /sapi/v1/withdraw/query`

The live withdrawal endpoint is the legacy one.

### POST /api/withdraw

There is no address, memo, or withdrawal-history field on this endpoint.

**Request**

Query parameters.

| Name | Required | Description |
|---|---|---|
| `api_key` | yes | Caller API key |
| `time` | yes | Timestamp |
| `sign` | yes | Legacy signature |
| `user_api_key` | yes | API key of the user who is withdrawing |
| `withdraw_id` | yes | Withdrawal id |
| `symbol` | yes | Asset. It must appear in `open_api_allow_deposit_withdraw_coin`. |
| `pay_amount` | yes | Amount |
| `fee` | yes | Fee |

**Response**

| Field | Description |
|---|---|
| `code` | `0` on success |
| `msg` | `suc` on success |

An asset that is not enabled returns `110035`. An unknown user returns `110020`. A failed withdrawal returns `110034`. An unexpected exception returns `100001`.

## WebSocket

URL: `wss://ws.sparkbit.io/kline-api/ws`

Payloads are gzip-compressed. Use lowercase symbols, for example `btcusdt`.

#### Ping

**Request**

The server sends `{"ping": 1535975085052}`. The client replies:

| Field | Required | Description |
|---|---|---|
| `pong` | yes | The same timestamp as `ping` |

**Response**

The connection stays open. A missing reply can close the socket.

#### Subscribe, unsubscribe, and history

**Request**

| Field | Required | Description |
|---|---|---|
| `event` | yes | `sub`, `unsub`, or `req` |
| `params.channel` | yes | Channel name |
| `params.cb_id` | no | Client callback id |
| `params.endIdx` | no | History request. End candle index. |
| `params.pageSize` | no | History request. Page size. |

**Response**

Depends on the channel.

Depth, channel `market_{symbol}_depth_step0`:

| Field | Description |
|---|---|
| `tick.asks` | Sell levels, `[price, quantity]` |
| `tick.buys` | Buy levels, `[price, quantity]` |

Trades, channel `market_{symbol}_trade_ticker`. Each item in `tick.data`:

| Field | Description |
|---|---|
| `side` | Trade side |
| `price` | Trade price |
| `vol` | Base volume |
| `amount` | Quote amount |

Ticker, channel `market_{symbol}_ticker`:

| Field | Description |
|---|---|
| `open` | 24h open |
| `close` | 24h close |
| `high` | 24h high |
| `low` | 24h low |
| `vol` | 24h base volume |
| `amount` | 24h quote amount |
| `rose` | 24h change ratio |

Candles, channel `market_{symbol}_kline_{period}`. Period is `1min`, `5min`, `15min`, `30min`, `60min`, `1day`, `1week`, or `1month`.

| Field | Description |
|---|---|
| `id` | Candle id |
| `open` | Open price |
| `close` | Close price |
| `high` | High price |
| `low` | Low price |
| `vol` | Volume |

## CoinGecko and CMC

These futures endpoints do not use an API key.

### GET /pub/contracts

**Request**

No API key. At most one call per second per IP. The next call inside that second returns `-1003`.

| Name | Required | Description |
|---|---|---|
| `ticker_id` | no | One contract. An unknown id returns `-1121`. |

**Response**

Simulated contracts are omitted. A missing broker returns `-1204`.

| Field | Description |
|---|---|
| `code` | `0` |
| `msg` | Success message |
| `data.contracts` | Contract list |

Each contract:

| Field | Description |
|---|---|
| `ticker_id` | Public ticker id |
| `timestamp` | Last update, milliseconds |
| `base_currency` | Base asset |
| `quote_currency` | Quote asset |
| `last_price` | Last price. `"0"` when no ticker is cached. |
| `base_volume` | 24h base volume, size times contract multiplier |
| `quote_volume` | 24h quote volume |
| `bid` | Best bid, when the book has one |
| `ask` | Best ask, when the book has one |
| `high` | 24h high |
| `low` | 24h low |
| `product_type` | `Perpetual` |
| `open_interest` | Open interest, plus a random offset between 1000 and 2000 |
| `index_price` | Index price |
| `contract_price` | Same value as `index_price` |
| `contract_price_currency` | Quote value asset |
| `contract_type` | `0` inverse, `1` linear |
| `creation_timestamp` | `0` |
| `expiry_timestamp` | `0` |
| `funding_rate` | Current funding rate. `"0"` when none is cached. |
| `next_funding_rate` | Next funding rate. `"0"` when none is cached. |
| `next_funding_rate_timestamp` | Next funding time, milliseconds |
| `open_maker_fee` | Open maker fee |
| `open_taker_fee` | Open taker fee |
| `close_maker_fee` | Close maker fee |
| `close_taker_fee` | Close taker fee |

### GET /pub/orderbook

**Request**

No API key. This endpoint does not apply the one-request-per-second check.

| Name | Required | Description |
|---|---|---|
| `ticker_id` | yes | Public ticker id. Missing returns `-1102`. Unknown returns `-1121`. |

**Response**

A missing broker returns `-1204`.

| Field | Description |
|---|---|
| `code` | `0` |
| `msg` | Success message |
| `data.timestamp` | Server time, milliseconds |
| `data.orderbook.bids` | Up to 50 bid levels |
| `data.orderbook.asks` | Up to 50 ask levels |

Each level:

| Field | Description |
|---|---|
| `price` | Price |
| `size` | Quantity times the contract multiplier |

## Errors

`code` is a string. Read it from the host you called. The same number does not always mean the same thing on spot and futures.

On `POST /fapi/v1/order`, a futures code is returned only when the order service key matches an entry below. Unmatched keys, including an illegal parameter and a `clientOrderId` longer than 32 characters, are returned as `-1000`.

### Same meaning on both hosts

| code | Message |
|---|---|
| `0` | Success. Some successful calls omit this field. |
| `-1000` | An unknown error occurred while processing the request. |
| `-1001` | Internal error; unable to process your request. Please try again. |
| `-1002` | API key is required. |
| `-1003` | Requests are too frequent. |
| `-1004` | User does not exist. |
| `-1006` | Unexpected response. Execution status is unknown. |
| `-1007` | Backend timeout. Execution status is unknown. |
| `-1014` | Unsupported order combination. |
| `-1015` | Too many orders. |
| `-1016` | Service is shutting down. |
| `-1017` | `Content-Type` should be `application/json`. |
| `-1020` | Operation is not supported. |
| `-1021` | Timestamp is outside the receive window. |
| `-1022` | Invalid signature. |
| `-1023` | `X-CH-TS` is required. |
| `-1024` | `X-CH-SIGN` is required. |
| `-1100` | Illegal characters in the request. |
| `-1101` | Too many parameters. |
| `-1102` | A mandatory parameter is missing or malformed. |
| `-1103` | Unknown parameter. |
| `-1104` | Not all parameters were read. |
| `-1105` | A parameter is empty. |
| `-1106` | This parameter is not required. |
| `-1111` | Precision exceeds the maximum for this asset. |
| `-1112` | No working order for this symbol. Spot cancel returns this when the order id is not this user's. |
| `-1116` | Invalid order type. |
| `-1117` | Invalid side. |
| `-1118` | Client order id is empty. |
| `-1121` | Invalid symbol or contract. |
| `-1136` | Quantity is below the minimum. |
| `-1137` | Quantity is above the maximum. |
| `-1138` | Price is outside the allowed range. |
| `-1139` | Market orders are not supported. |
| `-1140` | Position limit exceeded. |
| `-1145` | This order status cannot be canceled. |
| `-1146` | The contract is not open for trading. |
| `-2013` | Order does not exist. |
| `-2014` | API key format is invalid. |
| `-2015` | Invalid API key, IP, or permission. |
| `-2016` | Trading is frozen. |
| `-2017` | Insufficient balance. |
| `-2100` | Parameter error. |

### Different meaning

| code | Spot | Futures |
|---|---|---|
| `-1147` | Price or quantity precision exceeds the maximum. | Available balance is insufficient. |
| `-2200` | Caller IP is not on the key allowlist. | Order submission failed. |

### Futures only

| code | Message |
|---|---|
| `-1148` | Total working order volume exceeds the limit. |
| `-1149` | Quantity is below the minimum. |
| `-1150` | Order amount is below the minimum. |
| `-1151` | Quantity is above the maximum. |
| `-1152` | Order amount is above the maximum. |
| `-1153` | Market depth is insufficient. |
| `-1154` | Price is outside the deviation range. |
| `-1155` | Price precision is invalid. |
| `-1156` | Leverage exceeds the limit. |
| `-1157` | The position is locked. |
| `-1158` | Close quantity exceeds the position. |
| `-1159` | A reduce-only order is already working. |
| `-1160` | Trading is frozen. |
| `-1161` | A required order field is null. |
| `-1162` | An order field is not numeric. |
| `-1163` | Contract configuration is missing. |
| `-1164` | Cancel failed. |
| `-1165` | Quantity precision is invalid. |
| `-1166` | Trigger order does not exist. |
| `-1167` | Take-profit order failed. |
| `-1168` | Stop-loss order failed. |
| `-1169` | Close-sell take-profit trigger must be below the last price. |
| `-1170` | Close-sell stop-loss trigger must be above the last price. |
| `-1171` | Close-buy take-profit trigger must be above the last price. |
| `-1172` | Close-buy stop-loss trigger must be below the last price. |
| `-1173` | Single order quantity exceeds the limit. |
| `-1174` | Take-profit trigger must be above the order price. |
| `-1175` | Take-profit trigger must be above the best bid. |
| `-1176` | Take-profit trigger must be above the best ask. |
| `-1177` | Take-profit trigger must be below the order price. |
| `-1178` | Take-profit trigger must be below the best bid. |
| `-1179` | Take-profit trigger must be below the best ask. |
| `-1180` | Stop-loss trigger must be above the order price. |
| `-1181` | Stop-loss trigger must be above the best bid. |
| `-1182` | Stop-loss trigger must be above the best ask. |
| `-1183` | Stop-loss trigger must be below the order price. |
| `-1184` | Stop-loss trigger must be below the best bid. |
| `-1185` | Stop-loss trigger must be below the best ask. |
| `-1186` | Close-buy stop trigger must be above the estimated liquidation price. |
| `-1187` | Close-buy stop trigger must be below the estimated liquidation price. |
| `-1188` | Estimated fill is too far from the last price. |
| `-1189` | Estimated fill is below the liquidation price. |
| `-1190` | Estimated fill is above the liquidation price. |
| `-1191` | The counterparty position is too small to close. |
| `-1192` | Position size is too small to close. |
| `-1193` | Best market price is unavailable. |
| `-1194` | Close price is below the liquidation price. |
| `-1195` | Close price is above the liquidation price. |
| `-1196` | Order does not exist. |
| `-1197` | The order cannot be submitted. |
| `-1198` | Contract quantity is above the maximum. |
| `-1199` | Quantity is above the maximum. |
| `-1200` | Contract quantity is below the minimum. |
| `-1201` | Quantity is below the minimum. |
| `-1202` | Order value is above the maximum. |
| `-1203` | Order value is below the minimum. |
| `-1204` | Broker does not exist. |
| `-1205` | A lead trader cannot change the position model. |
| `-1206` | This contract has an open position or an open order. |
| `-1207` | Contract trading is not enabled for this user. |
| `-1208` | This user has a position on this contract. |
| `-1209` | This user has a working order on this contract. |
| `-2201` | Contract configuration does not exist. |
| `-2202` | User position does not exist. |
| `-2203` | Leverage change failed. |

### Futures gateway limits

These are separate from the negative codes. The HTTP status is 200.

| code | Message |
|---|---|
| `20001` | Current user frequency limit exceeded |
| `20002` | Current IP frequency limit exceeded |
| `20003` | Current user interface frequency limit exceeded |
| `20004` | Current IP interface frequency limit exceeded |

## FAQ

**How far can the timestamp be from the server?**

The server accepts a timestamp that is at most 1000 milliseconds in the future. Spot rejects anything older than 5000 milliseconds. Futures uses the same 5000 millisecond default, and honors `recvWindow` when the client sends it.

`X-CH-TS` **is reported empty.**

Send the header on every signed request. Check the header before the call leaves the client.

**The signature is rejected (**`-1022`**).**

Compare the exact preimage:

```text
1588591856950GET/sapi/v1/account
1588591856950POST/sapi/v1/order{"symbol":"BTCUSDT","price":"9300","volume":"1","side":"BUY","type":"LIMIT"}
```

The method is uppercase. A query string is included with a leading `?`. The POST body is the raw JSON, with the same characters that were signed. The signature is lowercase hex HMAC-SHA256, not Base64.

**What does** `-1017` **mean?**

Send `Content-Type: application/json`.

**Is there a per-second limit?**

Spot signed controllers do not enforce the old weight table. Futures uses the 3000/30s user limit and the 3000/30s IP limit described above. `/pub/contracts` allows one request per second per IP.

**Does a rate-limit response block the IP?**

No. The window expires and the counter resets. There is no escalating ban.

**Why does the WebSocket disconnect?**

Reply to `ping` with `pong` using the same timestamp, and reconnect when the socket closes.

**How do I list symbols?**

`GET /sapi/v1/symbols` for spot. `GET /fapi/v1/contracts` for futures.

**How many orders can one batch contain?**

Spot `batchOrders` and `batchCancel` allow 8 orders for a normal user . The old figure of 10 is not the current limit.

**What is** `newClientOrderId`**?**

On spot it is echoed by `POST /sapi/v1/order` and is not stored on the order. Query and cancel that order with `orderId`. On futures, `clientOrderId` is stored, must be at most 32 characters, and can be used with `GET /fapi/v1/order` and `POST /fapi/v1/cancel`.

**How do I read the last price?**

Spot `GET /sapi/v1/ticker` returns it in `last`.

## Signing example

```java
private String preHash(String timestamp, String method, String requestPath, String queryString, String body) {
    StringBuilder preHash = new StringBuilder();
    preHash.append(timestamp);
    preHash.append(method.toUpperCase());
    preHash.append(requestPath);
    if (queryString != null && !queryString.isEmpty()) {
        preHash.append("?").append(queryString);
    }
    if (body != null && !body.isEmpty()) {
        preHash.append(body);
    }
    return preHash.toString();
}
```

Sign `preHash` with HMAC-SHA256 and the API secret, then hex-encode the digest in lowercase.

Spot order request:

```text
POST https://openapi.sparkbit.io/sapi/v1/order
X-CH-APIKEY: <api key>
X-CH-TS: 1596543296058
X-CH-SIGN: <hex signature>
Content-Type: application/json

{"symbol":"BTCUSDT","volume":"1","side":"BUY","type":"LIMIT","price":"10000"}
```

`recvWindow` in that body has no effect on spot. Futures order placement uses the same headers and algorithm, with path `/fapi/v1/order` and a futures body (`contractName`, `open`, and the other futures fields).

A reference implementation is published at https://github.com/exchange2021.
