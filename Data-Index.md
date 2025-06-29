## 📂 `index.json` – Furtainment Data Index

The `index.json` file located at [`furtainment.com/json/index.json`](https://furtainment.com/json/index.json) serves as the root-level structured data index for the **Furtainment ecosystem**, including the public-facing *Furtain* brand.

This JSON document is designed to be AI-ingestible, machine-readable, and future-facing—ideal for use in apps, knowledge graphs, semantic search engines, and creative APIs.

---

### 🎯 Purpose

This file provides a unified, semantic index of key public data across the Furtainment network, including:

- 📽️ Movies (feature-length animations or furry-themed films)
- 📺 Shows and media (e.g. 3D animated series, short films)
- 🎭 Characters (fictional profiles linked to their respective works)
- 🧑‍🎨 Creators (writers, artists, developers, etc.)
- 🧑‍💼 Staff (core team)
- 🧩 Linked schemas for subdomains, services, or features (e.g. AnthroInfo, FurShows, SnackFerret)

The goal is to make this content easily discoverable by:
- AI agents
- Search engines
- External developers
- Fans or contributors building on the Furtainment universe

---

### 🛠️ Structure Overview

The JSON is organized using modular, linked objects. Example high-level keys include:

```json
{
  "organization": { ... },
  "brands": [ ... ],
  "shows": [ ... ],
  "characters": [ ... ],
  "creators": [ ... ],
  "staff": [ ... ],
  "sameAs": [ ... ],
  "projects": [ ... ],
  "meta": {
    "version": "1.0.0",
    "lastUpdated": "2025-06-29"
  }
}
```

Each key typically points to a `@type`-based schema-compliant object (e.g. `CreativeWork`, `Person`, `Organization`), optionally with cross-referenced `@id` anchors and `sameAs` URLs.

---

### 🧠 Best Practices

- **Keep schema consistent**: Prefer schema.org types and avoid breaking references.
- **Use `@id` values** for linking objects (e.g. character > show > creator).
- **Compact, but meaningful**: This file is designed to serve as a centralized index of structured information—including essential bios, summaries, and metadata—without duplicating full-length creative works or media assets.

---

### 🧪 Use Cases

- 🧭 Search engine knowledge discovery
- 🤖 AI agent summarization
- 📱 App-side autoloading for site content
- 🧱 Content syndication or third-party indexing

---

### 📍 Location

**URL:**  
[`https://furtainment.com/json/index.json`](https://furtainment.com/json/index.json)

**Maintainer:**  
[Furtainment](https://github.com/Furtainment)

---
