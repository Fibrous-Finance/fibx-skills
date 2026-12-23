---
name: policy
description: Read and change the fibx CLI's local signing policy, a file on the user's machine that limits what FibX signs — native coin and tokens per transaction and per day, recipients, chains, slippage, network fees and an expiry. Enforced before every signature on all three signing paths. Use when a transaction is refused with POLICY_BLOCKED, or when the user wants to bound what the wallet can sign or who it can pay.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: auth
allowed-tools:
    - Bash(npx fibx@latest policy show)
    - Bash(npx fibx@latest policy show --json)
    - Bash(npx fibx@latest status)
---

# Signing Policy

A file the user owns. FibX checks every transaction against it before signing.

| Rule                          | Limits                                                                                                       | Example                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| `<chain>.maxValue`            | Native coin in one transaction                                                                               | `base.maxValue 0.05`           |
| `<chain>.dailyValue`          | Native coin in a rolling 24 hours                                                                            | `base.dailyValue 0.1`          |
| `<chain>.maxToken.<token>`    | One token in one transaction, approvals included                                                             | `base.maxToken.USDC 100`       |
| `<chain>.dailyToken.<token>`  | One token in a rolling 24 hours                                                                              | `base.dailyToken.USDC 200`     |
| `<chain>.allowedRecipients`   | Who may receive coins and tokens; swaps and Aave have to pay the wallet itself                               | `base.allowedRecipients 0x…`   |
| `<chain>.allowedDestinations` | The address a transaction is sent to. For a token that is its contract, so it does **not** limit who gets it | `base.allowedDestinations 0x…` |
| `<chain>.maxFee`              | Network fee of one transaction (default: 0.005 ETH, 0.2 HYPE, 50 MON)                                        | `base.maxFee 0.001`            |
| `maxSlippage`                 | Slippage a swap may be signed with, in percent                                                               | `maxSlippage 1`                |
| `allowedChains`               | Chains to sign on                                                                                            | `allowedChains base,monad`     |
| `expiry`                      | From the start of that day, UTC, **nothing** is signed until it is extended or cleared                       | `expiry 2027-12-31`            |

Without a policy only built-in limits apply, such as the default `maxFee`. A file that cannot be read
refuses **everything**, and so does an expired policy.

## Prerequisites

- None. The policy can be set before any session exists.

## Rules

1. **A refusal is the user's decision.** `POLICY_BLOCKED` names the rule. Report
   it and stop. NEVER clear or loosen the rule, split the amount, or take
   another route to get past it.
2. **Loosening needs the user's explicit request**: a higher limit, a longer
   list, a later `expiry`, any `policy clear`. `policy clear <rule>` does not
   ask before it acts.
3. NEVER run `policy clear` without a rule, or with `--yes`, unless the user
   asked to remove the whole policy.
4. **Propose, then set.** Suggest a value, say what it bounds, and set it once
   the user agrees.
5. `maxValue` and `dailyValue` see the native coin only. Each token needs its own
   `maxToken` or `dailyToken`, and each chain its own rules.
6. An imported key has **no other bound**. If `status` shows `private-key` and no
   policy is set, recommend a daily limit before any `trade` or `send`.
7. Never edit the file by hand.

## Commands

```bash
npx fibx@latest policy show [--json]          # with what the daily ones have used
npx fibx@latest policy set <rule> <value>     # lists are comma-separated
npx fibx@latest policy clear <rule>           # removes one rule
```

## Examples

**User:** "Let it spend at most 0.05 ETH and 200 USDC a day on Base."

```bash
npx fibx@latest policy set base.dailyValue 0.05
npx fibx@latest policy set base.dailyToken.USDC 200
npx fibx@latest policy show
```

**User:** "Only allow sends to my hardware wallet, 0xAbC…"

```bash
npx fibx@latest policy set base.allowedRecipients 0xAbC...
```

Repeat it for every chain in use, or limit `allowedChains`. Do not use
`allowedDestinations` here: it would block every token transfer.

## Error Handling

| Error                                    | Action                                                                                    |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| `POLICY_BLOCKED`                         | Rule 1. `details.rule` names it; `unreadable` means the file is damaged: show its path.   |
| `VALIDATION_ERROR`                       | Unknown rule or bad value. Amounts are plain decimals; `expiry` is a future `YYYY-MM-DD`. |
| `TOKEN_NOT_SUPPORTED`, `TOKEN_AMBIGUOUS` | Use the token's address.                                                                  |
| `CONFIRMATION_REQUIRED`                  | Removing the whole policy needs a terminal. Leave it to the user.                         |

## Related Skills

- `send`, `trade`, `aave` — the operations this policy bounds.
