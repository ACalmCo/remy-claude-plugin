# Remy for Claude

[Remy](https://useremy.ai) sends visual AI agents through websites and Figma prototypes, or reviews a sequence of static screenshots. Its reports show where a visitor got stuck, what they saw and why it matters for usability, accessibility or conversion.

The hosted MCP connector gives Claude access to your team's journeys and results. **This plugin teaches Claude how to use them:** turn “test checkout” into one visitor task with a clear stopping point, then use the resulting evidence to decide what to fix. You can draft a brief before connecting a Remy account.

## Start with a visitor's decision

Try: **“A shopper in Vienna needs to know what one mug costs with delivery. Draft a mobile checkout journey. Don't place an order.”** Claude will separate the route (where to find the total) from the analysis (whether the total is understandable). It will preview the brief, test inputs, viewport and schedule before asking whether to save. For inspiration, read the [worked brief examples](skills/craft-journey-brief/references/brief-patterns.md).

| Skill | Try asking |
| --- | --- |
| **[craft-journey-brief](skills/craft-journey-brief/SKILL.md)** | “Turn this Figma booking prototype into a journey all the way through mock confirmation.” |
| [design-persona](skills/design-persona/SKILL.md) | “Help me describe a buyer who compares delivered costs. Is there already a matching persona?” |
| [triage-journey-run](skills/triage-journey-run/SKILL.md) | “Which findings from the last successful checkout run block the purchase decision? Show the evidence.” |
| [compare-journey-runs](skills/compare-journey-runs/SKILL.md) | “Compare the last two successful runs on the checkout journey. Which problems were fixed and which regressed?” |
| [run-and-share](skills/run-and-share/SKILL.md) | “Start the checkout journey now and draft a three-sentence update when it finishes. Keep the report private for now.” |

## Install and connect

- **Claude.ai or Claude Desktop Chat:** Open **Customize → Plugins**. Add **Remy** if it is available in your directory. To install from this source, zip the plugin folder (include `.claude-plugin/` and `.mcp.json`, exclude `.git/`) and choose **Add → Upload plugin**. From the committed checkout, `git archive --format=zip -o ../remy.zip HEAD` makes that archive. Open Remy's plugin page, find **Connectors**, and connect Remy.
- **Cowork:** Use the same Plugins page and account. Start a new Cowork task after adding the plugin and connecting Remy. On managed plans, an organization owner may need to enable the plugin or add the connector before you can sign in.
- **Claude Code:** With account plugin sync enabled, start a new session on the same account. For a local checkout, start a session with `claude --plugin-dir /absolute/path/to/remy-claude-plugin`. Use `/mcp` to check the bundled Remy server and authenticate if prompted. Try `/useremy:craft-journey-brief` or describe the task in your own words.

Sign in through Remy's OAuth prompt and choose the intended team. Ask **“Which Remy team am I connected to?”** to verify access before saving anything. The bundled connector is Streamable HTTP at `https://app.useremy.ai/mcp`; no local server or API key is needed. If you have only connected that URL without installing the plugin, you have the tools but not these five skills. See [Anthropic's plugin install guide](https://claude.com/docs/plugins/overview) for platform and organization controls.

## Security and data disclosure

The plugin contains only Markdown and JSON documentation/instructions and a reference to Remy's hosted MCP endpoint, `https://app.useremy.ai/mcp`, plus the icon and [MIT license](LICENSE). It ships **no executables, hooks, local MCP server or credentials**. The connector authenticates per user via Remy OAuth 2.1; grants are scoped to the selected team and the `remy:read` / `remy:write` scopes. Never paste passwords, payment details or OAuth credentials into a brief or chat.

- **Read (`remy:read`):** For the requested task, Claude can check the connected identity (including name and email), team and scopes; list domains, personas, lenses, journeys and runs; and fetch journey settings, run status, metrics and findings. Results may include visited page URLs, screenshot links and report evidence from your team. These reads bring data into the Claude conversation. The skills do not require a separate confirmation for reads; client permission prompts still apply.
- **Write (`remy:write`):** The skills ask for explicit confirmation before saving a persona, creating or updating a journey, triggering a run, or creating a public share. A save sends approved persona text or journey settings (including the brief, target URL or ordered domain image IDs and test inputs) to Remy. Creation and execution-affecting edits queue analysis after five quiet minutes, even for on-demand journeys; title-only or identical saves do not queue a fresh run. Each selected viewport runs separately. An immediate trigger uses the pending debounce rather than waiting it out.
- **During analysis:** Remy's hosted agents interact with the target website or prototype according to the saved brief. Values entered into a live form may reach that site. Use fictional data and stop before commitments unless a specific test action is authorized. Uploaded screenshots are observed, not clicked. You can review findings privately without creating a link.
- **Public sharing:** A share sends the run ID and optional note to Remy and creates a link to the **full published report**, including its evidence. Anyone with the link can view it. The skill confirms this separately from running the journey; it does not send the link to stakeholders.

Remy is made by A Calm Co GmbH in Vienna, Austria. [Remy homepage](https://useremy.ai) · [Privacy and imprint](https://useremy.ai/en/imprint) · [Support and issues](https://github.com/ACalmCo/remy-claude-plugin/issues)
