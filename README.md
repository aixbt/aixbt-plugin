# AIXBT plugin

Which crypto stories could last? What could take off next?

Sustain estimates whether attention will stay above normal in both halves of a six-hour window. Experimental Breakout estimates the chance of a wider surge across accounts. Both measure discussion. Neither predicts price.

- Who’s talking about Bitcoin ETF outflows?
- How often do the leading stories hold attention?
- What’s moving the odds on world events?

The plugin bundles the read-only [MCP connector](https://aixbt.tech/connect)
and [research skill](skills/research-crypto-market/SKILL.md).

## World events and live intel

Follow each change in a world forecast back to the evidence. Check what happened, when AIXBT first detected it and whether a later mention adds new information. Find reports by project and follow the sources behind each finding.

## Install

- [Add AIXBT to your AI](https://aixbt.tech/connect)

### ChatGPT and Claude

The inline chart compares the same stories across Sustain, Breakout and Clusters. Ask for the leaders on a different measure to get a new ranking. World charts show how the probability changed and why.

### For developers

| Request | Default in ChatGPT and Claude |
| --- | --- |
| `get_attention_brief` | A chart of three stories by default. Pass `topicIds` and `view: clusters` to open their community breakdown. |
| `list_forecasts` and `get_forecast` | Event dates, deadlines and odds. Open one event to see a chart of revisions. |
| `list_reports` and `get_report` | Dated previews or a report with its sources. |
| `list_topics` and `get_topic` | Stories, leading communities and linked report titles. |

Use `view: research` for exact times, measurements and structured evidence. API keys and other authenticated clients use this view by default.

### Claude Code

1. Run these commands in Claude Code.

   ```text
   /plugin marketplace add aixbt/aixbt-plugin
   /plugin install aixbt@aixbt
   ```

2. Start a new session. Use `/mcp` to connect AIXBT.
3. Invoke /aixbt:research-crypto-market.

### Grok Build

For the remote tools, run `grok mcp add --transport http aixbt https://api.aixbt.tech/mcp`. In `/mcps`, select AIXBT to sign in or refresh. Grok Build also recognizes the Cursor plugin manifest for the bundled skill.

### Antigravity

In a workspace’s `.agents/mcp_config.json`, set `mcpServers.aixbt.serverUrl` to `https://api.aixbt.tech/mcp`. Include the [research guide](skills/research-crypto-market/SKILL.md) in the agent’s context for the interpretation rules and call examples.

### Hermes Agent

Run `hermes mcp add aixbt --url https://api.aixbt.tech/mcp --auth oauth`.

### Gemini CLI

In your MCP configuration set `mcpServers.aixbt.httpUrl` to `https://api.aixbt.tech/mcp`. Use `includeTools` to select tools for a narrow workflow. For example, an attention comparison uses `list_topics`, `get_attention_brief` and `get_attention_record`.

### Cursor marketplace

Import this repository through a [Cursor team marketplace](https://cursor.com/docs/plugins#add-a-team-marketplace).

The public listing requires [Cursor marketplace review](https://cursor.com/marketplace/publish).

## Test the plugin locally

Clone this repository and start Claude Code with the plugin directory.

```sh
claude --plugin-dir ./aixbt-plugin
```

Then ask a crypto research question or invoke `/aixbt:research-crypto-market` directly. Validate the package and marketplace from the repository root.

```sh
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
```

## Boundaries

The connector provides read-only research on crypto attention, developments and world events. It cannot trade, transfer assets, manage wallets, publish posts, change external accounts or give personalized financial advice.

## Links

- [Privacy policy](https://docs.aixbt.tech/legal/privacy-policy)
- [Terms and conditions](https://docs.aixbt.tech/legal/terms-and-conditions)
- [Support](mailto:support@aixbt.tech)
