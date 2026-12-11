<div align="center">

# @idaria/plugin-llm-openai

### Nutze OpenAIs GPT-5-Modelle für jeden Agenten in deinem idaria-Team.

Ein signiertes idaria-Plugin, das OpenAI (GPT-5.x) als Provider auf der Providers-Seite in idaria Admin verfügbar macht. Deklarativ: kein Laufzeit-Code, die Modellliste steckt im Manifest.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Built for idaria](https://img.shields.io/badge/built%20for-idaria-2496ED.svg)](https://github.com/byte5ai/idaria)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[**Haupt-Repo**](https://github.com/byte5ai/idaria) · [**Website**](https://idaria.ai) · [**idaria Hub**](https://hub.idaria.ai) · [**Modelle**](#modelle) · [**Installation**](#installation)

🇬🇧 This guide is also available [in English](./README.md).

</div>

---

idaria ist ein selbst-hostbares agentisches OS: stelle Multi-Agent-Teams aus signierten Plugins zusammen, betreibe sie auf der eigenen Maschine und erhalte für jede Aktion eine nachvollziehbare Spur. Dieses Plugin macht OpenAI zu einem der Modell-Provider, auf denen diese Agenten laufen. Haupt-Repo: [byte5ai/idaria](https://github.com/byte5ai/idaria).

## Modelle

| Modell | Klasse |
| --- | --- |
| GPT-5.6 Sol | frontier |
| GPT-6 Astra | frontier |
| GPT-5.6 Terra | balanced |
| GPT-5.6 Luna | fast |

Agenten fragen eine Klasse an (`fast`, `balanced`, `frontier`). idaria bildet die Klasse auf das Modell ab, ein Agent nennt also nie ein festes Modell.

## So funktioniert es in idaria

Ein Modell-Plugin (Kind `model`); nur das Modell-Gateway des Kernels ruft es auf. Es ist ein deklaratives Provider-Plugin, es bringt also keinen Laufzeit-Code mit. Der idaria-Kernel liest beim Laden den `llm_provider`-Block aus `manifest.yaml` (id, Base-URL, Modelle), bevor ein Agent aktiviert wird, und registriert ihn im Provider-Katalog. OpenAI spricht die kanonische OpenAI-Chat-Completions-API. GPT-5 hat das Schema verschärft, also deklariert das Manifest den `max_completion_tokens`-Quirk, damit Anfragen gültig bleiben.

## Installation

1. Installiere über den [idaria Hub](https://hub.idaria.ai) in idaria Admin (Store, Upload), oder lade das gebaute ZIP direkt hoch.
2. Trage auf der Providers-Seite in idaria Admin deinen OpenAI-API-Key ein. idaria legt ihn verschlüsselt im Vault unter `provider:openai/api_key` ab.
3. Weise OpenAI und ein Modell einem Agenten, einem seiner Helfer oder der Faktenprüfung zu.

## Konfiguration

| Setup-Feld | Pflicht | Default | Hinweis |
| --- | :---: | --- | --- |
| `openai_base_url` | nein | `https://api.openai.com/v1` | Für Azure OpenAI oder ein beliebiges OpenAI-kompatibles Gateway überschreiben. |

Der Key wird zentral auf der Providers-Seite gesetzt, nicht pro Plugin, damit die Agentenlaufzeit ihn aus dem geteilten Vault-Scope liest.

## Aus dem Quellcode bauen

```bash
npm ci
npm run build   # tsc, schreibt dist/
npm test        # prüft manifest.yaml gegen die Kernel-Invarianten
```

`npm ci` ist das ganze Setup: Die Typen kommen aus `@idaria/plugin-api` von npm, exakt gepinnt in `devDependencies`. Diese Version ist zugleich die Untergrenze von `compat.core` in `manifest.yaml`; `npm run package` bricht bei Abweichung ab, beide also zusammen anheben. `@idaria/plugin-api` und `@idaria/llm-provider` stellt der idaria-Host zur Laufzeit bereit (optionale Peer-Dependencies).

## Lizenz

[MIT](LICENSE), byte5 GmbH