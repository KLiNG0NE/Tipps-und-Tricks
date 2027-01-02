
# Tipps-und-Tricks / Netzwerk / VPS / Webmin

Tipps und Tricks für Computer und Internet

## Webmin

*Webmin* dient zur grafischen Verwaltung (Administration) eines Servers.

![Logo](webmin.png)

<table>
  <tr>
    <td>Website:</td><td><a href="https://webmin.com/" title="https://webmin.com">webmin.com</a></td>
  </tr>
  <tr>
    <td>Download/Installation:</td><td><a href="https://webmin.com/download/" title="https://webmin.com">webmin.com</a></td>
  </tr>
</table>

## Übersicht

- [Installation](#installation)
- [Webmin – WebUI aufrufen](#webmin-webui-aufrufen)
- [E-Mail-Versand einrichten](#e-mail-versand-einrichten)

---

## Installation

### Installation per Skript-Unterstützung

#### Repository

Zunächst wird das Skript zur Aktivierung des Repositorys heruntergeladen:

```bash
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
```

Anschließend wird es ausgeführt:

```bash
sudo sh webmin-setup-repo.sh
```

#### Installation

Nun kann *webmin* per ``apt-get`` installiert werden:

```bash
sudo apt-get install webmin --install-recommends
```

---

## Webmin – WebUI aufrufen

![Webmin-Anmeldung](webmin-login.png)

Die grafische Benutzeroberfläche kann mit Port ``10000`` im Browser aufgerufen werden:

```bash
https://<Deine-Server-IP>:10000
```

- Der Text von ``<Deine-Server-IP>`` muss mit der eigenen IP bzw. URL ausgetauscht werden.

Bei lokaler Installation z. B. ``https://127.0.0.1:10000``.

- Falls keine Verschlüsselung mit SSL genutzt werden kann, muss ``https`` gegen ``http`` getauscht werden.

> Bei einer vorhandenen *Firewall* sollte der ``Port 10000`` freigegeben werden.

> Die Anmeldung geschieht als Administrator ``root`` mit zugehörigem Passwort.

---

## E-Mail-Versand einrichten

Damit Webmin E-Mail Nachrichten versenden kann, richten wir einen E-Mail-Anbieter ein:

Webmin → Webmin-Konfiguration → E-Mail-Versand

### Externer E-Mail-Anbieter

Für Privatanwendur und kleinere Unternehmen ist es meist einfacher, einen externen E-Mail-Anbieter zu nutzen, als einen eigenen Mail-Server zu betreiben.

###### Beispiel-Konfiguration

Lokaler Mailserver ||
---|---
**E-Mail versenden über** ||
Per SMTP an externen Mailserver | ``smtp.example.org``
**SMTP-Port** ||
Portnummer angeben | ``587``
**SMTP-SSL-Verschlüsselung verwenden** ||
Auswahl | Mit STARTTLS umschalten
**Authentifizierung am SMTP-Server** ||
Anmelden als | ``mail@example.org``
mit Passwort | ``********``
**SMTP-Authentifizierungsmethode**||
Auswahl | Login
**Absenderadresse für Webmin-E-Mails**||
Adresse | ``mail@example.org``
Anzeigename | ``Webmin``

Bei einigen E-Mail-Anbietern müssen die Mail-Adresse von *Authentifizierung* und *Absender* übereinstimmen.

Da einige Einstellungen angepasst werden müssen, ist das Versenden einer **Test-Mail** empfehlenswert.

###### Testmail - Beispiel

```
Dies ist eine Testnachricht von Webmin, die mit den folgenden Einstellungen gesendet wurde:

Mailserver:
Gesendet über: smtp.example.org
SMTP-Anmeldung: mail@example.org
Portnummer: 587
SMTP-Authentifizierung: Login
```

---

## Screenshot

![Screenshot](screenshot-webmin.jxl)

*Screenshot: 2026-12-30*

---

[KLiNG0NE][kling] | [Tipps und Tricks][tut] | [Netzwerk][netzwerk] | [VPS][vps] | Webmin

[kling]: https://github.com/kling0ne/ "github.com/kling0ne"
[tut]: https://github.com/kling0ne/Tipps-und-Tricks/
[netzwerk]: https://github.com/kling0ne/Tipps-und-Tricks/tree/main/Netzwerk/
[vps]: https://github.com/kling0ne/Tipps-und-Tricks/tree/main/Netzwerk/VPS/
