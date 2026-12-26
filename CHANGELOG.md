# Changelog

## 0.2.2 (2026-12-26)

README only: the code is the same as 0.2.1.

- The polling loop asks with `format: "bare"`, so a repeated call is free when nothing has changed. Before, every repeat
  was paid for.
- Every `standard` and `raw` example names its markets, which costs less: a call that names none pays for every market in
  the feed.

## 0.2.1 (2026-12-25)

- An `eventIds` list with no id in it is refused with an error. It was sent as an empty value, which the API then read as
  every event: on the raw board, at the whole board's price.
- The description and the README say in plain words what the API serves.

## 0.2.0 (2026-11-18)

- `eventsState()` and `eventsChanges()`: each event's state in one region, and the changes after a position.
- Historical odds: `historyRaw()`, `historyEvent()`, `closing()`, `historyFiles()` and `downloadFile()`, which
  resolves with the file's bytes. The priced ones take `quote: true` and the `maxTokens` option.
- Regions: `raw()` takes one region code or several international codes in one call (`region: ["us", "global"]`),
  and a list reply's `meta.regions` is typed. `inPlay` is typed on `raw()`, `event()` and `odds()`.
- README: the regions, the `region_required`, `product_not_in_region` and `date_out_of_range` error codes, and
  in-play prices.

## 0.1.1 (2026-10-11)

README and package page only: the code is the same as 0.1.0.

- A "Get a key" section: where to sign up, and what the Free plan gives you.
- Links to the other OddsRelay clients, the MCP server, the Google Sheets template, the examples and the docs.

## 0.1.0 (2026-10-09)

First version, written against the OddsRelay API's OpenAPI document `2026-07-08`.

- One method per GET route: `odds`, `raw`, `event`, `sports`, `events`, `bookmakers`, `regions`, `coverage`,
  `status`, `health`, `usage`, `pricing`, `openapi`, `healthz`.
- The key from `ODDSRELAY_KEY` or the `apiKey` option, sent only as a Bearer header.
- `Accept-Encoding: gzip` on every request.
- ETags kept per URL, once a reply's body has arrived whole, and sent back as `If-None-Match`; a 304 resolves
  with `notModified: true`.
- `quote: true` passes through, and the `maxTokens` option quotes before the call.
- A 429 waits for `Retry-After`, up to three tries in all; a `Retry-After` longer than a minute throws at once.
- A key that an HTTP header cannot carry is refused when the client is created, and never echoed.
- `OddsRelayError` with the API's `code` and `requestId`; `InsufficientTokensError` for a 402.
- `tokens` and `rateLimit` from the response headers on every result and error.
- `CONTRACT_VERSION` exported.
