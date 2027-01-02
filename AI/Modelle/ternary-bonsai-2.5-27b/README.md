
# Ternary Bonsai 2.5 27B

![Logo](ternary-bonsai.png)

Ich habe die offiziellen Empfehlungen aus dem Model Card / den PrismML-Docs recherchiert. Hier sind die empfohlenen Einstellungen für **Ternary Bonsai 2.5 27B** in LM Studio:

## Sampling-Parameter (offiziell empfohlen)

| Parameter | Thinking-Modus (Default) | Instruct-Modus |
|---|---|---|
| Temperature | 1.0 | 0.7 |
| Top P | 0.95 | 0.80 |
| Top K | 20 | – (Standard) |
| Min P | **0.0** (explizit setzen!) | 0.0 |
| Presence Penalty | 0.0 | 1.5 |
| Repetition Penalty | 1.0 | – (Standard) |

## Reasoning-Budget

- **Reasoning Effort:** `xhigh` (Default) oder `medium`
- **Wichtig:** `low` wird laut Model Card **nicht unterstützt**
- **Max Tokens / Kontext:** mindestens **16384** setzen – das Template nutzt standardmäßig xhigh Reasoning, und ein kleiner Cap bricht die Generierung mitten im Denkprozess ab, bevor eine Antwort kommt

## Wichtige Hinweise für LM Studio

1. **`min_p = 0.0` explizit setzen!** llama.cpp verwendet sonst den Standardwert `0.05`, was das Sampling still verändert. In LM Studio findest du das unter *Chat-Einstellungen → Sampling*.
2. **Engine-Version prüfen:** Bonsai 2.5 speichert seine Gewichte in einer rotierten Basis – der Runtime muss die passende Hadamard-Transformation anwenden (llama.cpp Build **b11556 oder neuer**). Ältere LM Studio-Versionen mit eingebundener Engine liefern ohne Warnung Unsinn. Prüfe unter *Einstellungen → Engine*, ob eine Bonsai-fähige Version installiert ist.
3. **Modus nicht mischen:** Die beiden Parameter-Sätze sind für unterschiedliche Modi gedacht – die veröffentlichten Benchmarks nutzen die Thinking-Werte.

Quellen: [PrismML-Docs](https://docs.prismml.com/models/bonsai-2-5-27b), [Model Card auf Hugging Face](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) und der Demo-Repo, der als Referenz für die Laufzeit-Einstellungen gilt.
