# Hosted SDK 2.0: Funloom Advanced Custom Games

Use this reference only when the game package runs in Funloom's Advanced Custom Game hosted iframe. A static H5 game deployed on its own site is an external game, not a Hosted game.

## Runtime And Package

- Import `connectHostedGame()` from `@funloom/sdk/hosted` and connect through the parent-host bridge.
- Install the current published `@funloom/sdk` package and import Hosted APIs from `@funloom/sdk/hosted`. Hosted SDK 2.0 names the bridge protocol; it is not an npm package version requirement.
- Do not use external-game OAuth, `appSecret`, Browser/Server clients, or OpenAPI for capabilities already exposed by the host.
- Local HTML or a normal local dev server does not provide the host bridge. Verify through Funloom creator testing.

## Configuration And Capabilities

Use `configuration.get()` for public configured scene and item data. Use `items.list/exchange/grant/consume()`, `ai.chat()`, `wallet.balance()`, and `recharge.open()` only when their capabilities are enabled for the current game/session.

For every configured item, use the returned `itemId`, `name`, `price`, and `quantity` as one snapshot for UI, exchange calculations, requests, results, and transaction metadata. Do not fall back to hardcoded platform-controlled item data after configuration loads. Block the action and show a recoverable configuration error when configuration is absent or ambiguous. Keep only game-owned gameplay rules, such as the cost to enter a level, in game code.

Refresh configuration before a paid or consuming action when stale data could charge the wrong offer. Public `HostedItemOptions` exposes `quantity`, `requestId`, and `signal`; do not invent `expectedPrice` or `expectedQuantity` SDK parameters. Use a new request ID for a new mutation or retry with an identical payload.

## AI

Configure stable `sceneCode` values in Funloom. The game owns system prompts, context, and call timing; pass conversation messages through `ai.chat()`. Funloom owns model availability, output limits, provider routing, usage measurement, and actual-usage charging. Do not send runtime provider, model, or charge overrides.

## Verification

Test the host handshake, runtime and user reads, enabled and disabled capability behavior, saves and conflict recovery, session end, and cleanup through creator testing. Rebuild the bundle and inspect the actual upload package for stale hardcoded item identity, price, quantity, or UI copy after changing configuration integration.

For method signatures, protocol envelopes, limits, and error codes, use the SDK repository's Hosted SDK API reference and package README. Do not copy external OpenAPI endpoints into the Hosted flow.
