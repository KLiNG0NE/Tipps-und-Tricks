
# MCP - Model Context Protokoll

![Logo](mcp.png)

## Übersicht

- [time](#time)

## time

Zeigt die Zeit an.

### Vorlage

```json
{
  "mcp": {
    "servers": {
      "time": {
        "type": "local",
        "command": [
          "uvx",
          "mcp-server-time",
          "--local-timezone=Europe/Berlin"
        ]
      }
    }
  }
}
```

