---
name: config
description: Diagnose the fibx CLI with doctor, and view or change its RPC endpoints. Use when commands fail because a service does not answer, when an RPC is rate limiting, or when the user wants to use an endpoint of their own.
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: utility
allowed-tools:
    - Bash(npx fibx@latest doctor)
    - Bash(npx fibx@latest doctor --json)
    - Bash(npx fibx@latest config list)
    - Bash(npx fibx@latest config get-rpc *)
---

# Configuration and Diagnosis

## Prerequisites

- None.

## Rules

1. **Something fails?** Run `doctor` first. It checks the version, files, session, policy, every RPC endpoint and Fibrous, and exits 1 if something is broken. Its output names no address or key.
2. **Rate limits**: FibX already moves between several public endpoints per chain. Wait and retry once, then offer to set an endpoint.
3. **The endpoint is the user's choice.** Balances, fees and receipts are whatever it reports. NEVER pick a URL yourself; set only one the user gives you. It replaces the built-in ones for that chain.
4. An RPC URL often holds an API key. Do not repeat it in full.
5. Changes take effect immediately, for a running MCP server too, and persist across sessions.

## Commands

```bash
npx fibx@latest doctor [--json]

npx fibx@latest config list
npx fibx@latest config get-rpc <chain>
npx fibx@latest config set-rpc <chain> <url>
npx fibx@latest config reset-rpc [chain]      # without a chain, all of them
```

## Parameters

| Parameter | Type   | Description                                                      | Required |
| --------- | ------ | ---------------------------------------------------------------- | -------- |
| `chain`   | string | `base`, `hyperevm`, or `monad`                                   | Yes      |
| `url`     | string | HTTPS endpoint (`http://` only for localhost) serving that chain | Yes      |

## Examples

**User:** "I'm getting rate limit errors on Base."

```bash
npx fibx@latest doctor
# If the user has an endpoint of their own:
npx fibx@latest config set-rpc base https://my-rpc.example.com
```

**User:** "Reset Base RPC to default."

```bash
npx fibx@latest config reset-rpc base
```

## Error Handling

| Error               | Action                                                                       |
| ------------------- | ---------------------------------------------------------------------------- |
| `UNSUPPORTED_CHAIN` | Check spelling of chain name.                                                |
| `VALIDATION_ERROR`  | Not HTTPS, or the endpoint serves another chain. Nothing was saved.          |
| `RPC_ERROR`         | The endpoint did not answer. Nothing was saved; check the URL with the user. |
