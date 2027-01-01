
# LM Studio

![Logo](lm-studio.png)

LM Studio ist ein Programm, mit dem du große Sprachmodelle auf deinem eigenen Computer herunterladen und ausführen kannst. Du kannst damit mit den Modellen chatten oder sie über eine API in anderen Programmen nutzen.

| LM Studio | Element Labs, Inc. |
|-----------|:---:|
| Website   | [lmstudio.ai](https://lmstudio.ai/) |
| Download  | [lmstudio.ai/download](https://lmstudio.ai/download) |
| GitHub    | [github.com/lmstudio-ai](https://github.com/lmstudio-ai) |
| OS        | Win, Mac, Lin |
| Freeware  | ✅ |
| Kommerzielle Nutzung | ✅ |
| Open Source | ❌ |
| Lizenz    | [Terms of Service](https://lmstudio.ai/app-terms) |

---

## Übersicht

- [MCP](#mcp)
- [lms --help](#lms---help)
- [Screenshot](#screenshot)

---

## MCP

*MCP* ist die Abkürzung für *Model Context Protokoll*. Damit werden *LM Studio* externe Tools via lokalen oder online MCP-Servern zur Verfügung gestellt.

### Beispielkonfiguration

Eine Beispielkonfiguration im passenden JSON-Format für *LM-Studio* kann hier eingesehen/heruntergeladen werden: [mcp.json](mcp.json)

## lms --help

```bat
lms --help
Usage: lms [options] [command]

Local models
   chat               Start an interactive chat with a model
   get                Search and download local models or Hub artifacts
   load               Load a model
   unload             Unload a model
   ls                 List the models available on disk
   ps                 List the models currently loaded in memory
   import             Import a model file into LM Studio

Serve
   server             Commands for managing the local server
   log                Log incoming and outgoing messages

Remote Instances
   link               Commands for managing LM Link

Runtime
   runtime            Manage and update the inference runtime

Develop & Publish (Beta)
   clone              Clone an artifact from LM Studio Hub to a local folder
   push               Uploads the artifact in the current folder to LM Studio Hub
   dev                Starts a plugin dev server in the current folder
   login              Authenticate with LM Studio
   logout             Log out of LM Studio
   whoami             Check the current authentication status
```

## Screenshot

![Screenshot](screenshot.png)

*Screenshot: 2026-12*










