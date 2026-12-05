# Monipix AI Headshot Generator (`monipix-ai-headshot-generator`)

Create 1–4 professional corporate, founder, business, or actor studio headshots from a reference portrait photo with Monipix.

Powered by **Monipix** Remote MCP (`https://ai-headshot-generator.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-ai-headshot-generator-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-ai-headshot-generator-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-ai-headshot-generator": {
      "url": "https://ai-headshot-generator.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Create 2 LinkedIn studio headshots from this portrait in a tailored blazer against a warm office backdrop`
- `Generate a corporate executive headshot with softbox lighting and studio gray backdrop`
- `Open Monipix AI Headshot Generator Studio to browse wardrobe, lighting, and backdrop presets`

## Links
- Product page: https://monipix.com/tools/image-to-image
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
