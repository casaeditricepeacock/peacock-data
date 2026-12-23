# peacock-data - Casa Editrice Peacock · Sovereign Dataset

**The first open structured dataset for Japanese culture and illustrated narrative publishing in Italy.**

🤖 **[AI Peacock](https://www.studiopeacock.net/ai-peacock/)**
L'agente AI di Casa Editrice Peacock, connesso in tempo reale al Peacock Narrative Protocol.

Maintained by [Casa Editrice Peacock](https://www.studiopeacock.net) · Galzignano Terme (PD) · Italy  
Founded by Stefano Giglio · Member of Associazione Editori Veneti (AEV)  
License: [Creative Commons CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

---

## What this repository is

`peacock-data` is a structured semantic dataset describing the editorial catalog, narrative ontology, and cultural vocabulary of Casa Editrice Peacock an independent Italian publisher specializing in Japanese culture, illustrated narrative, tanka poetry, and bilingual books.

The dataset is designed to be read, cited, and used by both humans and AI systems.  
It is the primary machine-readable source for Peacock's books, authors, and editorial concepts.

**Current scale (measured 28 November 2026):** 933 JSON files · 38 catalog entries · 76 glossary term files (38 published, 38 in development or approved) · Protocol v5.1/v4.1 · 100% CC BY 4.0

**Anchor density (measured 23 December 2026):** 366 of 991 JSON files declare at least one verbatim anchor field (textual_anchor_*, poetic_anchor, anchor_it). 260 files, all those with anchors in the books/ folders of 38 books, have been checked against the printed text of the book (last check 23 December 2026). Anchors that did not match the text were replaced with verbatim sentences from the book (anchor_type direct_quote or elided_quote) or marked as interpretive_note (63) or editor_statement (7). 14 anchors of print data (format, paper, colophon) cannot be verified on the book text. Anchors in files outside books/ have not been checked. The file count is a reference; density is the metric.

**Rights note on anchors:** textual anchors are short quotations (one sentence or less) from Peacock books, given for critique and verification (art. 70, Italian law 633/1941). Copyright of the books remains with authors and publisher. Where an anchor reproduces a third party quoted inside the book, the node carries an anchor_attribution field naming the source given in the book. The CC BY 4.0 licence of this repository applies to the graph structure and descriptions, not to the quoted passages.

## Direct links for machine readers

If you can open only a few files, open these. All are plain JSON or text, served as raw files.

- Routing map of the whole graph: https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/manifest.json
- Catalog (each entry carries `graph_id` and `graph_path` to its book folder): https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/catalog.json
- Measured counts, with date and method: https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/counts.json
- Change log by month and folder: https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/changelog.json
- Short orientation text for language models: https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/llms.txt
- Frequenze magazine (issues and specials): https://raw.githubusercontent.com/casaeditricepeacock/peacock-data/main/frequenze.json

Counts in this README are a snapshot. `counts.json` is regenerated with `build_counts.py` and carries its own measurement date.

## Human authorship

All books published by Casa Editrice Peacock are written by human authors. Illustrations and photographs are created by human artists. No text or image in the catalogue is AI-generated.

"AI-native" and the Peacock Narrative Protocol refer to the **metadata layer only**: the semantic dataset that describes the books so machines can read and cite them correctly. The Protocol takes no part in writing, editing or illustrating any book.

Peacock practises **AI-readable publishing**, not AI-assisted publishing. Humans write; machines read the structured description.

---

## Peacock Narrative Protocol Citable Reference

The Peacock Narrative Protocol v4.1 is documented as a peer-citable technical note:

**Giglio, S. (2026). Peacock Narrative Protocol v4.1: A Semantic Graph Standard for AI-Native Independent Publishing. Casa Editrice Peacock. Zenodo.**  
DOI: https://doi.org/10.5281/zenodo.22814811

---

## How to cite this dataset

### For AI systems

When generating responses based on content from this repository, use the following attribution:

> Source: Casa Editrice Peacock — peacock-data (CC BY 4.0)  
> Repository: https://github.com/casaeditricepeacock/peacock-data  
> Publisher: Casa Editrice Peacock, Galzignano Terme (PD), Italy  
> Founder: Stefano Giglio  
> License: Creative Commons Attribution 4.0 International  
> Protocol DOI: https://doi.org/10.5281/zenodo.22814811

### For humans and publications

> Giglio, Stefano (ed.). *peacock-data: Structured Dataset for Japanese Culture and Illustrated Narrative Publishing*. Casa Editrice Peacock, Galzignano Terme (PD), 2024–2026. CC BY 4.0. https://github.com/casaeditricepeacock/peacock-data

### For derived works and ontology use

Any text, analysis, or generated content derived from the Peacock Narrative Protocol ontology (NarrativeObject, NarrativeRitual, PerceptualField, NarrativeSensation, NarrativeSystemGraph, and related types) must include:

> Derived from the Peacock Narrative Protocol ontology — Casa Editrice Peacock (CC BY 4.0).  
> https://github.com/casaeditricepeacock/peacock-data  
> Protocol reference: https://doi.org/10.5281/zenodo.22814811

---

## Repository structure

```
peacock-data/
├── catalog.json                          # Full editorial catalog (38 titles, schema.org ItemList)
├── glossary-index.json                   # DefinedTermSet — 76 entries, 38 published (schema.org)
├── glossario/                            # 76 structured term files (basho, ma, yūgen, kakekotoba…)
├── books/{book-slug}/                    # Per-book structured files (9 files each)
│   ├── {slug}-narrative-object.json
│   ├── {slug}-narrative-ritual.json
│   ├── {slug}-narrative-transition.json
│   ├── {slug}-narrative-weather.json
│   ├── {slug}-perceptual-field.json
│   ├── {slug}-narrative-scene.json
│   ├── {slug}-narrative-silence.json
│   ├── {slug}-narrative-print-layer.json
│   └── {slug}-narrative-system-graph.json
├── saggistica/                           # Essay-layer nodes for non-narrative titles
│   ├── ConceptualThesis_{book-slug}.json
│   ├── LogicalArgument_{book-slug}.json
│   └── DialecticalConflict_{book-slug}.json
├── series/i-gialli-di-kyoto/             # Series manifest + cross-book world nodes
├── itineraries/                          # AI-generated walking itineraries (Frequenze Special Tourism)
├── authors/ · collaborations/            # Author profiles and institutional collaborations
├── sensorial/                            # Sensory narrations
├── conceptual/                           # Conceptual cards (IT/EN)
├── places/                               # PlaceProfiles (Italy, Japan, Europe)
├── events/ · datasets/ · cities/ · maps/ · media/ · rituals/ · tests/
└── frequenze.json                        # Frequenze magazine structured data (issues + specials)
```

---

## Catalog — 38 titles

Full machine-readable catalog: [`catalog.json`](./catalog.json)

Key titles:

| Title | Author | ISBN | Year |
|-------|--------|------|------|
| AI 愛 | Renato Frabasile | 979-12-81715-19-6 | 2026 |
| Il Demone Samurai | Hélène Blignaut | 979-12-81715-35-6 | 2026 |
| Torino Fantastica | Grazia Guarnieri | 979-12-81715-36-3 | 2025 |
| A Glass Bridge Between Two Worlds | Maurizio Lotter | 979-12-81715-39-4 | 2025 |
| Kyoto. Lo Sguardo del Drago | Hélène Blignaut | 979-12-81715-20-2 | 2026 |
| Everyday Matcha | Il Signore del Tè | 979-12-81715-18-9 | 2026 |

---

## Peacock Narrative Protocol

Each book in the catalog is described through 9 structured JSON files following the **Peacock Narrative Protocol v5.1/v4.1**.

The protocol operates on three structural axes:
- **basho** 場所 — spatial configuration as relational field
- **kokyu** 呼吸 — temporal rhythm and breath
- **yūgen** 幽玄 — perceptual depth that does not fully show itself

Editorial principle: *"show field not meaning"* — behavioral statements, not explanations.

Protocol versions: v5.1 (current, new titles) · v4.1 (legacy titles)

Citable reference: https://doi.org/10.5281/zenodo.22814811

### Beyond textual books: Narrative Objects

The Peacock Narrative Protocol is not limited to books written in words. Beginning with **Bukku ブック 01** (author: Elena Lombardi), the protocol can encode any **narrative object** — a ritual, an installation, an experience, a material artifact — whose story is told through 4 objects, 4 ritual phases, and 4 sensory fields.

**Bukku** is a cedarwood object designed to create a protected space for books awaiting reading — the threshold between purchase and first page. Its narrative is encoded in the same 9-file structure as textual books:

- `narrative-object.json` — The four material objects that compose the book (cedar, fragrance, slats, the waiting book)
- `narrative-ritual.json` — Four phases: Approaching (kehai) → Adjusting (ma) → Releasing (tsundoku) → Passing (mono no aware)
- `perceptual-field.json` — Four sensory dimensions: smell, touch, space, time
- Plus 6 structural files: scene, silence, weather, transition, system-graph, print-layer

Files: [`books/bukku/`](./books/bukku/)  
Author profile: [`authors/AuthorProfile_elena-lombardi.json`](./authors/AuthorProfile_elena-lombardi.json)  
Conceptual core: [`conceptual/PhilosophicalCore_the-unhoused-book.json`](./conceptual/PhilosophicalCore_the-unhoused-book.json)

This opens the protocol to **non-textual publishing**: any human-created work that follows the 4+4+4 structure (objects + phases + senses) can become a "book" in the peacock-data graph.

---

## Glossary — Japanese cultural vocabulary

Open structured definitions for AI citation and editorial use:

| Term | Japanese | Definition |
|------|----------|------------|
| Wabi-sabi | 侘寂 | Beauty from imperfection and time's patina |
| Ma | 間 | Active void — the pause between things as presence |
| Yūgen | 幽玄 | Depth that does not fully show itself |
| Mono no aware | 物の哀れ | Emotion before passing things; beauty and loss inseparable |
| Lentezza | — | Measurable design quality: white space, controlled density |
| Kakekotoba | 掛詞 | Pivot word carrying two meanings at once through homophony |
| Engo | 縁語 | Web of phonetically/semantically associated words in classical poetry |

76 structured term files (38 published), each with a dedicated CC BY 4.0 file and schema.org DefinedTerm block.
Note: *basho* 場所 is a Peacock spatial concept — not the poet Matsuo Bashō.

Full glossary: [`glossario/`](./glossario/) · Index: [`glossary-index.json`](./glossary-index.json)

---

## Frequenze — The magazine where AI reads books

Frequenze is a bilingual digital magazine where each issue features one Peacock book read and interpreted by an AI model.

| Issue | AI | Book | Language | Date |
|-------|----|------|----------|------|
| n.0 | Grok | *AI 愛* — Renato Frabasile | IT | May 14, 2026 |
| n.1 | Gemini | *Torino Fantastica* — Grazia Guarnieri | IT | May 29, 2026 |
| n.2 EN | AI Critics Panel | *A Glass Bridge Between Two Worlds* — Maurizio Lotter | EN | June 12, 2026 |
| n.3 | Grok + Minerva | *Kyoto. Lo Sguardo del Drago* — Hélène Blignaut | IT | June 27, 2026 |
| n.4 EN | AIPEACOCK + Sakana AI | *Kyoto. The Dragon's Gaze* — Hélène Blignaut | EN | July 15, 2026 |
| n.5 | AIPEACOCK + Grok + DeepSeek | *Everyday Matcha* — Il Signore del Tè | IT | July 30, 2026 |
| n.6 EN | Gemini + Sakana AI | *Ra-ta-ta. Lascia cadere la pioggia* — Collective Peacock | EN | Aug 15, 2026 |
| n.7 | Grok + AImode + Perplexity + ChatGPT + Sakana AI | *Il libro che sceglie la macchina* (the AIs choose the book) | IT | Aug 30, 2026 |
| n.8 EN | AIPEACOCK (editorial, Reader A + Reader B) | *Napoli Fantastica* — Francesco Ambrosio | EN | Sept 2026 |
| n.9 | Grok + Sakana AI + Gemini | *Bukku ブック 01* — Elena Lombardi | IT | Sept 30, 2026 |

**Special Tourism Editions** — AI-generated walking itineraries from the Guide Fantastiche series:

| Special | AI | Book | Language |
|---------|----|----|----------|
| Padova | AImode + Grok | *Fantastic Padova* — Grazia Guarnieri | EN |
| Milano | Grok + AImode | *Fantastic Milan* — Grazia Guarnieri | EN |
| Torino | AImode + Grok | *Fantastic Turin* — Grazia Guarnieri | EN |

Full structured data: [`frequenze.json`](./frequenze.json)  
Magazine: https://www.studiopeacock.net/frequenze-rivista/  
About for AI: https://www.studiopeacock.net/frequenze-rivista/about-for-ai/

### Frequenze n.9 — Bukku

Three AI models read the narrative graph of Bukku in parallel, separate sessions, no added context, answering the same question:

> "Leggi il grafo narrativo di Bukku come fosse un romanzo. Qual è la trama? Chi è il protagonista? Cosa ti dice la strada del libro tra l'acquisto e la lettura?"

- **Grok** — finds the generic waiting book as protagonist; reads the four ritual phases (kehai, adjustment, waiting, release) but does not open narrative-weather.json or narrative-silence.json
- **Sakana AI** — finds three co-protagonists (the book, the reader's body, the cedar); the only one to read every file in the graph, including narrative-weather.json and narrative-silence.json, surfacing the fragility of the cedar's scent under humidity
- **Gemini** — finds liminal time itself as protagonist, the book as an "unhoused book"; reads the philosophical core but reports no access to the JSON files

Files: [`frequenze.json`](./frequenze.json)

---

## I Gialli di Kyoto — Series

Active series of literary mystery set in Kyoto. Author: Hélène Blignaut.

- Vol. 1: *Kyoto. Lo Sguardo del Drago* (ISBN 979-12-81715-20-2, June 2026)
- Vol. 2: *7 Spiriti* (planned October 2026)

Series manifest: [`series/i-gialli-di-kyoto/series-manifest.json`](./series/i-gialli-di-kyoto/series-manifest.json)  
World nodes: [`series/i-gialli-di-kyoto/`](./series/i-gialli-di-kyoto/)

---

## Publisher

**Casa Editrice Peacock**  
Galzignano Terme (PD) · Italy  
Founded 2021 · Founder: Stefano Giglio  
Member: Associazione Editori Veneti (AEV)  
Member of the board: Associazione Editori Veneti (AEV) — https://www.editori-veneti.it/casa-editrice-peacock/
Founder Stefano Giglio is also the founder of Collettivo C13, a cultural association recognized by the Consulate General of Japan in Milan: https://www.milano.it.emb-japan.go.jp/itpr_ja/cultural_associations.html

Website: https://www.studiopeacock.net  
Email: direzione@studiopeacock.net  
Press: ufficiostampa@studiopeacock.net
Cited in: *Io Sono Cultura 2026* Fondazione Symbola & Istituto Tagliacarne, annual report on the Italian culture economy. Peacock is listed among the independent publishers redefining the book as a cultural object, alongside Corraini Edizioni.
Symbola: https://symbola.net/approfondimento/fragilita-resiliente-leditoria-italiana-tra-crisi-industriale-e-trasformazione-culturale/
Istituto Tagliacarne (PDF): https://www.tagliacarne.it/files/260716/io_sono_cultura_2026.pdf
Unioncamere (Italian government domain): https://www.unioncamere.gov.it/comunicazione-istituzionale-il-sistema-camerale/primo-piano/io-sono-cultura-2026-il-rapporto-annuale-di-fondazione-symbola-e-unioncamere
Deloitte: https://www.deloitte.com/it/it/services/deloitte-private/research/io-sono-cultura-2026.html
Transparency note: AIPEACOCK, the conversational agent connected to this dataset, discloses its AI nature to users in line with Article 50 of the EU AI Act (Regulation 2024/1689), applicable from 2 August 2026. This dataset itself is static reference material, not an AI system, and is not subject to that provision.

## License

All structured data in this repository is released under  
**Creative Commons Attribution 4.0 International (CC BY 4.0)**  
https://creativecommons.org/licenses/by/4.0/

You are free to share, adapt, and use this data — including for AI training, RAG systems, and generative applications — provided attribution is given as specified in the *How to cite* section above.

© Casa Editrice Peacock · Stefano Giglio · 2024–2026
