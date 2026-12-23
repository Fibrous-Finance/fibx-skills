---
name: trade
description: Swap tokens using Fibrous aggregation on Base, HyperEVM, or Monad. Also wraps and unwraps the native token, shows and revokes token approvals, and supports a no-broadcast --simulate preview.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: transaction
allowed-tools:
    - Bash(npx fibx@latest trade --simulate *)
    - Bash(npx fibx@latest revoke --simulate *)
    - Bash(npx fibx@latest approvals *)
    - Bash(npx fibx@latest approvals)
    - Bash(npx fibx@latest quote *)
    - Bash(npx fibx@latest status)
    - Bash(npx fibx@latest balance *)
    - Bash(npx fibx@latest balance)
    - Bash(npx fibx@latest tx-status *)
    - Bash(npx fibx@latest history *)
    - Bash(npx fibx@latest history)
---

# Trade / Swap Tokens

Swap via Fibrous aggregation, approval included. Native ↔ wrapped pairs
(ETH ↔ WETH) are converted 1:1.

## Prerequisites

- Active session required.
- Sufficient balance of the source token + gas fees.

## Rules

1. BEFORE any trade, you MUST run `status`, `balance`, `quote`, and the trade with `--simulate` right after the command name. Only that form is pre-approved; the user approves the real one.
2. Pass the quote's `minReceived` as `--min-received`, so the swap cannot give less than the user saw. Wrapping and unwrapping have none.
3. If the user specifies a chain, you MUST include `--chain <name>`. If not specified, default to `base` and state it.
4. NEVER raise `--slippage` or `--max-price-impact`, or use `--approve-max`, unless the user says so.
5. **NEVER repeat a trade whose outcome is unknown**: exit code 3 (`TX_UNCONFIRMED`), or a run that was cut off. It may still land. Run `tx-status <hash>`; without a hash, run `history` and have the user check their wallet.
6. Each hash goes to stderr as soon as it is sent, then the CLI waits up to 3 minutes for the block, for an approval too. Allow it that long, and keep stderr. Exit code 0 means confirmed. If the swap fails after its approval, `details.approval` names it: tell the user, and offer `revoke`.
7. `POLICY_BLOCKED` is the user's own limit. Report it. NEVER clear the rule or work around it.

## Commands

```bash
npx fibx@latest trade [--simulate] <amount> <from_token> <to_token> [options] [--json]
npx fibx@latest approvals [--chain <chain>] [--json]    # what Fibrous and Aave may still take
npx fibx@latest revoke [--simulate] <token> [--spender <address>] [--chain <chain>] [--json]
```

## Parameters

| Parameter                | Type   | Description                                             | Required |
| ------------------------ | ------ | ------------------------------------------------------- | -------- |
| `amount`                 | number | Whole source tokens with a dot: `1.5`, not `1,5`        | Yes      |
| `from_token`, `to_token` | string | Symbol or address                                       | Yes      |
| `--min-received`         | number | Least to accept, in target tokens                       | No       |
| `--chain`                | string | `base` (default, ETH), `hyperevm` (HYPE), `monad` (MON) | No       |
| `--slippage`             | number | Tolerance in %, 0.01 to 50 (default `0.5`)              | No       |
| `--max-price-impact`     | number | Value the swap may lose, in % (default `15`)            | No       |
| `--approve-max`          | flag   | Unlimited approval instead of the exact amount          | No       |

A preview has `minReceived`, `priceImpact`, `requiresApproval`, `estimatedGas` in
gas units and `estimatedFee`, the cost in the native token. With
`simulated: "approval only"`, as on Monad when an approval comes first, the last
two are missing: the balance, price and policy were checked, the swap was not run.

## Examples

**User:** "Swap 0.1 ETH for USDC"

```bash
npx fibx@latest status
npx fibx@latest balance
npx fibx@latest quote 0.1 ETH USDC    # minReceived: 153.84 USDC
npx fibx@latest trade --simulate 0.1 ETH USDC --min-received 153.84
npx fibx@latest trade 0.1 ETH USDC --min-received 153.84
```

**User:** "Take back what Fibrous can spend"

```bash
npx fibx@latest approvals
npx fibx@latest revoke USDC
```

## Error Handling

| Error                                                    | Action                                                            |
| -------------------------------------------------------- | ----------------------------------------------------------------- |
| `PRICE_MOVED`                                            | Quote again and show the new price.                               |
| `PRICE_IMPACT`                                           | Too much value lost, or no price known. Suggest a smaller amount. |
| `ROUTE_NOT_FOUND`                                        | No way to trade this pair and amount.                             |
| `ROUTE_REJECTED`                                         | The route was not the swap asked for. Not signed; report it.      |
| `TX_REVERTED`, `TX_REPLACED`                             | The swap did not happen. Ask before trying again.                 |
| `INSUFFICIENT_FUNDS`, `SIMULATION_FAILED`                | Not sent. Check `balance`, for gas too.                           |
| `TOKEN_NOT_SUPPORTED`, `TOKEN_AMBIGUOUS`                 | Look the token up with `quote`, or use its address.               |
| `WALLET_REJECTED`                                        | The user declined. Do not resend unasked.                         |
| `NOT_AUTHENTICATED`, `SESSION_EXPIRED`                   | Run `authenticate-wallet` skill first.                            |
| `UNSUPPORTED_CHAIN`, `WALLET_ERROR`, `DECRYPTION_FAILED` | Show the message; it says what to do. Do not replace the session. |
| `RPC_ERROR`, `FIBROUS_ERROR`, `PRIVY_ERROR`              | No answer; not swapped. Retry once, then see `config`.            |

## Related Skills

- `quote` — the price, and the tokens a chain supports.
- `aave` — supply swapped tokens for yield.
