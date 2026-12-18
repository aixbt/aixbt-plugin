# AIXBT plugin

Research live crypto narratives, projects, developments, attention context, audience clusters, and published reports with AIXBT.

The plugin bundles the read-only [MCP connector](https://aixbt.tech/connect)
and [research skill](skills/research-crypto-market/SKILL.md).

## Install

- [Add AIXBT to your AI](https://aixbt.tech/connect)

### Claude Code

1. Run inside Claude Code:

   ```text
   /plugin marketplace add aixbt/aixbt-plugin
   /plugin install aixbt@aixbt
   ```

2. Start a new session. Topics work without signing in; for every other tool, sign in to AIXBT from /mcp with an AIXBT Frontier plan.
3. Invoke /aixbt:research-crypto-market.

### Grok Build

1. Run in your terminal:

   ```sh
   grok plugin install aixbt/aixbt-plugin --trust
   ```

2. Start a new session. Topics work without signing in; for every other tool, sign in to AIXBT from /mcps with an AIXBT Frontier plan.

### Cursor marketplace

Import this repository through a [Cursor team marketplace](https://cursor.com/docs/plugins#add-a-team-marketplace).

The public listing requires [Cursor marketplace review](https://cursor.com/marketplace/publish).

## Test the plugin locally

Clone this repository and start Claude Code with the plugin directory:

```sh
claude --plugin-dir ./aixbt-plugin
```

Then ask a crypto research question or invoke `/aixbt:research-crypto-market` directly. From the repository root, validate the package and marketplace before contributing:

```sh
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
```

## Boundaries

The connector provides market research only. It cannot trade, transfer assets, manage wallets, publish posts, or change external accounts. AIXBT output is not personalized financial advice.

## Links

- [Privacy policy](https://docs.aixbt.tech/legal/privacy-policy)
- [Terms and conditions](https://docs.aixbt.tech/legal/terms-and-conditions)
- Support: support@aixbt.tech
