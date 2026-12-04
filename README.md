# Vakiko Plugin

Official [Vakiko](https://vakiko.app) plugin for **Claude** and **ChatGPT / Codex**. Connects to Vakiko's remote MCP server (`https://mcp.vakiko.app/mcp`) and bundles workflow skills for travel brainstorming, itinerary planning and editing, and logistics checks and AI scoring.

## Contents

```text
vakiko-plugin/
├── plugin.json                     # Root Agent Plugin manifest (ChatGPT / Codex)
├── mcp.json                        # Remote MCP config (ChatGPT / Codex)
├── .mcp.json                       # Remote MCP config (Claude / universal)
├── .claude-plugin/
│   ├── plugin.json                 # Claude plugin manifest
│   └── marketplace.json            # Claude Code marketplace catalog
├── .agents/
│   └── plugins/
│       └── marketplace.json        # Local Codex/ChatGPT marketplace catalog
├── assets/
│   └── logo/                       # Plugin icons, for light and dark backgrounds
└── skills/
    ├── brainstorm-trip/SKILL.md    # Structured discovery & preference capture
    ├── plan-and-edit-trip/SKILL.md # Knowledge lookup, draft/import, targeted edits
    └── review-and-score-trip/SKILL.md # Validation findings, 100-pt score, accepting findings
```

## Installation and Usage

See the [Vakiko docs](https://vakiko.app/docs).

## Building

Run these from the repository root.

```sh
# Validate the Claude plugin and marketplace manifests
claude plugin validate .

# Try the local copy in Claude Code, for one session
claude --plugin-dir .

# Package the ChatGPT / Codex upload
rm -f vakiko.zip
zip -r -X vakiko.zip plugin.json mcp.json skills assets -x '*.DS_Store'
```

Submit through the [Claude Developer Directory portal](https://claude.ai/directory/manage) or the [OpenAI Plugins dashboard](https://platform.openai.com/plugins).
