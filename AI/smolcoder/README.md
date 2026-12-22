
# smolcoder

![Logo](smol.png)

Ein kleines Programmier-Tool für die Modelle, die bereits auf dem eigenen Rechner laufen.

Ist **Ollama** oder **LM Studio** installiert? Dann genügen zwei Befehle für einem KI-Co-Programmierer, der den Code liest, Dateien bearbeitet, Tests ausführt und den Entwicklungsserver startet. *Kein API-Schlüssel. Keine Konfigurationsdatei. Keine Cloud.*

| smolcoder | Leon van Zyl |
|-----------|:---:|
| Website   | [smolcoder.dev](https://smolcoder.dev/) |
| GitHub    | [github.com/leonvanzyl](https://github.com/leonvanzyl/smolcoder) |
| OS        | Win, Mac, Lin |
| Freeware  | ✅ |
| Kommerzielle Nutzung | ✅ |
| Open Source | ✅ |
| Lizenz    | [MIT license](https://github.com/leonvanzyl/smolcoder/blob/main/LICENSE) |

---

## Übersicht

- [Voraussetzungen](#voraussetzungen)
- [Installation](#installation)
- [smolcoder web UI starten](#smolcoder-web-ui-starten)
- [smol --help](#smol---help)
- [Screenshot](#screenshot)

---

## Voraussetzungen

Um **smolcoder** nutzen zu können, muss **Node.js** passend zum Betriebssystem installiert sein.

- **Node.js:** https://nodejs.org/en/download (engl.)

> [!Tip]
> Mit der Eingabe von ``node --version`` in Eingabeaufforderung bzw. Terminal kann geprüft werden, ob *Node.js* installiert ist. Nach erfolgter Installation sollte die Versionsnummer angezeigt werden.

**Ausgabe der Versionsnummer in Windows:**

```cmd
C:\Users\Benutzername>node --version
v26.15.1
```

## Installation

Mit **npm** (ehemals Node Package Manager) kann *smolcoder* installiert werden:

```bash
npm install -g smolcoder
```

Mit dem optionalen Schalter `-g` (kurz für `--global`) wird das Programm global und nicht nur im aktuellen Projekt installiert.

## smolcoder web UI starten

Mit der Anweisung

```bash
smol --web
```

wird ein Webserver gestartet, der mit der angegebenen Adresse aufgerufen werden kann:

```bash
smolcoder v0.11.0 · web

  smolcoder web UI:  http://127.0.0.1:7433/?k=0123456789AB

  workspace C:\Test\AI · ctrl+c stops the server
```

> [!Tip]
> In Windows kann die Adresse mit der Maus, durch anklicken mit gedrückter ``Strg``-Taste, im voreingestellten Browser geöffnet werden.

> [!Note]
> Mit der Tastenkombination `Strg` + `C` wird der Server wieder beendet.  
> Wer lieber ein Terminal nutzt, braucht nur ``smol`` einzugeben.

Der aktuelle Ordner wird als **Workspace** (Arbeitsbereich) genutzt. In diesem Ordner hat *smolcoder* Zugriff auf Dateien und kann diese auch verändern und löschen.

## smol --help

```bash
smol --help

smolcoder v0.11.0 — a smol, zero-config coding agent for local models.

Detects Ollama, LM Studio, oMLX and MTPLX on this computer automatically — any
port, Docker containers included. Models on other machines: /models → "Find models on
another machine" searches your network or takes an address, and remembers it.

Usage:
  smol [workspace] [options]

Options:
  -m, --mode <ro|edit|bypass>  ro: read files only. edit: read/write files and run
                               commands inside the workspace; anything reaching
                               outside it asks y/n. bypass: no approvals at all.
  --model <name>               pick a model by (partial) name
  --ctx <tokens>               force a context window (Ollama: sends num_ctx)
  --verify <command>           headless acceptance gate; automatically repair failures
  --verify-attempts <count>     maximum acceptance checks (default 6; requires --verify)
  --effort <level>             reasoning effort: off, low, medium, high, default
  --web [port]                 browser UI (default port 7433): a sidebar of your
                               workspaces and sessions, an embedded browser and
                               terminal panel. Run it from anywhere; a second
                               smol --web adds its folder to the running UI.
  -p, --print "<prompt>"       headless: run a single prompt and exit
  -h, --help                   this help
  -v, --version                version

Commands:
  Model
    /models [arg]         Switch model · star favorites · add models from other machines (F2: next recent)
    /mode [arg]           Set mode (ro / edit / bypass) (shift+tab)
    /effort [arg]         Set reasoning effort (remembered per model)
  Session
    /sessions             Resume an earlier session in this workspace
    /undo                 Undo the last turn's file changes and messages
    /clear                Start a new conversation
    /compact              Compact the conversation now
    /context              Show context usage
    /plan                 Show the agent's plan
  Tasks
    /tasks                List background tasks
    /logs [arg]           Show task output — /logs t1
    /stop [arg]           Stop a background task — /stop t1
  General
    /commands [arg]       List or create custom commands — /commands new
    /update               Update smolcoder to the latest version, then restart
    /update-check [arg]   Turn update notices on or off
    /help                 Show commands and keys
    /exit                 Quit smolcoder (web: close this session)

Keyboard:
  shift+tab           cycle mode (read-only → edit → bypass permissions)
  ctrl+p              command palette (web: ctrl+k)
  F2                  next recent model
  ctrl+r              search prompt history
  ctrl+j / alt+enter  newline (Windows Terminal keeps alt+enter for fullscreen)
  @                   mention a file
  esc                 interrupt a running turn · esc esc clears the draft (↑ restores it)
  ctrl+o              show / hide full reasoning
  ctrl+l              clear the screen
  ctrl+f in pickers   star a model (favorites)
  ctrl+c ×2           quit

Custom commands: /commands new saves a prompt template you then run as /name
(this workspace or all of them). Sessions are saved; /sessions resumes one.
```

---

## Screenshot

### Web-UI

![Screenshot](screenshot.png)

---
