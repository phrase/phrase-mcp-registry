# Phrase MCP

Cursor plugin for the hosted [Phrase MCP server](https://developers.phrase.com/en/mcp-server):
language intelligence for translation, terminology, and quality, available directly in your editor.

This repo also holds the publishing plumbing for the
[MCP Registry](https://registry.modelcontextprotocol.io) listing (`io.github.phrase/mcp`).
It does not contain the MCP server implementation.

## Setup

1. Install the **Phrase** plugin in Cursor.
2. Open **Cursor Settings → MCP**. The plugin adds two servers:

   | Server      | Endpoint                     | Use if your Phrase account is in |
   | ----------- | ---------------------------- | -------------------------------- |
   | `phrase-eu` | `https://mcp.eu.phrase.com`  | the EU data center               |
   | `phrase-us` | `https://mcp.us.phrase.com`  | the US data center               |

3. **Enable the server that matches your Phrase data center and disable the other one.**
4. Connect to the enabled server and sign in with your Phrase account when prompted.

Not sure which region you are in? It is the region shown when you log in to Phrase, and the one
your organization admin chose at signup.

### Manual configuration

To use the server without the plugin, add one of the endpoints to `~/.cursor/mcp.json`
(or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "phrase": {
      "url": "https://mcp.eu.phrase.com"
    }
  }
}
```

Use `https://mcp.us.phrase.com` for the US region.

## Kiro

The [`kiro/phrase-localization`](kiro/phrase-localization) folder is a
[Kiro power](https://kiro.dev/docs/powers/): the same two servers, plus a skill that guides the agent
to use the right region, start read-only, pull before push and confirm before bulk writes or deletes.

1. In Kiro, open the **Powers** panel and choose **Add Custom Power**.
2. Choose **Import power from GitHub** and enter
   `https://github.com/phrase/phrase-mcp-registry/tree/main/kiro/phrase-localization`.
3. Connect to the server that matches your Phrase data center (`phrase-eu` or `phrase-us`) and sign
   in with your Phrase account when prompted.

## Repo contents

- `.cursor-plugin/plugin.json` — Cursor plugin manifest
- `mcp.json` — remote MCP servers (EU and US) for the Cursor plugin
- `kiro/phrase-localization/` — Kiro power (`plugin.json`, `mcp.json`, `skills/`)
- `assets/logo.png` — plugin logo
- `server.json` — MCP Registry listing
- `.github/workflows/publish-mcp.yml` — validates and publishes `server.json` on push to `main`,
  or on demand via "Run workflow" in the Actions tab. Authenticates via GitHub Actions OIDC as a
  member of the `phrase` org, which the registry uses to authorize the `io.github.phrase/*` namespace.

## Documentation

[developers.phrase.com/en/mcp-server](https://developers.phrase.com/en/mcp-server)

## License and trademarks

The files in this repository are licensed under the [MIT License](LICENSE). The Phrase name and
logo (including `assets/logo.png`) are not. They are trademarks of Phrase and may be used only to
refer to Phrase and its products, or as Phrase permits in writing. Use of the Phrase MCP server and
other Phrase products is governed by the Phrase Terms of Service.
