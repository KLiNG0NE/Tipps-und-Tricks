
# Tipps-und-Tricks / Browser / Suchmaschinen

---

## Übersicht

- [Brave Search](#brave-search)
- [DuckDuckGo](#duckduckgo)
- [Ecosia](#ecosia)
- [Qwant](#qwant)
- [SearXNG](#searxng)
- [Startpage](#startpage)

---

## Brave Search

> Anonyme & unabhängige Suchmaschine ohne Zensur[^1]

- **Anbieter:** Brave Software Inc.
- **Ort:** San Francisco, USA
- **Website:** [search.brave.com](https://search.brave.com/ "https://search.brave.com")
- **Suchindex:** Eigener Index

Such-String:

```
https://search.brave.com/search?q=%s
```

## DuckDuckGo

> Schutz, Privatsphäre, Extra an Sicherheit[^1]

Die Suchmaschine betont, dass nicht die meistgesuchten, sondern die besten Suchergebnisse angezeigt würden.

- **Anbieter:** Duck Duck Go, Inc
- **Ort**: Pennsylvania 19301, USA
- **Website:** [duckduckgo.com](https://duckduckgo.com/ "https://duckduckgo.com")
- **Suchindex:** 400+ Quellen wie Wikipedia, Bing, Yahoo, Yandex, …

Such-String:

```
https://duckduckgo.com/?q=%s
```

## Ecosia

> Die Suchmaschine, die Bäume pflanzt[^1]

Suchmaschine, mit deren Gewinnen ökologische Ziele verfolgt werden.

<table>
  <tr>
    <td>Anbieter:</td><td>Ecosia GmbH</td>
  </tr>
  <tr>
    <td>Ort:</td><td>Berlin, Deutschland</td>
  </tr>
  <tr>
    <td>Website:</td><td><a href="https://www.ecosia.org/" title="https://www.ecosia.org">www.ecosia.org</a></td>
  </tr>
  <tr>
    <td>Suchindex:</td><td>Staan, Google, Bing</td>
  </tr>
</table>

*Staan* ist der Suchindex der mitgegründeten European Search Perspective (EUSP)

Such-String:

```
https://www.ecosia.org/search?q=test
```

## Qwant

> Die Suchmaschine, die Sie als Nutzer und nicht als Produkt bewertet[^1]

- Betreiber: QWANT S.A.S.
- Ort: Paris, Frankreich
- Website: [www.qwant.com](https://www.qwant.com/ "https://www.qwant.com")
- Index: Eigener Web-Crawler, Bing, Staan

Such-String:

```
https://www.qwant.com/?q=%s
```

## SearXNG

> SearXNG ist eine Metasuchmaschine. Die Nutzer werden weder nachverfolgt noch werden Profile von ihnen erstellt.[^1]

Website: [searx.space](https://searx.space/ "https://searx.space") (Übersicht verschiedener Anbieter)

Quellcode: [github.com/searxng](https://github.com/searxng/searxng "https://github.com")

Such-String:

```
https://search.hbubli.cc/search?q=%s
```

## Startpage

> Die sicherste Suchmaschine der Welt[^1]

Website: [www.startpage.com](https://www.startpage.com/ "https://www.startpage.com")

Such-String:

```html
https://www.startpage.com/sp/search?query=%s
```

---

[^1]: Claim der Website des Anbieters
