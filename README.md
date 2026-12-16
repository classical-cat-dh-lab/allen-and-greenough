---
license: cc-by-sa-4.0
language: [en, la, grc]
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

## 2026 Critical Digital Edition · v2026.1.1

[Zenodo Concept DOI 10.5281/zenodo.25153891](https://doi.org/10.5281/zenodo.25153891) identifies all versions.
Cite this release as v2026.1.1 and include the passage or section address.

Edited by Xinjie Fang, Founder & Director, Classical Cat Digital Humanities Lab.
The 1903 Ginn edition provides the text and the system of citation. The companion
PDF presents the same reading edition on newly composed pages. Its superscript
apparatus numbers lead to the corresponding printed readings.

## Text and apparatus

The primary AST is the corrected `clean_2026` text. The 163 entries in
`corrigenda` preserve the diplomatic 1903 readings and the changes required
to restore them. For each record, reverse the changes in reverse ledger order,
using the stable node or holder and the path relative to that anchor. A null
before- or after-value denotes an absent property. Reapplying the forward
changes reproduces the canonical reading record byte for byte.
The 59 scholarly notes document retained readings, witness variation and a labeled Ginn supplement. Classical quotations reproduce the 1903 Ginn text faithfully. The editors did not re-collate them against OCT or Teubner editions.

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
| `corrigenda` | 163 | The printed and critical readings, evidence and reversible, node-anchored changes. |
| `editorial_notes` | 59 | Scholarly notes and the labeled Ginn supplement. |
| `citation_units` | 14,926 | Addressable units, their printed addresses and their selectors in the reading AST. |
| `rag_passages` | 8,031 | Self-contained passages for search and grounded quotation, with index anchors. |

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

## Finding the right passage

Index the union of each unit’s `addresses` and `preferred_citation`, where
present. Deduplicate by `unit_id` and use the passage’s `unit_ids` to confirm
its scope. Display captions, including those for the introduction and glossary,
may differ from the printed address. Follow `target_unit_ids` first. For
independent lookup, expand ranges and map 224.I. to `224, COÖRDINATE.` and
224.II. to `224, SUBORDINATE.`. Follow `target_record_ids` for direct
entry destinations. Index references can distinguish contextual and direct
scope. A reference with an unresolved printed anomaly has no asserted target.

A null `parent_toc_id` denotes a root contents entry. The folios belong to
the 1903 edition. The contents list points to records except for the Index to
the Metres of Horace, which points to a citation unit within a section.

## Reading and restoring the apparatus

Each change carries a record-relative `path`. Its equivalent anchored path
starts at the unique AST object with `node_id` equal to `anchor_node_id`.
For a `holder_node_id`, start at the enclosing record or subentry that
directly owns the identified AST. Follow `node_path` from that anchor or
holder, including list indices. Check the expected value before replacing or
deleting it. Reverse both the order of corrections and the order of changes
within each correction. Restore derived table headings and index fields in
the same operation. Each `text_styles` interval specifies an additional
rendition over the indicated Unicode code points within a single leaf.

A bibliographic citation retains its literal wording. Its `canonical_locus`
can use a different numbering scheme. `passage_urns` give edition-specific
retrieval coordinates where verified. `governing_citation_id` identifies
the antecedent of a shortened citation. The author table counts matched
bibliographic prefixes in the reading text. A letter writer may differ from
the named collection. In the verb index, `irreg` is a supplied class for
eight irregular entries. Consult `entry_ast` for the printed forms.

## Rendering passages

Use CommonMark with raw HTML enabled to display tables, rich notations,
languages, images and superscripts. Resolve images from the package root.
Open a figure directly for its original size. Tables have independent
scroll areas. For applications that disable HTML, use `retrieval_text`
or the structured tables. A child preview preserves whole reading blocks.
Consult the child passage for its full text and citations. For reliable
copying of stacked signs use the structured readings, since PDF readers
differ in their handling of replacement text.
