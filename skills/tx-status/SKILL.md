---
name: tx-status
description: Look up the outcome of a transaction on Base, HyperEVM, or Monad, and list what FibX signed on this machine. Use when a transaction ended without a clear result.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: utility
allowed-tools:
    - Bash(npx fibx@latest tx-status *)
    - Bash(npx fibx@latest history *)
    - Bash(npx fibx@latest history)
---

# Transaction Status

## Prerequisites

- None. Neither command needs a session.

## Rules

1. You MUST use the same `--chain` flag as the original transaction.
2. After exit code 3 (`TX_UNCONFIRMED`) or a run that was cut off, NEVER repeat the transaction until its outcome is known.
3. No hash? Run `history`. It lists signatures, not outcomes: look each hash up.
4. Read `status`: a reverted or pending transaction also exits 0.

## Commands

```bash
npx fibx@latest tx-status <hash> [--chain <chain>] [--json]   # waits up to 3 minutes if pending
npx fibx@latest history [--limit <n>] [--chain <chain>] [--json]
```

`--chain` is `base`, `hyperevm`, or `monad`. Without it `tx-status` looks on
`base`, and `history` covers every chain, the newest 20.

## JSON Output Structure

```json
{
	"status": "success",
	"blockNumber": "12345",
	"gasUsed": "21000",
	"from": "0x...",
	"to": "0x...",
	"txHash": "0x...",
	"explorer": "https://basescan.org/tx/0x...",
	"chain": "base"
}
```

`status` is `success`, `reverted` or `pending`, which has no block or gas. When
the user sped the transaction up in their wallet, `txHash` is the one that
replaced it.
`history` returns `count` and `transactions`, each with `at`, `chain`, `action`
and, where known, `amount`, `token`, `recipient` and `txHash`.

## Error Handling

| Error              | Action                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| `TX_NOT_FOUND`     | Exit 1. Check the chain and look again in a minute. Ask the user before sending anything again. |
| `TX_REPLACED`      | The user cancelled it in their wallet, so it did not happen. Do not resend unasked.             |
| `VALIDATION_ERROR` | Not a full transaction hash.                                                                    |
| `RPC_ERROR`        | The outcome is still unknown. Retry, or see `config`.                                           |

## Related Skills

- `send`, `trade`, `aave` — wait for the block themselves.
