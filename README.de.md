# ModelSwapBench

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

**Open-Source-Tests der Modellportabilität für echte KI-Workflows.**

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

Beta · Apache-2.0 · Python 3.11 bis 3.13 · Neueste Version: [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/)

## Überblick

Bevor Sie sich auf einen Anbieter festlegen, führen Sie denselben Workflow mit lokalen, Open-Weight-, selbst gehosteten und gehosteten Modellen aus und messen Qualität, Latenz, Richtlinientreue und die **Kosten pro erfolgreichem Ergebnis**. ModelSwapBench unterstützt die Entscheidung über einen Modellaustausch; es ist keine Rangliste und kein Beweis, dass ein Modell allgemein besser ist. Das Schnellstart-Beispiel nutzt einen deterministischen Provider: keine Modell-Downloads, keine kostenpflichtigen Zugangsdaten.

Dieses Projekt gehört zum Ökosystem [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) und ist auch einzeln nutzbar. Linux of AI ist ein unabhängiges Projekt und steht in keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert.

## Funktionen

- Anbieterneutrale Benchmark-Definitionen in YAML/JSON, die Ihnen gehören und die Sie bearbeiten können
- Deterministische, nachweisbasierte Evaluatoren; ein Austausch wird nur empfohlen, wenn alle Pflichtprüfungen bestehen, und Fehlschläge verschwinden nie hinter einem Gesamtwert
- Kosten pro erfolgreichem Ergebnis (`cost_per_success`), berechnet nach Tokenpreisen oder geschätzter Rechenleistung; Schätzungen sind immer als solche gekennzeichnet
- Bericht zum Anbieterwechsel (`exit-report`) und Modell-Routing-Plan pro Aufgabe (`route-plan`)
- Portable Berichte in JSON, CSV, Markdown und HTML sowie ein Reproduzierbarkeitsmanifest
- Nachweise `model-swap-evidence.v1` für die AI Infrastructure Suite (`swap-evidence`)
- Local-first: Gehostete Provider werden nur mit `--allow-hosted` und bei entsprechender Konfiguration genutzt

## Installation

```bash
python -m pip install modelswapbench
```

## Schnellstart

```bash
modelswapbench doctor
modelswapbench validate examples/support-ticket-triage/benchmark.yaml
modelswapbench run examples/support-ticket-triage/benchmark.yaml
modelswapbench report latest --format markdown
modelswapbench compare latest
```

## Grenzen

- Die Ergebnisse sind Nachweise für eine Austauschentscheidung, kein Beweis, dass ein Modell das beste ist.
- Kostenangaben sind Schätzungen, keine gemessene Abrechnung.
- Deterministische Provider simulieren Verhalten; nur Läufe mit Ollama oder OpenAI-kompatiblen Endpunkten spiegeln echte Modelle wider. Gehostete Endpunkte werden in der CI gegen Offline-Nachbildungen in Provider-Form (provider-shaped offline fakes) geprüft, nicht gegen echte Anbieterkonten.
- Bei wenigen Fällen fällt die Entscheidung mit geringer Sicherheit oder mangels Nachweisen aus.
- Der Forge-Adapter deckt die Provider-Schicht ab, nicht die gesamte Agenten-Orchestrierung.

## Sicherheit

| Hinweis | Betroffen | Behoben in |
|---|---|---|
| [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5): Zugangsdaten und Tokens in der `base_url` eines Modells wurden in Laufartefakte und Logs geschrieben | `<= 0.1.0b4` | `0.1.0b5` |

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Vollständige Dokumentation (Englisch)

Befehle, Konfiguration, API und die vollständige Liste der Grenzen stehen in der englischen [README](README.md).

## Lizenz

Veröffentlicht unter der [Apache License 2.0](LICENSE).
