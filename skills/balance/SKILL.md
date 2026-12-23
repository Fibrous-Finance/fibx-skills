---
name: balance
description: Check wallet balances (native and ERC-20 tokens) on Base, HyperEVM, or Monad.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: wallet-data
allowed-tools:
    - Bash(npx fibx@latest balance *)
    - Bash(npx fibx@latest balance)
    - Bash(npx fibx@latest status)
---

# Check Balance

Fetch wallet holdings: the native token and every token on Fibrous's list with a non-zero balance.

## Prerequisites

- Active session required. If not authenticated, run `authenticate-wallet` skill first.

## Rules

1. If the user specifies a chain, you MUST include `--chain <name>`.
2. If the user does NOT specify a chain, default to `base` and state it: _"Checking your balance on Base."_
3. Use `--json` when the output will be consumed by another skill or pipeline: `{ "wallet": "0x...", "chain": "base", "ETH": "0.5", "USDC": "12.3" }`.

## Chain Reference

| Chain    | Flag               | Native Token |
| -------- | ------------------ | ------------ |
| Base     | `--chain base`     | ETH          |
| HyperEVM | `--chain hyperevm` | HYPE         |
| Monad    | `--chain monad`    | MON          |

## Commands

```bash
npx fibx@latest balance [--chain <chain>] [--json]
```

## Parameters

| Parameter | Type   | Description                              | Required |
| --------- | ------ | ---------------------------------------- | -------- |
| `chain`   | string | `base` (default), `hyperevm`, or `monad` | No       |
| `json`    | flag   | Output as JSON                           | No       |

## Examples

**User:** "What's my Monad balance?"

```bash
npx fibx@latest balance --chain monad
```

## Error Handling

| Error                        | Action                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| `NOT_AUTHENTICATED`          | Run `authenticate-wallet` skill first.                                              |
| `RPC_ERROR`, `FIBROUS_ERROR` | A service did not answer. Retry once. If persistent, run `doctor` (`config` skill). |
| `WALLET_ERROR`               | The session file cannot be read. Show the message; it may hold the user's only key. |

## Related Skills

- Run this BEFORE `send`, `trade` or `aave supply` to verify sufficient funds.
- Use `portfolio` for a cross-chain overview with USD valuations.
