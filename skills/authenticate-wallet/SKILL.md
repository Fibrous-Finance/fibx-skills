---
name: authenticate-wallet
description: Choose how the fibx CLI signs and create the session — the user's own wallet over WalletConnect, a Privy server wallet via email OTP, or an imported private key (AES-256-GCM at rest). Required before any wallet operation (balance, send, trade, aave).
license: MIT
compatibility: Requires Node.js 20.17+, 22.13+ or 24+ and npx. Uses `npx fibx@latest`.
metadata:
    version: 0.11.0
    author: ahmetenesdur
    category: auth
allowed-tools:
    - Bash(npx fibx@latest status)
    - Bash(npx fibx@latest status --json)
---

# Wallet Authentication

Manage the `fibx` CLI's session. There are three signing paths, and they are
peers — not a default with fallbacks:

| Path                 | Command                      | Key held by             | Runs while the user is away                 | Bounded by                                 |
| -------------------- | ---------------------------- | ----------------------- | ------------------------------------------- | ------------------------------------------ |
| Your own wallet      | `auth connect`               | the user's wallet app   | no — every transaction is approved on phone | the wallet, plus the local signing policy  |
| Privy server wallet  | `auth login` + `auth verify` | Privy, server-side      | yes, for 7 days at a time                   | Privy's signing policy, plus the local one |
| Imported private key | `auth import`                | this machine, encrypted | yes                                         | **the local signing policy alone**         |

## Prerequisites

- None — this skill creates the session.

## Rules

1. If the user has not said how they want to sign, show them the table and ask.
   Do NOT default to Privy.
2. `auth setup` and `auth import` ask questions, so they need the **user's own
   terminal**. Tell the user to run them there; do not run them yourself.
3. NEVER ask the user for a private key, read a file that holds one, or relay
   one. `auth import --stdin` reads the key from standard input, for the user's
   own scripts.
4. Before `auth import`, warn: _"Your private key will be encrypted with
   AES-256-GCM and stored on this machine. With an imported key, the local
   signing policy is the only thing bounding what this wallet signs — I can
   set one with the `policy` skill. Proceed?"_
5. Any of these **replaces** the active session. Say so before switching. If
   that would delete an imported key, FibX fails with `CONFIRMATION_REQUIRED`
   when there is no terminal. It may be the only copy: ask the user, and NEVER
   pass `--yes` unless they asked for the key to be deleted.
6. With `auth connect`, **every transaction is approved on the user's phone** —
   a `trade` or `send` blocks until they do, and a rejection there is normal.
7. After any of these, run `status` to confirm the session is active.
8. NEVER store or log private keys, OTP codes, or session data. Show a pairing
   URI to the user only.

## Commands

### Your own wallet, over WalletConnect

```bash
npx fibx@latest auth connect [--json]
```

Waits until the wallet approves. In the user's terminal it shows a QR code. If
you run it, use `--json` in the background: the first line is `{"uri":"wc:…"}`,
for the user to paste into their wallet app, and the result follows. The chains
they will trade on have to be in the wallet already.

### Email OTP login (2-step)

```bash
npx fibx@latest auth login <email>           # sends the code
npx fibx@latest auth verify <email> <code>
```

### In the user's own terminal

```bash
npx fibx@latest auth setup     # explains the three paths and asks
npx fibx@latest auth import    # prompts for the private key
```

### Session management

```bash
npx fibx@latest status         # authenticated, sessionExpired, wallet, type
npx fibx@latest auth logout    # ends the session, and a WalletConnect pairing
```

## Session Details

- **WalletConnect sessions**: persist until `auth logout` or the wallet
  disconnects. Nothing is signed on this machine.
- **Privy sessions**: 7-day expiry, then `auth login` again.
- **Private key sessions**: no expiry. Persist until `auth logout`.
- **Storage**: `session.json` in `~/.config/fibx-nodejs` on Linux,
  `~/Library/Preferences/fibx-nodejs` on macOS, with the encryption key and the
  signing policy beside it.
- **CI/Docker**: set `FIBX_SESSION_SECRET` (64 hex characters, or a passphrase)
  to encrypt an imported key under that instead of the key file.

## Examples

**User:** "Log me in with user@example.com"

```bash
npx fibx@latest auth login user@example.com
# Wait for the user to provide the OTP code (e.g. "123456")
npx fibx@latest auth verify user@example.com 123456
npx fibx@latest status
```

**User:** "Import my private key"

Warn first (rule 4), then have the user run `npx fibx@latest auth import` in
their own terminal. Run `status` when they are done.

## Error Handling

| Error                   | Action                                                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `CONFIRMATION_REQUIRED` | Rule 5. An OTP code has not been used up yet.                                                                                                  |
| `PRIVY_ERROR`           | A wrong code, too many attempts, or no connection: the message says which, and how long to wait.                                               |
| `WALLET_ERROR`          | The wallet did not approve the pairing: run `auth connect` again when the user is ready. Or the session file cannot be read: show the message. |
| `SESSION_EXPIRED`       | Run `auth login` again, or `auth connect` for a WalletConnect session.                                                                         |
| `DECRYPTION_FAILED`     | The key file or `FIBX_SESSION_SECRET` changed. Nothing was deleted. Show the message; do not log out.                                          |
| `VALIDATION_ERROR`      | `auth setup` was run without a terminal (rule 2), or the input was not a key.                                                                  |

## Related Skills

- `policy` — bound what this session may sign; essential on the imported-key path.
- `wallet-info` — see which path is active and the address.
- `balance` / `portfolio` — after authentication, see available funds.
