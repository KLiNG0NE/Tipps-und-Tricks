# Tipps und Tricks&nbsp;/ AI  
Tipps und Tricks für Computer und Internet.

---

![Logo](ai.png)

## Übersicht

- [Was ist AI?](#was-ist-ai)
- [Vor- und Nachteile lokaler KI](#vor--und-nachteile-lokaler-ki)
- [Freeware (lokale KI)](#freeware-lokale-ki)
- [Agents/Harness](#agentsharness)
- [Models](#models)
- [Online-Chatbots](#online-chatbots)

## Was ist AI?

Künstliche Intelligenz (KI), auch artifizielle Intelligenz (AI), englisch artificial intelligence, ist ein Teilgebiet der Informatik, das sich mit der Automatisierung intelligenten Verhaltens und dem maschinellen Lernen befasst. Der Begriff ist schwierig zu definieren, da es bereits an einer genauen Definition von Intelligenz mangelt.

Ein Versuch der Definition von Intelligenz ist, dass sie die Eigenschaft sei, die ein Wesen befähigt, angemessen und vorausschauend in seiner Umgebung zu agieren; dazu gehört die Fähigkeit, Umgebungsdaten wahrzunehmen, d. h. Sinneseindrücke zu haben und darauf zu reagieren, Informationen aufzunehmen, zu verarbeiten und als Wissen zu speichern, Sprache zu verstehen und zu erzeugen, Probleme zu lösen und Ziele zu erreichen. Praktische Erfolge der KI werden schnell in die Anwendungsbereiche integriert und zählen dann nicht mehr zur KI.

*Quelle: Seite „Künstliche Intelligenz“. In: Wikipedia – Die freie Enzyklopädie.*

---

## Vor- und Nachteile lokaler KI ##

Hier sind die wichtigsten Vor- und Nachteile von lokaler KI (also KI-Modellen, die direkt auf deinem eigenen Computer oder Smartphone laufen, statt in der Cloud):

### Vorteile ###

1. **Maximaler Datenschutz & Privatsphäre:**  
Deine Daten verlassen das Gerät niemals. Das ist ideal für sensible Geschäftsdaten, persönliche Tagebücher oder medizinische Informationen, da kein Drittanbieter (wie OpenAI oder Google) Zugriff auf deine Prompts hat.
2. **Kosten** (nach der Anschaffung):  
Einmal installiert, ist die Nutzung in der Regel kostenlos. Es gibt keine Abos und keine Kosten pro generiertem Wort oder Bild ("Token-Gebühren"), egal wie viel du die KI nutzt.
3. **Offline-Fähigkeit:**  
Du kannst die KI überall nutzen, auch ohne Internetverbindung (im Zug, im Flugzeug oder in abgelegenen Gebieten).
4. **Unabhängigkeit & Kontrolle:**  
Du bist nicht von den Servern großer Tech-Konzerne abhängig (keine Ausfälle durch Überlastung). Zudem kannst du das Modell oft anpassen ("fine-tunen"), Zensuren umgehen oder die System-Prompts selbst festlegen.
5. **Schnelle Reaktion** (bei guter Hardware):  
Da die Daten nicht erst zum Server und zurück gesendet werden müssen, entfällt die Netzwerk-Latenz. Die Antwort beginnt oft sofort zu fließen.

---

### Nachteile ###

1. **Hohe Hardware-Anforderungen:**  
Um gute Modelle flüssig laufen zu lassen, benötigst du meist leistungsstarke Hardware. Für Sprachmodelle (LLMs) ist viel Arbeitsspeicher (RAM/VRAM) nötig, für Bildgenerierung eine starke Grafikkarte (GPU). Ohne diese ist die KI extrem langsam.
2. **Geringere Intelligenz/Leistungsfähigkeit:**  
Die allerbesten und "schlauesten" Modelle (wie GPT-4 oder Claude 3 Opus) sind so groß, dass sie momentan kaum auf Consumer-Hardware laufen. Lokale Modelle sind oft etwas kleiner und können bei komplexen logischen Aufgaben an ihre Grenzen stoßen.
3. **Technische Hürden:**  
Die Einrichtung ist oft komplizierter als das Aufrufen einer Webseite. Man muss Software installieren, Modelle herunterladen und oft mit technischen Einstellungen (Quantisierung, RAM-Management) umgehen.
4. **Aktualität:**  
Lokale Modelle wissen nur das, was zum Zeitpunkt ihres Trainings bekannt war. Sie sind nicht in Echtzeit mit dem Internet verbunden (außer man verbindet sie zusätzlich mit Tools), können also keine aktuellen Nachrichten oder Echtzeit-Stock-Daten liefern.
5. **Ressourcenverbrauch:**  
Läuft die KI auf dem Laptop, entleert sich der Akku sehr schnell, und das Gerät wird heiß und laut (Lüfter).

---

## Freeware (lokale KI)

Mit diesen Programmen ist es besonders einfach, den Einstig in die Welt der AI zu finden.

* [LM Studio](https://lmstudio.ai/download)  
  LLMs auf dem Computer ausprobieren. Chat-Oberfläche und programmierbare API.
* [LM Studio Bionic](https://lmstudio.ai/)  
  Ein Agent, der für offene Modelle entwickelt wurde. Von Grund auf lokal. Entwickelt für Kreativität, Arbeit und Programmierung.
* [Stability Matrix](https://github.com/LykosAI/StabilityMatrix)  
  Oberfläche zum Installieren verschiedener Bildgeneratoren.
* [Pinokio](https://pinokio.computer/)  
  Mit dieser Oberfläche können verschiedene AI-Systeme sehr einfach installiert werden.
* [AnythingLLM](https://anythingllm.com/)  
  Ein privater KI-Assistent, der vollständig auf dem eigenen Computer läuft. Keine Konten, keine API-Schlüssel, keine Token-Beschränkungen.
* [FreeToken](https://www.flashml.ai/)  
  Schnelle Engine für größere Models
* [Voicebox](https://voicebox.sh/)  
  Sprachsynthese bzw. Text-to-Speech (TTS), Voice cloning, Diktate, Storyline, MCP, API
* [KoboldCpp](https://koboldcpp.net/)  
  Engine, um GGML- und GGUF-Models zu betreiben, viele Features.
* [Unsloth](https://unsloth.ai/)  
  LLMs, Diffusionsmodelle für Bilder und Videos, MLX-, GGUF- und Audiomodelle ausführen, trainieren und bereitstellen.
* [Jan](https://www.jan.ai/ "https://www.jan.ai")  
  Lokale KI
* [Strata](https://github.com/Niko1221/Strata)  
  Kann besonders große Modelle auf Grafikkarten betreiben, die eigentlich dafür zu wenig Speicher besitzen. Schnelle Token-Generierung.
* [seppia](https://github.com/sfumato-ai/seppia)  
  Besonders leistungsfähig, unterstützt nur best. Modelle.

---

## Agents/Harness

- [DeepSeek Harness](https://deepseek.com/harness/en/ "https://deepseek.com") (engl.)
- [OpenCode](https://opencode.ai/de "https://opencode.ai")
- [Cline](https://cline.bot/ "https://cline.bot") (engl.)
- [smolcoder](https://smolcoder.dev/ "https://smolcoder.dev") (engl.)
- [Pi Coding Agent](https://pi.dev/ "https://pi.dev") (engl.)
- [OpenClaw](https://openclaw.ai/ "https://openclaw.ai") (engl.)
- [Hermes Agent](https://hermes-agent.nousresearch.com/ "https://hermes-agent.nousresearch.com") (engl.)
- [Orca](https://orca.dev/ "https://orca.dev") (engl.)

---

## Models

Europäische/deutsche Open-Weight-Modelle

| Model                | Website                                          | Modelcard                                  | Anmerkungen                               |
|----------------------|:------------------------------------------------:|:------------------------------------------:|-------------------------------------------|
| Bienenelfe 1.1 GGUF  | [aleph-alpha.com][aleph-alpha.com]               | [Bienenelfe 1.1 GGUF][Bienenelfe 1.1 GGUF] | GGUF-Version von *Bienenelfe 1.1*         |
| Bienenelfe 1.1       | [aleph-alpha.com][aleph-alpha.com]               | [Bienenelfe 1.1][Bienenelfe 1.1]           | Aktualisierte Version von *Bienenelfe 1.* |
| Bienenelfe 1         | [aleph-alpha.com][aleph-alpha.com]               | [Bienenelfe 1][Bienenelfe 1]               | Ursprünglich *Kolibri 1*                  |
| Kolibri 1            | [aleph-alpha.com][aleph-alpha.com]               | [Kolibri-1][Kolibri-1]                     |                                            |
| Teuken 7B            | [www.iais.fraunhofer.de][www.iais.fraunhofer.de] | [Teuken-7B][Teuken-7B]                     | OpenGPT-X                                  |

[www.iais.fraunhofer.de]: https://www.iais.fraunhofer.de/de/branchen-themen/themen/generative-ki/opengpt-x.html "https://www.iais.fraunhofer.de"
[aleph-alpha.com]: https://aleph-alpha.com/bienenelfe/ "https://aleph-alpha.com"
[Bienenelfe 1.1]: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1 "https://huggingface.co"
[Bienenelfe 1.1 GGUF]: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1-GGUF "https://huggingface.co"
[Bienenelfe 1]: https://huggingface.co/Aleph-Alpha/Bienenelfe-1 "https://huggingface.co"
[Kolibri-1]: https://huggingface.co/Aleph-Alpha/Kolibri-1 "https://huggingface.co"
[Teuken-7B]: https://huggingface.co/openGPT-X "https://huggingface.co"

### Model-Info

* https://www.canirun.ai/

---

## Online-Chatbots

- ChatGPT: [chatgpt.com](https://chatgpt.com/ "https://chatgpt.com") – OpenAI (USA)
- DeepAI: [deepai.org](https://deepai.org/chat "https://deepai.org") – Deep AI, Inc. (USA)
- Z.ai: [chat.z.ai](https://chat.z.ai/ "https://chat.z.ai") – Beijing Zhipu Huazhang Technology Co., Ltd. (China)
- Perplexity AI: [www.perplexity.ai](https://www.perplexity.ai/ "https://www.perplexity.ai") – Perplexity AI, Inc (USA)
- Quillbot: [quillbot.com](https://quillbot.com/de/ "https://quillbot.com") – Learneo, Inc.(USA)
- DuckDuckGo AI: [duck.ai](https://duck.ai/ "https://duck.ai") – Duck Duck Go, Inc. (USA); Modelle von OpenAI und Anthropic
- Claude: [claude.ai](https://claude.ai/ "https://claude.ai") – Anthropic PBC (USA), (Anmeldung erforderlich)
- AI Horde: [aihorde.net](https://aihorde.net/) – Wird von Freiwilligen angeboten.
- Kobold Lite: [lite.koboldai.net](https://lite.koboldai.net/) – Basiert auf AI Horde.

---

[KLiNG0NE](https://github.com/KLiNG0NE/) / [Tipps-und-Tricks](https://github.com/KLiNG0NE/Tipps-und-Tricks/) / [AI](https://github.com/KLiNG0NE/Tipps-und-Tricks/blob/main/AI/)












