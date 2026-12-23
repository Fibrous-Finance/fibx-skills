---
name: aave
description: Manage Aave V3 DeFi positions on Base — supply, borrow, repay, withdraw, view markets, and check account health. Supports a no-broadcast --simulate preview. Includes liquidation safety checks.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: defi-management
allowed-tools:
    - Bash(npx fibx@latest aave status)
    - Bash(npx fibx@latest aave status --json)
    - Bash(npx fibx@latest aave markets)
    - Bash(npx fibx@latest aave markets --json)
    - Bash(npx fibx@latest aave --simulate *)
    - Bash(npx fibx@latest status)
    - Bash(npx fibx@latest balance *)
    - Bash(npx fibx@latest balance)
    - Bash(npx fibx@latest tx-status *)
    - Bash(npx fibx@latest history *)
    - Bash(npx fibx@latest history)
---

# Aave V3 Management

## Prerequisites

- Active session required, except for `markets`.
- Sufficient ETH on Base for gas fees (transactional actions only).

## Rules

1. This skill ONLY works on **Base**. If HyperEVM or Monad is requested, refuse and explain.
2. BEFORE any action, run `npx fibx@latest balance` and `npx fibx@latest aave status`, then the action with `--simulate` right after `aave`. Only that form is pre-approved; the user approves the real one.
3. Show the user `healthFactorAfter` from the preview. Under **1.5** → WARN about liquidation risk, which starts below 1. Under **1.1** FibX refuses with `HEALTH_FACTOR`. NEVER pass `--accept-risk` unless the user says so after hearing that.
4. To fully close a position, ALWAYS use `max` for `repay` and `withdraw`: it covers accrued interest and leaves no dust. `supply` and `borrow` need an amount.
5. **ETH**: supplying or repaying ETH uses the WETH held first and wraps the rest. Withdrawing ETH unwraps it. Borrowing ETH gives **WETH**.
6. **NEVER repeat an action whose outcome is unknown**: exit code 3 (`TX_UNCONFIRMED`), or a run that was cut off. It may still land. Run `tx-status <hash>`; without a hash, run `history` and have the user check their wallet.
7. An action can take several transactions (wrap, approve, act). Each hash goes to stderr as it is sent, and each is waited for, up to 3 minutes. Allow it that long, and keep stderr. Exit code 0 means confirmed.
8. `POLICY_BLOCKED` is the user's own limit. Report it. NEVER clear the rule or work around it.

## Commands

```bash
npx fibx@latest aave status [--json]
npx fibx@latest aave markets [--json]
npx fibx@latest aave [--simulate] <supply|borrow|repay|withdraw> <amount> <token> [--accept-risk] [--json]
```

## Parameters

| Parameter     | Type   | Description                                                     | Required    |
| ------------- | ------ | --------------------------------------------------------------- | ----------- |
| `amount`      | string | Whole tokens with a dot, or `max` (`repay` and `withdraw` only) | For actions |
| `token`       | string | Symbol or address of an Aave market (`USDC`, `ETH`, …)          | For actions |
| `simulate`    | flag   | Run every step on the current block without sending             | No          |
| `accept-risk` | flag   | Go below a health factor of 1.1                                 | No          |

`status` has the health factor (`null` in JSON without debt), what is supplied
and borrowed, and what can still be borrowed. An action returns
`healthFactorBefore`, `healthFactorAfter`, `steps` and any `warning`; a preview
adds `estimatedGas` in gas units and `estimatedFee`, the cost in ETH.

## Examples

**User:** "How is my Aave position doing?"

```bash
npx fibx@latest aave status
```

**User:** "Borrow 100 USDC"

```bash
npx fibx@latest balance
npx fibx@latest aave status
npx fibx@latest aave --simulate borrow 100 USDC
npx fibx@latest aave borrow 100 USDC
```

**User:** "Repay my ETH debt"

```bash
npx fibx@latest aave --simulate repay max ETH
npx fibx@latest aave repay max ETH
```

## Error Handling

| Error                                                    | Action                                                                                    |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Any error with `details.completed`                       | Those steps went through. Follow the message; do not repeat a withdrawal.                 |
| `HEALTH_FACTOR`                                          | Rule 3. `details.largestSafeAmount` is what fits. Or suggest repaying or supplying.       |
| `INSUFFICIENT_FUNDS`                                     | Check `balance` — the user may need gas, or to swap for the token first.                  |
| `SIMULATION_FAILED`                                      | Aave would refuse it (no collateral, cap reached, market frozen). The message says which. |
| `TOKEN_NOT_SUPPORTED`                                    | No such market. The message lists them.                                                   |
| `VALIDATION_ERROR`, `INVALID_AMOUNT`                     | Nothing to repay, or an amount that cannot be right. The message says which.              |
| `TX_REVERTED`, `TX_REPLACED`                             | That step did not happen. Tell the user before trying again.                              |
| `WALLET_REJECTED`                                        | The user declined. Do not resend unasked.                                                 |
| `NOT_AUTHENTICATED`, `SESSION_EXPIRED`                   | Run `authenticate-wallet` skill first.                                                    |
| `UNSUPPORTED_CHAIN`, `WALLET_ERROR`, `DECRYPTION_FAILED` | Show the message; it says what to do. Do not replace the session.                         |
| `RPC_ERROR`, `FIBROUS_ERROR`, `PRIVY_ERROR`              | A service did not answer. Retry once, then see `config`.                                  |

## Related Skills

- `trade` — swap for the token first; `approvals` and `revoke` cover Aave too.
- `portfolio` — Aave alongside all token holdings with USD values.
