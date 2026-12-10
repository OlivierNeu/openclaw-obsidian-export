---
title: openclaw-obsidian-export reference
aliases:
  - openclaw-obsidian-export implementation reference
tags:
  - reference
  - conversion
  - markdown
---

# openclaw-obsidian-export reference

## Role

This service turns personal notes and electronic books into standard Markdown,
together with their metadata, before they are added to a knowledge base.

It is used by an ingestion pipeline: the pipeline sends one document, the
service returns clean text and structured metadata that the knowledge base can
index without guessing.

## How it works

1. The pipeline sends one document over HTTP and waits for the answer. The
   service keeps no state between two conversions.
2. A note written with wiki-style links and embeds is rewritten into standard
   Markdown. Its header is returned twice: as structured data, and as a short
   readable list. The outgoing links and the inline tags are returned
   separately.
3. An electronic book is converted to Markdown. The cover, the table of
   contents and the other navigation pages are dropped; the chapters are kept.
   The answer has the same shape as for a note.
4. A PDF is not converted. The service reports how much text and how many
   images it contains and recommends a conversion route. The caller decides.
5. The pipeline can ask the service to store a converted document in a
   cache of source extracts, one folder per owner, each file named after the
   document and its content hash. The cache can be listed, and files that no
   longer exist at the source can be moved to an archive folder.
6. A health check answers as long as the conversion program is available.

Rules:

- Input size is bounded per document type; a larger document is refused.
- Owner names and file names are validated; a path outside the owner's folder
  is refused.
- A cache failure never blocks the conversion pipeline: the cache is a derived
  copy, not the source of truth.
- The image embeds one pinned version of the note conversion program and
  verifies its checksum at build time.

## Interfaces

The place of this service among the other systems is described in internal
architecture notes (private).

- Receives: one document per HTTP request from an ingestion pipeline; the
  upstream note conversion program, pinned by version.
- Provides: Markdown and metadata as JSON, and a container image published to
  two container registries.

## Reference implementation

| Identifier | Element | Locations |
| --- | --- | --- |
| `openclaw-obsidian-export#api.health` | Health check | `app.py` |
| `openclaw-obsidian-export#api.convert` | Note conversion to standard Markdown with metadata | `app.py` |
| `openclaw-obsidian-export#api.convert-epub` | Electronic book conversion and navigation filter | `app.py`, `epub_filter.lua` |
| `openclaw-obsidian-export#api.pdf-stats` | PDF text and image statistics with a route recommendation | `app.py` |
| `openclaw-obsidian-export#cache.persist-md` | Source extract cache: store, list, archive | `app.py` |
| `openclaw-obsidian-export#image.binary-pin` | Image build with the pinned conversion program | `Dockerfile` |

The last column is rewritten by `python3 tools/docrefs.py sync`.

## Detailed documentation

- [README](../README.md): the health and note conversion endpoints, their
  request and response formats, usage, build and release.
- The other endpoints are described by the docstring of each route in
  [`app.py`](../app.py).
- The navigation filter is described at the top of
  [`epub_filter.lua`](../epub_filter.lua).

## Known gaps

Recorded on 2026-12-10. None of these is corrected by the change that
introduced this document.

- The README documents only the health check and the note conversion. The
  electronic book, PDF statistics and cache endpoints are described nowhere
  outside the code.
- The tests need a running container and are not run by the build workflow:
  an image is published without them.
- The module description at the top of `app.py` and the application
  description still present the service as a note converter only.
- The build workflow references actions by tag, not by commit.
