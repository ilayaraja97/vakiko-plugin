# Vakiko Plugin

Official [Vakiko](https://vakiko.app) plugin for **Claude** and **ChatGPT / Codex**. Connects to Vakiko's remote MCP server (`https://mcp.vakiko.app/mcp`) and bundles workflow skills for travel brainstorming, itinerary planning and editing, and deterministic logistics validation.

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
│   └── logo/                       # Icons, logo & wordmark, for light and dark backgrounds
└── skills/
    ├── brainstorm-trip/SKILL.md    # Structured discovery & preference capture
    ├── plan-and-edit-trip/SKILL.md # Knowledge lookup, draft/import, targeted edits
    └── review-and-score-trip/SKILL.md # Validation findings, 100-pt score, accepting findings
```

## Installing in Claude Code

Once published to a public GitHub repository (`ilayaraja97/vakiko-plugin`):

```text
/plugin marketplace add ilayaraja97/vakiko-plugin
/plugin install vakiko@vakiko
```

## Publishing to Directories

### Claude Directory

1. Package or link the repository in the [Claude Developer Directory portal](https://claude.ai/directory/manage).
2. Ensure `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, and `skills/*/SKILL.md` are at the repository root.

### ChatGPT & Codex Plugin Directory

1. Logos are referenced under `extensions.com.openai.interface` in `plugin.json`.
2. Create a ZIP archive of the plugin root containing `plugin.json`, `mcp.json`, `skills/`, and `assets/`.
3. Upload the ZIP in the [OpenAI Plugins dashboard](https://platform.openai.com/plugins).
4. Complete domain verification for `https://mcp.vakiko.app/mcp` (hosting `/.well-known/openai-apps-challenge` if requested by the portal) and submit for review.
