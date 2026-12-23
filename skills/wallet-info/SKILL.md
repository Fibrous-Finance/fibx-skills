---
name: wallet-info
description: Show the active wallet address, wallet ID, session type, and creation time.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: wallet-data
allowed-tools:
    - Bash(npx fibx@latest address)
    - Bash(npx fibx@latest address *)
    - Bash(npx fibx@latest wallets)
    - Bash(npx fibx@latest wallets *)
---

# Wallet Info

Report which wallet is currently active. Use this when the user asks "what is my
address", "which wallet am I using", or needs an address to receive funds.

## Prerequisites

- Active session required. If not authenticated, run `authenticate-wallet` skill first.

## Rules

1. Use `address` when the user only needs the receiving address.
2. Use `wallets` when the user asks about the session itself — which wallet, what
   kind of session, since when.
3. The same address is used on every supported chain, so do NOT pass `--chain`.
4. Always show the FULL address. Never truncate an address the user may need to
   copy for a transfer.
5. Use `--json` when the output will be consumed by another skill or pipeline.

## Commands

```bash
npx fibx@latest address [--json]
npx fibx@latest wallets [--json]
```

## JSON Output Structure

`address` returns the first two fields, `wallets` all of them, and
`"expired": true` when the user has to sign in or pair again before it can sign:

```json
{
	"address": "0x...",
	"walletId": "...",
	"type": "privy",
	"createdAt": "2026-01-01T00:00:00.000Z"
}
```

`type` is how the wallet signs:

- `walletconnect` — the user's own wallet, on their phone.
- `privy` — an email login, good for 7 days.
- `private-key` — a key imported onto this machine.

`walletId` is `N/A` unless `type` is `privy`.

## Examples

**User:** "What's my wallet address?"

```bash
npx fibx@latest address
```

**User:** "Which wallet am I logged in with?"

```bash
npx fibx@latest wallets
```

## Error Handling

| Error               | Action                                                                              |
| ------------------- | ----------------------------------------------------------------------------------- |
| `NOT_AUTHENTICATED` | Run `authenticate-wallet` skill first.                                              |
| `WALLET_ERROR`      | The session file cannot be read. Show the message; it may hold the user's only key. |

## Related Skills

- Run `authenticate-wallet` first if there is no session.
- Use `balance` to see holdings for this wallet on one chain.
- Use `portfolio` for a cross-chain overview with USD valuations.
