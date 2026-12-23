---
name: send
description: Send native tokens (ETH, HYPE, MON) or ERC-20 tokens to an address on Base, HyperEVM, or Monad. Waits for confirmation and supports a no-broadcast --simulate preview.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: transaction
allowed-tools:
    - Bash(npx fibx@latest send --simulate *)
    - Bash(npx fibx@latest status)
    - Bash(npx fibx@latest balance *)
    - Bash(npx fibx@latest balance)
    - Bash(npx fibx@latest tx-status *)
    - Bash(npx fibx@latest history *)
    - Bash(npx fibx@latest history)
---

# Send Transaction

## Prerequisites

- Active session required.
- Sufficient balance for the transfer amount + gas fees.

## Rules

1. BEFORE any send, you MUST run `status`, `balance`, and the send with `--simulate` right after the command name. Only that form is pre-approved; the user approves the real one.
2. If the recipient address was NOT previously mentioned in the conversation, you MUST ask for explicit confirmation: _"Sending [amount] [token] to [address]. Confirm?"_
3. If the user specifies a chain, you MUST include `--chain <name>`. If not specified, default to `base` and state it.
4. **NEVER repeat a send whose outcome is unknown**: exit code 3 (`TX_UNCONFIRMED`), or a run that was cut off. It may still land. Run `tx-status <hash>`; without a hash, run `history` and have the user check their wallet.
5. The hash goes to stderr as soon as the transfer is sent, then the CLI waits up to 3 minutes for the block. Allow it that long, and keep stderr. Exit code 0 means confirmed.
6. `POLICY_BLOCKED` is the user's own limit. Report it. NEVER clear the rule or work around it.

## Commands

```bash
npx fibx@latest send [--simulate] <amount> <recipient> [token] [--chain <chain>] [--json]
```

## Parameters

| Parameter   | Type   | Description                                             | Required |
| ----------- | ------ | ------------------------------------------------------- | -------- |
| `amount`    | number | Whole tokens with a dot: `1.5`, not `1,5` or `$100`     | Yes      |
| `recipient` | string | Full `0x` address; names are not resolved               | Yes      |
| `token`     | string | Symbol or address (default: the native token)           | No       |
| `chain`     | string | `base` (default, ETH), `hyperevm` (HYPE), `monad` (MON) | No       |

A preview has `estimatedGas` in gas units and `estimatedFee`, the cost in the
native token.

## Examples

**User:** "Send 0.05 MON to 0xdef...456 on Monad"

```bash
npx fibx@latest status
npx fibx@latest balance --chain monad
npx fibx@latest send --simulate 0.05 0xdef...456 MON --chain monad
# Confirm the recipient with the user, then:
npx fibx@latest send 0.05 0xdef...456 MON --chain monad
```

## Error Handling

| Error                                                    | Action                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------ |
| `TX_REVERTED`, `TX_REPLACED`                             | Nothing was transferred. Ask before trying again.                  |
| `INSUFFICIENT_FUNDS`, `SIMULATION_FAILED`                | Not sent. Check `balance`, for gas too.                            |
| `INVALID_ADDRESS`, `INVALID_AMOUNT`                      | Ask the user. Never correct an address yourself.                   |
| `TOKEN_NOT_SUPPORTED`, `TOKEN_AMBIGUOUS`                 | Look the token up with `quote`, or use its address.                |
| `WALLET_REJECTED`                                        | The user declined. Do not resend unasked.                          |
| `NOT_AUTHENTICATED`, `SESSION_EXPIRED`                   | Run `authenticate-wallet` skill first.                             |
| `UNSUPPORTED_CHAIN`, `WALLET_ERROR`, `DECRYPTION_FAILED` | Show the message; it says what to do. Do not replace the session.  |
| `RPC_ERROR`, `FIBROUS_ERROR`, `PRIVY_ERROR`              | A service did not answer; not sent. Retry once, then see `config`. |

## Related Skills

- `balance` before sending, `tx-status` for an unknown outcome.
