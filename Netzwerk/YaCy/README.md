
# Tipps-und-Tricks / Netzwerk / YaCy

![Logo](yacy.png)

*YaCy*[^1] ist eine Open Source-Suchmaschine.

[^1]: Der Name stammt ursprünglich von *"Yet another Cyberspace",* ausgesprochen wie englisch *"ya see".*

<table>
  <tr>
    <td>Website:</td><td><a href="https://yacy.net/" title="https://yacy.net">yacy.net</a></td>
  </tr>
  <tr>
    <td>Download:</td><td><a href="https://yacy.net/download_installation/" title="https://yacy.net">yacy.net</a></td>
  </tr>
  <tr>
    <td>Aktuelle Version:</td><td>v1.942</td>
  </tr>
  <tr>
    <td>Veröffentlicht:</td><td>2026-08-15</td>
  </tr>
  <tr>
    <td>Entwickler:</td><td>Michael Christen</td>
  </tr>
  <tr>
    <td>Erscheinungsjahr:</td><td>2004</td>
  </tr>
  <tr>
    <td>Lizenz:</td><td>GPL</td>
  </tr>
</table>

---

## Installations-Ordner

```
%LOCALAPPDATA%\Programs\YaCy\
```

## YaCy starten

```
%LOCALAPPDATA%\YaCy\startYACY.bat
```

## YaCy im Debug-Modus starten

```
%LOCALAPPDATA%\YaCy\startYACY_debug.bat
```

## YaCy beenden

```
%LOCALAPPDATA%\YaCy\stopYACY.bat
```

## Logos

```
%LOCALAPPDATA%\YaCy\htroot\env\grafics
```

YaCyLogo_120ppi.png

## Einstellungen

Viele Einstellungen können in der Datei ``yacy.conf`` vorgenommen werden. Sie befindet sich in folgendem Ordner:

```
%LOCALAPPDATA%\YaCy\DATA\SETTINGS\yacy.conf
```

### Wichtige Einstellungen

| Bezeichnung | Standardwert | Hinweise |
|---|---|---|
| promoteChatPageGreeting | Private Chat with Your Own Knowledge | Chatseite - Begrüßungstext |

- Vorlage: [github.com/yacy](https://github.com/yacy/yacy_search_server/blob/master/defaults/yacy.init)

*Quelle:* [yacy.net](https://yacy.net/operation/yacy_conf/ "https://yacy.net")

---

[KLiNG0NE][kling] | [Tipps und Tricks][tut] | [Netzwerk][netzwerk] | [YaCy][yacy]

[kling]: https://github.com/kling0ne/ "github.com/kling0ne"
[tut]: https://github.com/kling0ne/Tipps-und-Tricks/
[netzwerk]: https://github.com/kling0ne/Tipps-und-Tricks/tree/main/Netzwerk
[yacy]: https://github.com/kling0ne/Tipps-und-Tricks/tree/main/Netzwerk/YaCy
