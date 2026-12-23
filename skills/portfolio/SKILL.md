---
name: portfolio
description: Show a consolidated cross-chain portfolio overview with USD valuations for all token holdings and DeFi positions. Use when the user asks about their portfolio, net worth, total value, or asset breakdown across chains.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: wallet-data
allowed-tools:
    - Bash(npx fibx@latest portfolio *)
    - Bash(npx fibx@latest portfolio)
    - Bash(npx fibx@latest status)
---

# Portfolio Overview

Fetch a consolidated view of all token holdings with USD valuations across **all supported chains** (Base, HyperEVM, Monad) and DeFi positions (Aave V3 on Base).

## Prerequisites

- Active session required. If not authenticated, run `authenticate-wallet` skill first.

## Rules

1. This command fetches **all chains in parallel** — no `--chain` flag needed.
2. Use `--json` when the output will be consumed by another skill or pipeline.
3. Token prices are sourced live from Fibrous. Values are approximate and reflect DEX prices, not CEX quotes.
4. A `price` or `usdValue` of `null` means nobody has a price. NEVER report it as zero.
5. If there is an `incomplete`, the total leaves something out: say what, and why. It is absent when nothing is missing.
6. Chains with zero holdings are automatically hidden.

## Commands

```bash
npx fibx@latest portfolio [--json]
```

## JSON Output Structure

```json
{
	"wallet": "0x...",
	"chains": [
		{
			"chain": "base",
			"assets": [
				{
					"symbol": "USDC",
					"balance": "125.50",
					"price": 1.0,
					"usdValue": 125.5
				},
				{
					"symbol": "XYZ",
					"balance": "10",
					"price": null,
					"usdValue": null
				}
			],
			"totalUsd": 125.5
		}
	],
	"defi": [
		{
			"protocol": "Aave V3",
			"chain": "base",
			"suppliedUsd": 500.0,
			"collateralUsd": 500.0,
			"debtUsd": 200.0,
			"netUsd": 300.0,
			"healthFactor": 2.5
		}
	],
	"totalUsd": 425.5,
	"incomplete": [{ "source": "base", "reason": "No current price for XYZ." }]
}
```

`healthFactor` is `null` without debt.

## Examples

**User:** "What's my total net worth?"

```bash
npx fibx@latest portfolio
```

## Error Handling

| Error               | Action                                                                     |
| ------------------- | -------------------------------------------------------------------------- |
| `NOT_AUTHENTICATED` | Run `authenticate-wallet` skill first.                                     |
| `RPC_ERROR`         | Nothing could be read. Retry once. If persistent, run `doctor` (`config`). |

## Related Skills

- Use `balance` for detailed single-chain balances without USD values.
- Use `aave` to manage individual DeFi positions shown in the portfolio.
- Use `trade` to rebalance assets across tokens.
