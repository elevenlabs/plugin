# Install the ElevenLabs plugin

The ElevenLabs plugin adds the hosted ElevenLabs MCP server and the ElevenLabs skills to a coding agent. Use the section for your agent. The last step signs in to the MCP server with an ElevenLabs account, in the browser.

If you are a coding agent following a setup prompt: use the section for the agent you are, run its terminal commands yourself, and leave the browser sign-in to the user. You cannot load the plugin into a session that is already open. If there is no section for the agent you are, use [Any other agent](#any-other-agent). Finish by telling the user what you installed and the one step left for them: typing `/reload-plugins` in Claude Code, or starting a new session in any other agent.

## Claude Code

```bash
claude plugin marketplace add elevenlabs/plugin
claude plugin install elevenlabs@elevenlabs
claude mcp login plugin:elevenlabs:elevenlabs
```

The last command opens the sign-in in your browser. Then run `/reload-plugins` in Claude Code, or start a new session.

Inside Claude Code you can use `/plugin marketplace add elevenlabs/plugin` and `/plugin install elevenlabs@elevenlabs` instead, then `/mcp` to sign in.

## Codex

```bash
codex plugin marketplace add elevenlabs/plugin
codex plugin add elevenlabs@elevenlabs
codex mcp login elevenlabs
```

The last command opens the sign-in in your browser. Then start a new Codex session.

## Grok Build (formerly Cursor)

In the Grok Build app, open **Customize** in the sidebar, find ElevenLabs and select **Install**. The plugin is also listed in the [Grok Build Marketplace](https://cursor.com/marketplace). When Grok Build connects to the MCP server, sign in with your ElevenLabs account to complete the OAuth flow.

For the `grok` terminal UI, clone the plugin into its plugins folder, then start a new session:

```bash
git clone https://github.com/elevenlabs/plugin ~/.grok/plugins/elevenlabs
```

## Antigravity

```bash
agy plugin install https://github.com/elevenlabs/plugin
```

Antigravity opens the sign-in in your browser the first time it connects to the MCP server. Run `agy plugin list` to check that the plugin is enabled.

## GitHub Copilot CLI

```bash
copilot plugin marketplace add elevenlabs/plugin
copilot plugin install elevenlabs@elevenlabs
```

Then start a new Copilot session and run `/mcp` to sign in to the ElevenLabs server.

## Any other agent

If your agent is not listed above, or its plugin install fails, install the two parts of the plugin separately. This works in Gemini CLI, OpenCode, Windsurf, VS Code, Zed, Goose and most other agents.

```bash
npx skills add elevenlabs/skills
npx add-mcp https://api.us.elevenlabs.io/v1/mcp --name elevenlabs -g
```

The first command installs the ElevenLabs skills. The second adds the hosted MCP server to the agents it finds on your machine. Both ask which agents to install to; add `-y` to skip the questions. Start a new session, then sign in with your ElevenLabs account when your agent connects to the server.

If `add-mcp` does not support your agent, add the server to its MCP config by hand:

```json
{
  "mcpServers": {
    "elevenlabs": {
      "url": "https://api.us.elevenlabs.io/v1/mcp"
    }
  }
}
```

## Skills only (any agent)

```bash
npx skills add elevenlabs/skills
```
