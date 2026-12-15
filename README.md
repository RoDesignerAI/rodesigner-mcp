# RoDesigner MCP server: effects, UI and icons for Roblox games

[![RoDesigner: Roblox design, built by your AI agent](https://rodesigner.com/rodesigner/og-v2.png)](https://rodesigner.com/?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)

[RoDesigner](https://rodesigner.com/?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github) is an MCP server for designing Roblox games with an AI agent. Connect it to Claude Code, Claude Desktop, Codex or Cursor. Your agent can then build skill effects (VFX) and game UI in Roblox Studio, and make icons, store thumbnails and loading screens that match your game.

Use it next to Roblox Studio's built-in MCP server. Studio's server lets the agent edit, run and test your place. RoDesigner adds the design side: ready-made effects, layout and text rules, a UI linter for phones, tablets and desktop, reference screens from real Roblox games, and image generation.

RoDesigner is a hosted server, so there is nothing to run yourself. This repository holds the setup guide, not the source code.

## What your agent can do with it

| Job | What RoDesigner gives your agent | Main tools |
|---|---|---|
| Skill effects (VFX) | Ready-made skills to add to your game, and a guide for building new ones: wind-up, hit and afterglow | `write_effect_request`, `find_effects`, `get_effect` |
| Game UI (HUD, shop, inventory) | Sizes, spacing and text rules for each screen size, and a tested kit for windows and panels | `design_guide`, `get_kit_pack` |
| UI checks | A linter that checks each screen on a phone, a notched phone, a tablet and a desktop: tap areas, text sizes and safe areas | `submit_lint_results`, `get_check_summary` |
| References | Screens with measured layouts, 3D worlds and short motion clips to learn from | `find_references`, `find_world_references`, `find_motion_references` |
| Icons and store art | Game icons, thumbnails, logos, loading screens, and HUD and item icons in one style | `generate_game_asset` |
| 3D asset packs | Animals, eggs and seasonal sets that your agent can place in your game | `list_kit_packs`, `get_kit_pack` |

Short clips of the results are on the [How it works](https://rodesigner.com/how-it-works?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github) page. Your client shows every tool once you connect, and the full list is also on [Glama](https://glama.ai/mcp/connectors/com.rodesigner/rodesigner).

## Set up

### 1. Connect RoDesigner

**Claude Code**

```bash
claude mcp add --transport http --scope user --callback-port 3118 rodesigner https://rodesigner.com/api/mcp
```

Start a new Claude Code session, type `/mcp` and pick **rodesigner**. Your browser opens so you can sign in.

**Codex**

```bash
codex mcp add rodesigner --url https://rodesigner.com/api/mcp
```

Start a new Codex session. Codex opens your browser so you can sign in. If it does not, run `codex mcp login rodesigner`.

**Cursor**

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rodesigner": {
      "url": "https://rodesigner.com/api/mcp"
    }
  }
}
```

In **Cursor Settings > MCP**, click **Authenticate** next to rodesigner and sign in.

**Claude Desktop**

[Add RoDesigner to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RoDesigner&connectorUrl=https%3A%2F%2Frodesigner.com%2Fapi%2Fmcp): Claude opens with the name and URL filled in. Click **Add**.

Or by hand: open **Customize > Connectors** and click **+ Add > Add custom connector**. Name it RoDesigner and paste this URL:

```text
https://rodesigner.com/api/mcp
```

In a new chat, turn it on under **+ > Connectors** and sign in on the page that opens.

### 2. Connect Roblox Studio

To build in your place, the agent also needs Studio's own MCP server. In Roblox Studio, open Assistant, choose **... > Manage MCP Servers** and turn on **Enable Studio as MCP server**. It lets the agent read and change your open places, so connect only clients you trust.

Step by step: [How do I use Claude Code or Codex with Roblox Studio?](https://rodesigner.com/guides/claude-code-roblox-studio-mcp?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)

### 3. Ask your agent

To see what it can do for your game:

```text
Use RoDesigner for my Roblox game: list my game projects (or ask me about the game and create one), then show me 3 things you can do for it first that cost no credits, and start the one I pick.
```

To add a ready-made skill effect:

```text
Add RoDesigner's giant bite skill to my game.
```

Charge beam, sword draw, freeze and shatter, and black hole work the same way. A skill is 5 credits the first time and 1 credit again.

## What is free and what uses credits

- **Free:** the design guides, searching references and effects, sending lint results, and a dry run that shows the cost of a generation.
- **5 credits the first time, then 1 credit:** a kit pack (the UI linter and the effects kit included), a skill effect, a motion clip, and, per project, opening a reference or comparing a layout.
- **Uses credits per generation:** images and 3D models, and adding an update banner to store art.
- **3D asset packs:** the Egg asset pack is 10 credits the first time, then 1 credit. The others, Premium eggs included, are a one-time purchase.

New accounts start with free credits. Current prices are on the [pricing page](https://rodesigner.com/pricing?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github).

## Guides

- [How do I make Roblox UI fit phone, tablet and desktop?](https://rodesigner.com/guides/roblox-ui-scale-all-devices?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [What parts of a phone screen must Roblox UI avoid?](https://rodesigner.com/guides/roblox-mobile-ui-safe-area?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [How should I lay out a Roblox HUD?](https://rodesigner.com/guides/roblox-hud-layout?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [How do I design a Roblox shop GUI that works on phones?](https://rodesigner.com/guides/roblox-shop-inventory-ui-mobile?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [What text size and fonts read well in Roblox on phones?](https://rodesigner.com/guides/roblox-ui-text-size-fonts?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [How do I make a good Roblox thumbnail for my genre?](https://rodesigner.com/guides/roblox-thumbnail-design-by-genre?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)
- [All guides](https://rodesigner.com/guides?utm_source=rodesigner-mcp&utm_medium=readme&utm_campaign=github)

## Also from RoDesigner

[roblox-skills](https://github.com/RoDesignerAI/roblox-skills): free agent skills for building Roblox games with Claude Code and Codex, from the first idea to release.

---

RoDesigner is made by Jocoding Inc. It is not affiliated with or endorsed by Roblox Corporation. [Terms](https://rodesigner.com/terms) and [Privacy](https://rodesigner.com/privacy).
