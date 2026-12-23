---
name: quote
description: Get a swap price quote without authentication. Check exchange rates, output amounts, minimum received and price impact for any token pair on Base, HyperEVM, or Monad, and list or look up the tokens a chain supports. No wallet or session required.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: read-only
allowed-tools:
    - Bash(npx fibx@latest quote *)
    - Bash(npx fibx@latest tokens *)
    - Bash(npx fibx@latest tokens)
---

# Quote / Price Check

> **No wallet or session required.** This is the fastest way to explore what FibX can do.

## Prerequisites

- None. This skill works without authentication.

## Rules

1. This skill does NOT require authentication. Do NOT run `status` or `balance` before quoting.
2. If the user specifies a chain, you MUST include `--chain <name>`. If not specified, default to `base` and state it.
3. Default slippage is **0.5%**. Only include `--slippage` if the user explicitly requests a different value.
4. Report `minReceived` and `priceImpact` with the price. An impact of `unknown` means a price is missing, not that it is zero.
5. To execute the swap, transition to the `trade` skill and pass the quote's `minReceived` as `--min-received`.
6. For Wrap/Unwrap pairs (e.g. ETH → WETH), the quote shows a 1:1 rate, without `minReceived` or `priceImpact` — this is expected.

## Chain Reference

| Chain    | Flag               | Native Token |
| -------- | ------------------ | ------------ |
| Base     | `--chain base`     | ETH          |
| HyperEVM | `--chain hyperevm` | HYPE         |
| Monad    | `--chain monad`    | MON          |

## Commands

```bash
npx fibx@latest quote <amount> <from_token> <to_token> [--chain <chain>] [--slippage <n>] [--json]
npx fibx@latest tokens [query] [--chain <chain>] [--json]
```

## Parameters

| Parameter    | Type   | Description                                         | Required |
| ------------ | ------ | --------------------------------------------------- | -------- |
| `amount`     | number | Whole tokens with a dot: `1.5`, not `1,5` or `$100` | Yes      |
| `from_token` | string | Source token symbol or address                      | Yes      |
| `to_token`   | string | Target token symbol or address                      | Yes      |
| `query`      | string | Part of a token's symbol, name or address           | No       |
| `chain`      | string | `base` (default), `hyperevm`, or `monad`            | No       |
| `slippage`   | number | Slippage tolerance in %, 0.01 to 50 (default `0.5`) | No       |
| `json`       | flag   | Output as JSON                                      | No       |

## Examples

**User:** "How much USDC would I get for 0.01 ETH?"

```bash
npx fibx@latest quote 0.01 ETH USDC --json
```

```json
{
	"input": "0.01 ETH",
	"output": "~15.461954 USDC",
	"rate": "1 ETH ≈ 1546.2 USDC",
	"minReceived": "15.384645 USDC",
	"priceImpact": "0.17%",
	"slippage": "0.5%",
	"router": "0x...",
	"chain": "base"
}
```

**User:** "Which dollar tokens are there on Monad?"

```bash
npx fibx@latest tokens usd --chain monad
```

## Error Handling

| Error                        | Action                                                              |
| ---------------------------- | ------------------------------------------------------------------- |
| `TOKEN_NOT_SUPPORTED`        | Not on this chain's list. Search it with `tokens <query>`.          |
| `TOKEN_AMBIGUOUS`            | Several tokens share the symbol. Ask which address the user means.  |
| `ROUTE_NOT_FOUND`            | No way to trade this pair and amount. Try a smaller amount.         |
| `INVALID_AMOUNT`             | The message says how to write it.                                   |
| `FIBROUS_ERROR`, `RPC_ERROR` | A service did not answer. Retry once, then run `doctor` (`config`). |

## Related Skills

- Use `trade` to execute the swap after checking the quote.
- Use `balance` to check if you have enough tokens before trading.
