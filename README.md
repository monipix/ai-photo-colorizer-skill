# Monipix: Colorize Photo (`monipix-colorize-photo`)

Colorize black-and-white and vintage sepia photos with era palette presets, color intensity control, and custom color notes on Monipix.

Powered by **Monipix** Remote MCP (`https://colorize-photo.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-photo-colorizer-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-photo-colorizer-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-colorize-photo": {
      "url": "https://colorize-photo.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Colorize this black-and-white family portrait with natural daylight tones and balanced intensity`
- `Restore this 1940s vintage street photo using the 1940s_kodachrome preset with red brick walls`
- `Quote colorizing this sepia photo in 1960s_warm style before charging any credits`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
