# fibx Skills

[Agent Skills](https://agentskills.io) for the [`fibx`](https://www.npmjs.com/package/fibx) CLI. These skills enable AI agents to securely authenticate, check balances, send funds, trade tokens, and manage Aave V3 positions on **Base, HyperEVM, and Monad**.

## Available Skills

| Skill                                                        | Description                                                              | Category  |
| ------------------------------------------------------------ | ------------------------------------------------------------------------ | --------- |
| [quote](./skills/quote/SKILL.md)                             | Swap price quotes and token lookup without authentication                | Read-Only |
| [authenticate-wallet](./skills/authenticate-wallet/SKILL.md) | Own wallet over WalletConnect, email OTP (Privy), or private key import  | Auth      |
| [policy](./skills/policy/SKILL.md)                           | The local signing policy: native and token limits, recipients, expiry    | Auth      |
| [wallet-info](./skills/wallet-info/SKILL.md)                 | Show active wallet address, wallet ID, and session type                  | Wallet    |
| [balance](./skills/balance/SKILL.md)                         | Check native and ERC-20 token balances                                   | Wallet    |
| [portfolio](./skills/portfolio/SKILL.md)                     | Cross-chain portfolio with USD values and DeFi positions                 | Wallet    |
| [send](./skills/send/SKILL.md)                               | Send native or ERC-20 tokens (supports `--simulate`)                     | Tx        |
| [trade](./skills/trade/SKILL.md)                             | Swap tokens via Fibrous (`--simulate`), show and revoke approvals        | Tx        |
| [aave](./skills/aave/SKILL.md)                               | Aave V3: status, markets, supply, borrow, repay, withdraw (`--simulate`) | DeFi      |
| [tx-status](./skills/tx-status/SKILL.md)                     | Transaction outcomes, and the history of what FibX signed                | Utility   |
| [config](./skills/config/SKILL.md)                           | Health check (`doctor`) and custom RPC endpoints                         | Utility   |

## Installation

Install with [Vercel's Skills CLI](https://skills.sh):

```bash
npx skills add Fibrous-Finance/fibx-skills
```

Or clone directly into your project's skills directory:

```bash
git clone https://github.com/Fibrous-Finance/fibx-skills.git .skills/fibx-skills
```

## Getting Started

1. Install `Node.js` (20.17+, 22.13+ or 24+) and `npm`.
2. No installation of `fibx` is needed — all skills use `npx fibx@latest`.
3. Import the skills from the `./skills` directory into your agent's skill registry.

## Supported Chains

| Chain    | Native Token | Aave V3 |
| -------- | ------------ | ------- |
| Base     | ETH          | Yes     |
| HyperEVM | HYPE         | No      |
| Monad    | MON          | No      |

## Trigger Examples

| User Prompt                         | Skill Triggered       |
| ----------------------------------- | --------------------- |
| "How much USDC for 0.1 ETH?"        | `quote`               |
| "Check ETH price"                   | `quote`               |
| "Which tokens are on Monad?"        | `quote`               |
| "Which wallet setup should I use?"  | `authenticate-wallet` |
| "Connect my own wallet"             | `authenticate-wallet` |
| "Log me in with user@example.com"   | `authenticate-wallet` |
| "Import my private key"             | `authenticate-wallet` |
| "Log me out"                        | `authenticate-wallet` |
| "Cap this wallet at 0.05 ETH a day" | `policy`              |
| "Only let it pay my other wallet"   | `policy`              |
| "What limits are on my wallet?"     | `policy`              |
| "What's my wallet address?"         | `wallet-info`         |
| "Which wallet am I using?"          | `wallet-info`         |
| "Check my balance"                  | `balance`             |
| "Show me my portfolio"              | `portfolio`           |
| "What's my net worth?"              | `portfolio`           |
| "Send 10 USDC to 0x123..."          | `send`                |
| "Simulate sending 0.1 ETH to 0x..." | `send`                |
| "Swap 0.05 ETH to USDC"             | `trade`               |
| "How much gas would swapping cost?" | `trade`               |
| "Revoke my USDC approval"           | `trade`               |
| "Supply 1 ETH to Aave"              | `aave`                |
| "What markets are on Aave?"         | `aave`                |
| "Repay my ETH debt"                 | `aave`                |
| "Did my transaction go through?"    | `tx-status`           |
| "What has the agent signed?"        | `tx-status`           |
| "I'm getting rate limited"          | `config`              |
| "fibx is not working"               | `config`              |

## Typical Workflow

1. **Explore prices** — `quote` (no auth needed)
2. **Authenticate** — `authenticate-wallet` (required for transactions)
3. **Check funds** — `balance` or `portfolio`
4. **Simulate** — `send`, `trade` or `aave` with `--simulate`
5. **Execute** — `send`, `trade`, or `aave`
6. **Verify** — exit code 0 means confirmed. Exit code 3 means the outcome is
   unknown and the transaction may still land: `tx-status`, never a second try

## Skill Format

Each skill is a `SKILL.md` file with:

- **YAML frontmatter**: `name`, `description`, `license`, `compatibility`, `metadata` (version, author, category), and `allowed-tools` (pre-approved CLI commands)
- **Sections**: Prerequisites, Rules, Commands, Parameters, Examples, Error Handling, and Related Skills

`allowed-tools` is not a safety boundary. In Claude Code it
[grants permission](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill):
the commands it lists run without a prompt, and it does not stop an agent from
running others. So these skills list only commands that read, and the
`--simulate` forms. Whatever signs, or changes the policy, the session or an RPC
endpoint, goes through your agent's own permission prompt.

To let an agent act unattended, set a policy with daily limits first
(`npx fibx@latest policy set base.dailyValue 0.05`, and `base.dailyToken.USDC 200`
for each token). Then allow the command in your own settings, in Claude Code as
`"Bash(npx fibx@latest trade *)"` under `permissions.allow` in
`~/.claude/settings.json`. Leave `policy` out: an agent that can clear the limits
has none.

## Skills or MCP?

Both work; they solve different halves of the problem.

- **These skills** teach an agent _how to think_ about FibX — which command to
  reach for, what to confirm, how to read an error. They shell out to
  `npx fibx@latest` and need nothing installed.
- **The [MCP server](https://github.com/Fibrous-Finance/fibx/blob/main/MCP.md)** gives an
  agent _typed tools to act with_ — 22 tools with schemas, structured errors,
  and destructive-action annotations that make editors prompt for confirmation,
  plus the FibX app itself as MCP Apps UI in hosts that render it (Claude
  Desktop). `mcp-start --read-only` offers only the tools that change nothing.

Use skills for prompt-driven agents (Claude Code, Cursor). Use MCP when the
client supports it. Using both together is fine — the skills' guidance applies
equally to the MCP tools.

## Related

- [fibx](https://github.com/Fibrous-Finance/fibx) — the CLI and MCP server these skills drive
- [fibx-server](https://github.com/Fibrous-Finance/fibx-server) — Privy wallet backend
- [fibx-telegram-bot](https://github.com/Fibrous-Finance/fibx-telegram-bot) — Telegram interface
- [Fibrous Finance](https://fibrous.finance) — DEX aggregator powering swaps

## License

[MIT](https://opensource.org/licenses/MIT)
