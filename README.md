---
license: cc-by-sa-4.0
language: [en, la, el]
pretty_name: "Allen and Greenough's New Latin Grammar (2026 Critical Digital Edition)"
configs:
  - config_name: frontmatter
    data_files: [{split: train, path: data/frontmatter.parquet}]
  - config_name: toc
    data_files: [{split: train, path: data/toc.parquet}]
  - config_name: grammar_sections
    default: true
    data_files: [{split: train, path: data/grammar_sections.parquet}]
  - config_name: source_footnotes
    data_files: [{split: train, path: data/source_footnotes.parquet}]
  - config_name: verb_index
    data_files: [{split: train, path: data/verb_index.parquet}]
  - config_name: word_subject_index
    data_files: [{split: train, path: data/word_subject_index.parquet}]
  - config_name: authors_and_works
    data_files: [{split: train, path: data/authors_and_works.parquet}]
  - config_name: parallel_references
    data_files: [{split: train, path: data/parallel_references.parquet}]
  - config_name: corrigenda
    data_files: [{split: train, path: data/corrigenda.parquet}]
  - config_name: editorial_notes
    data_files: [{split: train, path: data/editorial_notes.parquet}]
  - config_name: citation_units
    data_files: [{split: train, path: data/citation_units.parquet}]
  - config_name: rag_passages
    data_files: [{split: train, path: data/rag_passages.parquet}]
---

# Allen and Greenough’s New Latin Grammar for Schools and Colleges

## 2026 Critical Digital Edition

Edited by Xinjie Fang, Founder & Director, Classical Cat Digital Humanities Lab.
The 1903 Ginn edition provides the text and the system of citation. The companion
PDF presents the same reading edition on newly composed pages. Its superscript
apparatus numbers lead to the corresponding printed readings.

## Text and apparatus

The primary AST is the corrected `clean_2026` text. The 89 entries in
`corrigenda` preserve the diplomatic 1903 readings and the changes required
to restore them. For each record, reverse the changes in reverse ledger order,
using the stable node or holder and the path relative to that anchor. A null
before- or after-value denotes an absent property. Reapplying the forward
changes reproduces the canonical reading record byte for byte.
The 50 scholarly notes document retained readings, witness variation and a labeled Ginn supplement. Classical quotations reproduce the 1903 Ginn text faithfully. The editors did not re-collate them against OCT or Teubner editions.

## Data dictionary

| Table | Rows | Contents |
| --- | ---: | --- |
| `frontmatter` | 8 | Title, imprint, preface and introductory matter. |
| `toc` | 265 | Printed contents, destination page ranges and resolved record IDs. |
| `grammar_sections` | 643 | Introduction and §§1–642, with the reading AST and complete paradigms. |
| `source_footnotes` | 283 | 282 original footnotes and their digital heading. Anchor IDs point back to the text. |
| `verb_index` | 874 | Principal parts, conjugation classes, printed entries and references. |
| `word_subject_index` | 2,194 | Headwords, subordinate entries and their individually scoped references. |
| `authors_and_works` | 41 | Author and anonymous groups, dates, abbreviations and subsidiary works. |
| `parallel_references` | 1,204 | Old and new edition section numbers with the original OLD / NEW column headings. |
| `corrigenda` | 89 | The printed and critical readings, evidence and reversible, node-anchored changes. |
| `editorial_notes` | 50 | Scholarly notes and the labeled Ginn supplement. |
| `citation_units` | 14,926 | Addressable units, their printed addresses and their selectors in the reading AST. |
| `rag_passages` | 8,022 | Self-contained passages for search and grounded quotation, with index anchors. |

Each row in `data/` has a closed Draft 2020-12 schema in `schemas/`.
Register the schema IDs together for offline validation. The shared types
file defines the recursive AST. Strings are NFC Unicode. JSON Lines uses
UTF-8, sorted keys, compact separators and a final LF. Parquet stores
scalar values and native nested lists and structs. Recursive AST columns
and the polymorphic `printed` and `clean` patch values are canonical JSON
strings. Patch path components are structs with a string key or an integer
index. Nullable required fields follow their record variant. Omit absent
variant fields when converting an Arrow struct to JSON.
Preserve explicit nulls for TOC page fields, parent_toc_id, entry conjugation and author dates.

`printed_pages` is the ordered list of pages on which a record appears.
In the contents, `target_printed_pages` gives the numbers to which the
printed entry points. Unit selectors use zero-based half-open intervals.
`child_range` addresses children of a reading node. `reading_text_range`
addresses Unicode code points in its concatenated text. Apply offsets
before display whitespace folding. Figure paths are relative to the root
of this package. Table cells retain row and column spans and their links
to header cells.

## Retrieval and citation

Search or embed `retrieval_text` and use `index_anchors` for the vocabulary
of the printed indexes. Supply `authoritative_context_markdown` to a reader
or language model with its citation and breadcrumbs. For example, select the
passage whose citation is `AG 517.b` to read its discussion under Conditions
Contrary to Fact. HTML table markup inside Markdown retains spanning cells.
Each paradigm is included whole. Inline brackets beginning `[1903 ed.:`
give the original reading. The primary tables preserve the source character
stream. The text in each AST leaf is ready for display.
Index entries without a resolved citation have their own searchable passage.

## Attribution and integrity

See `NOTICE`, `LICENSE` and `CITATION.cff` for source credits, modification
history, terms of reuse and citation metadata.

From the download directory containing the four release assets and
`RELEASE-SHA256SUMS`, run `sha256sum -c RELEASE-SHA256SUMS`. This checks the
compressed archive, standalone PDF, release manifest and inner checksum list.

Extract the archive in that directory. From the parent directory of the
extracted `public/` folder, run `(cd public && sha256sum -c SHA256SUMS)`.
This checks all 98 payload files and `RELEASE-MANIFEST.json`, which records
the row counts for both table formats.

In the word and subject index, append each `subentries[].qualifier_ast` directly to `headword_ast`. Offset 0 retains its printed separator (comma, space, period, colon, or semicolon). Insert zero extra spaces.

## Following a citation

A printed address may identify several citation units. Index every value in `citation_units.addresses` as a list of matching `unit_id` values and use the record, reading-node and range selectors to distinguish the matches. References expose unit destinations in `target_unit_ids` and direct entry destinations in `target_record_ids`. A null `parent_toc_id` identifies a root contents entry. The folios in the table of contents refer to the 1903 pagination.

`toc.target_ids` lists top-level `record_id` values. The exception is `ag-toc-0254`, *Index to the Meters of Horace* (printed as *Metres*). This heading within a section has no section number of its own, so its destination is a `citation_units.unit_id`.
