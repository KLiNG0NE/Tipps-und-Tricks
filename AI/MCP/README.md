
# MCP - Model Context Protokoll

![Logo](mcp.png)

## Übersicht

- [time](#time)

## time

Zeigt die Zeit an.

### Vorlage

#### Command-Array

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

#### Cursor-Notation

(z.B. Für LM Studio)

```json
{
  "mcpServers": {
    "time": {
      "command": "uvx",
      "args": [
        "mcp-server-time",
        "--local-timezone=Europe/Berlin"
      ]
    }
  }
}
```

Die Datei ist eine JSON-Konfiguration, die einen lokalen MCP-Server namens `time` definiert:

- **`mcp`**: oberster Konfigurationsbereich für MCP.
- **`servers`**: enthält die konfigurierten Server.
- **`time`**: frei gewählter Name dieses Servereintrags.
- **`type: "local"`**: kennzeichnet ihn als lokal gestarteten Server.
- **`command`**: Liste des auszuführenden Befehls und seiner Argumente:
  - `uvx`: startet ein Python-Paket, ohne es vorher manuell als dauerhaft installierte Anwendung einzurichten.
  - `mcp-server-time`: das auszuführende Paket bzw. Programm.
  - `--local-timezone=Europe/Berlin`: übergibt die Zeitzone Berlin als lokale Zeitzone.

Die Liste entspricht sinngemäß dem Kommando:

```text
uvx mcp-server-time --local-timezone=Europe/Berlin
```

Die Anwendung, in der diese Datei verwendet wird, liest die Konfiguration und startet den Serverprozess lokal.  
Die genaue Stelle, an der die Datei abgelegt werden muss, hängt von der jeweiligen MCP-fähigen Anwendung ab.

---
