# AIXBT plugin

Which stories will people still be talking about in a few hours?

Compare the chance of above-usual discussion in both halves of a fixed six-hour window (Sustain) with the chance of a broad, lasting surge (experimental Breakout). Check the communities behind each story, inspect the evidence and compare issued forecasts against their baseline. Attention alone says nothing about price direction.

- Ask “Which stories might hold attention, and which are just getting repeated?”
- Ask “Who is talking about Bitcoin ETF outflows? Has the audience changed?”
- Ask “How often do the leading stories actually hold attention?”

The plugin bundles the read-only [MCP connector](https://aixbt.tech/connect)
and [research skill](skills/research-crypto-market/SKILL.md).

## World events and live Intel

Ask “What changed on the chip bill? When will we know?” Check the dates of each change, the evidence behind it and the rule for settling the question. For a new development, ask “Which sources confirm this, and what conflicts with it?” Intel distinguishes first detection from renewed discussion. Ask for reports on a Project to find the relevant research even after a story leaves the current board. Check its cutoff and sources before using a conclusion.

## Install

- [Add AIXBT to your AI](https://aixbt.tech/connect)

### ChatGPT and Claude

The [connection guide](https://aixbt.tech/connect) explains how to connect. Public Topics show current discussion. Sign in with an eligible account for forecasts and full reports.

The inline chart compares the same stories across Sustain, Breakout and Clusters. Ask for the leaders on a different measure to get a new ranking. World charts show how the probability changed and why.

For integrations, `get_attention_brief` supports three views.

| View | Result |
| --- | --- |
| `chart` | Names, summaries, probabilities and leading communities. Default for ChatGPT and Claude connections. |
| `clusters` | Same stories, with community shares open first. Pass `topicIds` to select stories. |
| `research` | Full REST projection with timing, counts, coverage and report references. Default for API keys and other clients. |

World tools `list_forecasts` and `get_forecast` use the same defaults for `chart` and `research`. The chart view preserves the event day in the original time zone, the separate resolution deadline and precise revision times for the graph. Use `view: research` for exact event times, settlement rules and the full analysis.

For `list_reports` and `get_report`, `view: brief` gives calendar dates and omits operational metadata. Detail preserves the report text and source links. Use `view: research` for exact timestamps, linked subjects and structured observations. The same host defaults apply.

Signed-out `list_topics` and `get_topic` calls default to a brief with story names, summaries, leading communities and any linked report title. Use `view: research` for the existing detailed fields, including measurements and snapshot times. Signed-in ChatGPT and Claude also default to the brief. API keys and other authenticated clients retain the detailed result. Breakout ordering still requires access and retains its issue window.

### Claude Code

1. Run inside Claude Code:

   ```text
   /plugin marketplace add aixbt/aixbt-plugin
   /plugin install aixbt@aixbt
   ```

2. Start a new session. Public Topics work without sign-in. Use `/mcp` to sign in with an eligible AIXBT account for the other tools.
3. Invoke /aixbt:research-crypto-market.

### Grok Build

For the remote tools, run `grok mcp add --transport http aixbt https://api.aixbt.tech/mcp`. In `/mcps`, select AIXBT to sign in or refresh. Grok Build also recognizes the Cursor plugin manifest for the bundled skill.

### Antigravity

In a workspace’s `.agents/mcp_config.json`, set `mcpServers.aixbt.serverUrl` to `https://api.aixbt.tech/mcp`. Include the [research guide](skills/research-crypto-market/SKILL.md) in the agent’s context for the interpretation rules and call examples.

### Hermes Agent

Run `hermes mcp add aixbt --url https://api.aixbt.tech/mcp` for public Topics and decline authentication if prompted. For full research use `--auth oauth` with the same command.

### Gemini CLI

In your MCP configuration set `mcpServers.aixbt.httpUrl` to `https://api.aixbt.tech/mcp`. Use `includeTools` to select tools for a narrow workflow. For example, an attention comparison uses `list_topics`, `get_attention_brief` and `get_attention_record`.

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

The connector provides read-only research on crypto attention, developments and world events. It cannot trade, transfer assets, manage wallets, publish posts, change external accounts or give personalized financial advice.

## Links

- [Privacy policy](https://docs.aixbt.tech/legal/privacy-policy)
- [Terms and conditions](https://docs.aixbt.tech/legal/terms-and-conditions)
- Support: support@aixbt.tech
