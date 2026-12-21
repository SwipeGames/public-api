---
id: changes-log
title: Changes Log
slug: /changes-log
---

# Changes Log

## 1.13.0

- Core: the request bodies of [Create new game](/core/create-new-game), [Create new free rounds campaign](/core/create-new-free-rounds-campaign) and [Cancel/Delete free rounds campaign](/core/cancel-delete-free-rounds-campaign) allow no fields other than those in their schema (`additionalProperties: false`). The server checks these bodies against the schema before it checks the signature. See [Request body validation](/authn#request-body-validation). (ENG-3195)
  - From this release: a top-level key that spells `cID` in another letter case (for example `CID` or `cid`) returns `400`.
  - After a transition period (ENG-3211), these cases also return `400` with no `code`: an unknown top-level field; `null` in a field; a missing required field (for example `platform` or `demo`); a `platform` other than `desktop` / `mobile`; an `initDemoBalance` that does not match its pattern, also when `demo` is `false`; a `quantity` or `betLine` below `1`. Until then the server accepts such a body as before.
  - [Cancel/Delete free rounds campaign](/core/cancel-delete-free-rounds-campaign) now documents its `400` response.

## 1.12.1

- Integration: the [Win](/swipegames-integration/win) field `bonusID` now names only a promo item, sent as a separate `regular` win with the amount `"0"`. The collected bonus money is paid at each configured bonus step as a separate `regular` win with neither `bonusID` nor `frID`. See [Free Rounds](/free-rounds#how-to-handle-free-rounds-on-integration). (ENG-3035)

## 1.12.0

- Integration: added the optional field `bonusID` to the [Win](/swipegames-integration/win) request. It names the promo bonus (for example `chips_500`) that a separate `regular` win pays. It is never sent with `frID`. (ENG-2957)

## 1.11.1

- Integration: a [Bet](/swipegames-integration/bet) answered with any 5xx status (not only 500) or a timeout is refunded. A 4xx is never refunded. See [Retry and refund policies](/swipegames-integration#retry-and-refund-policies). (ENG-2768)

## 1.11.0

- Integration: added the value `purchase` to the `type` of the [Bet](/swipegames-integration/bet) request. `purchase` identifies a payment without gameplay. The amount is the full debit. No win call follows. Available only for supported games and integrations. (ENG-2948)

## 1.10.11

- Core: documented that a currency must be enabled for your client. [Create new game](/core/create-new-game) (`demo` and `real`) and [Create new free rounds campaign](/core/create-new-free-rounds-campaign) in a currency that is not enabled return `400` with code `currency_not_supported`. [Get Games' Information](/core/get-games-information) lists only the enabled currencies in `currencies` and `betLines`. By default every currency is enabled. See [Currencies enabled for your client](/currencies#currencies-enabled-for-your-client) (ENG-2683).

## 1.10.10

- Go directive 1.27.3 (ENG-2678)

## 1.10.9

- security: bump golang.org/x/net to v0.61.0 and github.com/getkin/kin-openapi to v0.152.0; Go directive 1.26.10 (ENG-1900)

## 1.10.8

- **Correction:** removed the statement added in 1.10.7 that a negative `balance` in a 200 answer is treated as an unreadable balance (bet refunded, win retried, refund retried, balance call fails). The platform does not check the sign of a `balance` you return. The rule stays the same: never answer with a negative `balance`. See [Amounts and balances](/swipegames-integration#amounts-and-balances).

## 1.10.7

- Integration: all `amount` and `balance` fields of the [Integration Adapter API](/swipegames-integration) are documented as non-negative and never signed. Zero stays valid for a win amount (a round without a win sends `0`) and for a balance. A negative `balance` in a 200 answer is treated as an unreadable balance: the bet is refunded, the win is retried, the refund is retried, the balance call fails. See [Amounts and balances](/swipegames-integration#amounts-and-balances).
- Core: added `pattern: '^(0|[1-9]\d*)(\.\d+)?$'` and the non-negative rule to `initDemoBalance` in [Create new game](/core/create-new-game), and to `maxBet` in the free rounds info response and in bet lines. The generated Zod schemas and PHP models now reject a signed value in these fields; the generated Go types are unchanged.
- Docs: the [Decimal places](/currencies#decimal-places) section states that amounts and balances are never signed.
- Integration: the [Refund](/swipegames-integration/refund) description now states that a refund is sent only for a bet.
- Docs: the Integration Skill and the AI prompts on the [Integration Tools](/tools) page now state the non-negative balance rule. The skill also states the correct Free Rounds handling: free bets and free wins do not change the player's balance; only the bonus withdrawal does.

## 1.10.6

- Core: removed `maximum: 99` from `betLine` in [Create new free rounds campaign](/core/create-new-free-rounds-campaign). The highest valid value is the number of bet lines configured for the game and currency, as returned in `betLines` by [Get Games' Information](/core/get-games-information). The generated clients no longer reject a `betLine` above 99.
- Core: documented the `400` response of [Create new free rounds campaign](/core/create-new-free-rounds-campaign). A `betLine` that is not configured for the game and currency now returns `400` with the number of configured bet lines in the message (it returned `500` before).
- Core: removed `maximum: 99` from `quantity` in [Create new free rounds campaign](/core/create-new-free-rounds-campaign). The platform does not limit the number of free rounds to 99.
- Docs: the [Bet Lines](/free-rounds-bet-lines) page now points to [Get Games' Information](/core/get-games-information) for the bet lines configured for each game.

## 1.10.5

- Docs: updated the decimal places in the list of [supported currencies](/currencies) — `DOT` 10, `LUNA` 6, `SHIB` 18, `UNI` 18, `XLM` 7.

## 1.10.4

- Docs: added Dutch (`nl`) to the list of [supported locales](/locales).

## 1.10.3

- Docs: updated the list of [supported currencies](/currencies) — removed `TON`, `milliTON`, `microTON` and `nanoTON`.

## 1.10.2

- Docs: sync the [Locales](/locales) list with the backend — added `zh_cn`, `cs`, `fi`, `el`, `hu`, `it`, `no`, `pl`.
- Core: document the `initDemoBalance` lifecycle in `POST /create-new-game` — it is applied only when the demo balance is first created for a (`cID`, `extCID`, `user.id`, `currency`) combination, it is ignored for a user that already has a demo balance, and no Public API operation updates the demo balance after creation.

## 1.10.1

- Integration: fix `Win` reverse call docs — `amount` and `type` described the bet instead of the win; corrected win/refund response `txID` examples.
- Core: fix `GET /free-rounds` `id` description ("free bet" → "free rounds identifier").
- Docs: fix `authn` signing examples to use a valid `locale` (`en_us` instead of `en-US`).

## 1.10.0

- Core: added the optional `fallbackToDefaultLocale` flag to [Create new game](/core/create-new-game). When `true` and the requested `locale` is not supported, the game is created with the default locale (`en_us`) instead of returning `400 locale_not_supported`. Documented the default locale on the [Locales](/locales) page.
- Core: corrected the documented error responses of [Create new game](/core/create-new-game) to match the implementation — added the previously-undocumented `400` (`currency_not_supported` / `locale_not_supported`) and `403` (`account_blocked` / `game_not_found`) responses, each listing only the error codes it actually returns (the `401` / `500` responses no longer advertise business error codes).

## 1.9.0

- Core: added `GET /free-rounds` to read a free-rounds campaign by its internal `id` or external `extID` — returns status source data (quantity, maxBet, maxMult, currency, validity window, and cancellation).

## 1.8.2

- Updated the list of [supported currencies](/currencies).
- **Correction:** fiat currencies carry **up to** 2 decimal places — some (`JPY`, `KRW`, `VND`, …) carry none. The Integration Adapter spec previously said we support 2 decimal places for all fiat currencies. If you assumed exactly 2 everywhere, re-check your rounding.

## 1.8.1

- Go: dropped the unused `github.com/swipegames/platform-lib-common` dependency, so importing the Go packages no longer requires access to a private module.

## 1.8.0

- Added the `currencyFilters` and `additionalCurrencies` query parameters to [Get Games Information](/core/get-games-information), letting you narrow each game's `currencies` and `betLines` to the currency types you support. Omitting `currencyFilters` returns all non-virtual currencies, as before.

## 1.7.5

- Games: added live demo reference to swipegames.io/games

## 1.7.4

- no changes

## 1.7.3

- Add a **Game Session** entry to the [Terms](/terms#game-session) glossary and remove the standalone Game Session page.
- Document the `gameURL` and `gsID` fields of the [Create New Game](/core/create-new-game) response.
- Clarify that the response `gsID` (Swipe Games's Game Session ID) is **not** the request `sessionID` (your external session reference) — in both the Core and Integration Adapter API specs and the integration docs.

## 1.7.2

- Publish the **Swipe Games Integration Skill** — an [Agent Skill](https://agentskills.io) that teaches an AI coding agent the whole integration (Core API + the four signed reverse calls), covering the official Node, Go, and PHP SDKs plus working directly against the HTTP API for any other language. Install with `npx skills add swipegames/public-api`.
- **Correction:** Integration Adapter `amount`/`balance` fields are **decimal strings in the currency's main unit** (e.g. `"0.90"` = €0.90), **not** the smallest unit. The OpenAPI spec was always correct; this fixes the AI-integration guidance (skill + prompts) that previously described them as smallest-unit (`"1000"`). If you integrated against the old wording, re-check your money handling.
- Rename the [Integration Tools](/tools) page (formerly "Integration SDKs", at `/sdks`) and reframe it so the Integration Skill is the recommended path, alongside the official SDKs and per-language AI prompts (now including a "No SDK / other language" prompt). No API changes.

## 1.7.1

- no changes

## 1.7.0

- Add optional `horizontal_337x181` image (337:181 aspect) to `GameInfoImages` in the [Get Games](/core/get-games-information) response (Core API). Backward compatible — the field is optional.

## 1.6.2

- Remove hardcoded game ID table from the Games page. Available games are configured per integration — use the [Get Games](/core/get-games-information) API endpoint to retrieve the list for your specific integration.

## 1.6.1

- Fix game name typo in the games list: `Tripple Nipple` → `Triple Nipple`.

## 1.6.0

- Add optional `excludeBetLines` query parameter to `GET /games` (Core API). When set to `true`, the `betLines` field is omitted from each game in the response, significantly reducing payload size for clients that don't need free-rounds bet-lines data.

## 1.5.1

- Document `gzip` response compression support on `GET /games` (Core API). The endpoint accepts an optional `Accept-Encoding: gzip` header — strongly recommended because the response can exceed 1 MB and the request may take 10–20 seconds. No API behavior changes; documentation only.

## 1.5.0

- Add optional `roundID` field to `RefundRequest` in the Integration Adapter API. This field identifies the game round associated with the refund and is optional for backward compatibility.
- Clarify `txID` uniqueness guarantees across all Integration Adapter API endpoints (bet, win, refund). `txID` is a UUID v4 with a 3-month rolling uniqueness window; use composite key (`txID` + `roundID`) for longer guarantees.
- Remove BETA label from documentation. Add support contact email to the navigation header.

## 1.4.0

- Add new game to the games list: `Chicken Fryer`.

## 1.3.1

- no changes

## 1.3.0

- Add new games to the games list: `Catch Ahegao`, `Tuna Bomber`, `Swipe Football`.

## 1.2.26

- Remove the following languages from API snippets: Swift, Kotlin, Dart, Objective-C, C, OCaml, and R.

## 1.2.25

- no changes

## 1.2.24

- no changes

## 1.2.23

- no changes

## 1.2.22

- no changes

## 1.2.21

- no changes

## 1.2.20

- no changes

## 1.2.19

- Add [Integration SDKs](https://swipegames.github.io/public-api/sdks) page to the documentation.

## 1.2.18

- no changes

## 1.2.17

- Update the "Refund" section in [Swipe Games Public Integration Adapter API page](https://swipegames.github.io/public-api/swipegames-integration#refund). The documentation clarify that when sending a 200 OK response to a `/refund` request, this should always have a valid body.

## 1.2.16

- no changes

## 1.2.15

- Add new game `Triple Nipple` to the games list.

## 1.2.14

- no changes

## 1.2.13

- no changes

## 1.2.12

- no changes

## 1.2.11

- Update regEx pattern for the `amount` field in `BetRequest` to allow decimals.

## 1.2.10

- no changes

## 1.2.9

- no changes

## 1.2.8

- Add documentation about 30-day limit for finite free rounds campaigns. Free rounds with a `validUntil` date must not exceed 30 days. Infinite free rounds (no `validUntil`) are still supported.

## 1.2.7

- no changes

## 1.2.6

- no changes

## 1.2.5

- no changes

## 1.2.4

- no changes

## 1.2.3

- no changes

## 1.2.2

- no changes

## 1.2.1

- Add sequence diagrams to "Swipe Games Public Integration Adapter API" page (/swipegames-integration)

## 1.2.0

- Added optional `initDemoBalance` field to `/create-new-game` request. Allows setting initial demo balance for demo mode games. Default is 10 000 USD equivalent.

## 1.1.2

- Added more information about free rounds processing.8

## 1.1.1

- Made `returnUrl` parameter optional in `/create-new-game`. The field is only used when games are launched via redirect (no iframe), so it should not always be required.

## 1.1.0

- Added new `GET /games` method to retrieve games list with related information (including game images).

## 1.0.1

- Added optional error code for core error responses.
  It allows game clients to programmatically handle specific error scenarios.

## 1.0.0

- Initial release of the Swipe Games Public API documentation.
