# Universal Translator Core

> **OCN Module** — Cross-domain, cross-language, cross-format translation engine for the Omniscient Civilization Nexus (OCN).

[![CI](https://github.com/GALACTIC-UNION/universal-translator-core/actions/workflows/ci.yml/badge.svg)](https://github.com/GALACTIC-UNION/universal-translator-core/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

---

## Overview

**Universal Translator Core (UTC)** handles all translation and format conversion within OCN — natural language (200+ languages), knowledge representation formats (RDF, JSON-LD, Cypher, CSV), and semantic domain mapping (physics ↔ biology ↔ sociology). It provides a single unified interface so any OCN agent can communicate with any other regardless of language, schema, or ontological framing.

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│               Universal Translator Core               │
│                                                      │
│  ┌─────────────┐   ┌──────────────┐   ┌───────────┐ │
│  │  Language   │   │    Format    │   │ Semantic  │ │
│  │   Engine    │   │  Converter   │   │  Mapper   │ │
│  └──────┬──────┘   └──────┬───────┘   └─────┬─────┘ │
│         └─────────────────┴─────────────────┘       │
│                           │                          │
│              ┌────────────▼────────────┐             │
│              │     Context Analyzer    │             │
│              │  (domain + intent aware)│             │
│              └─────────────────────────┘             │
└──────────────────────────────────────────────────────┘
```

---

## Modules

| Module | Path | Responsibility |
|--------|------|----------------|
| **LanguageEngine** | `src/language/` | NLP-based translation across 200+ human languages with domain-context awareness |
| **FormatConverter** | `src/format/` | Bidirectional conversion between RDF, JSON-LD, Cypher, CSV, YAML, XML, OCN-native |
| **SemanticMapper** | `src/semantic/` | Maps concepts across knowledge domains — e.g., "entropy" in physics vs. information theory |
| **ContextAnalyzer** | `src/context/` | Detects source domain, intent, and register to guide translation strategy |
| **GlossaryStore** | `src/glossary/` | Versioned domain-specific terminology and translation memories |

---

## API Surface

Base URL: `https://api.ocn.galactic-union.io/utc/v1`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/translate` | Natural language translation (text in, text out) |
| `POST` | `/convert` | Format conversion (e.g., RDF → JSON-LD) |
| `POST` | `/map-semantic` | Cross-domain concept mapping |
| `POST` | `/detect` | Detect source language, format, and domain |
| `GET`  | `/languages` | List supported languages |
| `GET`  | `/formats` | List supported formats |
| `GET`  | `/health` | Health and readiness check |

### Example — Translate

```bash
curl -X POST https://api.ocn.galactic-union.io/utc/v1/translate \
  -H "Authorization: Bearer $OCN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text": "Quantum entanglement enables non-local correlations.", "target_lang": "id", "domain": "physics"}'
```

---

## Directory Structure

```
universal-translator-core/
├── src/
│   ├── language/      # LanguageEngine
│   ├── format/        # FormatConverter
│   ├── semantic/      # SemanticMapper
│   ├── context/       # ContextAnalyzer
│   └── glossary/      # GlossaryStore
├── docs/
│   ├── index.md
│   ├── api.md
│   └── supported-formats.md
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── config/
│   ├── default.yaml
│   └── glossaries/
├── .github/workflows/ci.yml
├── CONTRIBUTING.md
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/GALACTIC-UNION/universal-translator-core.git
cd universal-translator-core
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp config/default.yaml config/local.yaml
pytest tests/ -v --cov=src
```

---

## License

MIT © GALACTIC-UNION / KOSASIH
