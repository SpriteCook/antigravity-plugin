# SpriteCook for Antigravity

SpriteCook generates game art from Antigravity: sprites, characters, tilesets, UI kits, and short animations, in pixel art or detailed HD styles. This plugin adds the hosted SpriteCook MCP server plus workflow skills that show the agent how to keep a set of assets consistent and ready for your engine.

## What's Included

- `mcp_config.json`: the hosted SpriteCook MCP server (`https://mcp.spritecook.ai/mcp/oauth`), which you sign in to with your SpriteCook account
- `skills/`: workflow skills for sprites, tilesets, UI kits, animation, uploads, presets, edge cleanup, and Godot export, plus an Antigravity skill that walks you through signing in
- `plugin.json`: the plugin manifest

## Install

With the Antigravity CLI:

```bash
agy plugin install https://github.com/SpriteCook/antigravity-plugin
```

In the Antigravity app or editor, put the plugin folder in your global plugins folder and restart Antigravity:

```bash
git clone https://github.com/SpriteCook/antigravity-plugin ~/.gemini/config/plugins/spritecook
```

To use it in one project only, clone it into `.agents/plugins/spritecook` inside that project.

## Connect Your Account

In the Antigravity app or editor:

1. Open **Customizations** and go to **Installed**.
2. Under **MCP Servers**, click **Authenticate** next to `spritecook`.
3. Approve the connection on the SpriteCook page that opens in your browser.
4. If Antigravity asks for an authorization code, paste it into **Enter authorization code** and click **Submit**.

In the Antigravity CLI, a browser page opens to sign in when the server first connects. Type `/mcp` to check that `spritecook` is connected.

You only do this once. Antigravity stores and refreshes the sign-in itself, so you never paste an API key.

You need a SpriteCook account. Every account gets free credits each month, and paid plans add more.

## Try It

Ask the agent:

- "Generate a tiny pixel art knight, idle pose."
- "Build a top-down grass tileset."
- "Design a UI kit for a fantasy inventory screen."
- "Animate this sprite into a short idle loop."

Results are saved to your SpriteCook library, so you can download or reuse them later.

## Network Endpoints and Credentials

- `https://mcp.spritecook.ai/mcp/oauth`: the SpriteCook MCP server. All tools run here.
- `https://api.spritecook.ai`: SpriteCook sign-in (OAuth 2.1 with PKCE), plus upload links for images you choose to import.
- Asset downloads come from the signed links the tools return.

The plugin has no hooks or scripts that run on install, reads no local credentials or environment variables, and asks for no API keys. Sign-in uses OAuth, handled by Antigravity.

## Privacy and Terms

SpriteCook uses your prompts, and any images you choose to upload, to generate your assets. Read the [privacy policy](https://spritecook.ai/privacy) and [terms of service](https://spritecook.ai/terms).

## Skill Source of Truth

Bundled workflow skills come from [SpriteCook/skills](https://github.com/SpriteCook/skills). Update that repository first, then sync its committed skills into `skills/`. [skills-source.json](skills-source.json) records the exact bundled source revision. `skills/spritecook-connect-mcp` is specific to Antigravity and lives only in this repository.

## License

MIT. See [LICENSE](LICENSE).
