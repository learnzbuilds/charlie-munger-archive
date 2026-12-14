# Charlie Munger Archive (1979–2023)

A structured Markdown index of Charles T. Munger's public record (1924–2023): his talks, Berkshire Hathaway meeting remarks, Daily Journal meetings, Blue Chip Stamps and Wesco letters, interviews, essays, books, the books he recommended, and the stories he and the people around him told. Companion to [warren-buffett-archive](https://github.com/learnzbuilds/warren-buffett-archive); Munger's Berkshire meeting answers link straight into that repo's transcripts at the exact line.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 133 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 104 Markdown files with YAML frontmatter
- **Stories:** 133 sourced episodes
- **Time span:** 1979–2023
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-speeches-and-talks/`](01-speeches-and-talks/) | Speeches, Lectures and Talks (1986–2020) | 11 |
| [`02-berkshire-meeting-remarks/`](02-berkshire-meeting-remarks/) | Berkshire Hathaway Annual Meeting Remarks (1994–2023) | 30 |
| [`03-daily-journal-meetings/`](03-daily-journal-meetings/) | Daily Journal Corporation Annual Meetings (2014–2023) | 10 |
| [`04-blue-chip-and-wesco-letters/`](04-blue-chip-and-wesco-letters/) | Blue Chip Stamps and Wesco Financial Letters (1978–2009) | 33 |
| [`05-interviews/`](05-interviews/) | Interviews (1990s–2023) | 4 |
| [`06-essays-and-op-eds/`](06-essays-and-op-eds/) | Essays, Parables and Op-Eds | 3 |
| [`07-books/`](07-books/) | Books by and about Munger | 4 |
| [`08-recommended-books/`](08-recommended-books/) | Books Munger Recommended | 9 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 133 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Charles T. Munger"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Munger's talks, letters and books are copyrighted, so this repo holds metadata, paraphrased summaries and links rather than full text. The one exception is the Berkshire meeting material, which already lives in full in the companion Buffett archive; every Berkshire entry and meeting story here points to an immutable line in that repo. Links were located on December 13, 2026. Secondary transcriptions (James Clear, Farnam Street, Latticework Investing, GuruFocus, rbcpa.com) are labeled as such.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Berkshire transcripts via [learnzbuilds/warren-buffett-archive](https://github.com/learnzbuilds/warren-buffett-archive). Daily Journal transcripts by Richard Lewis at [Latticework Investing](https://latticeworkinvesting.com/transcripts). Speech transcriptions by Whitney Tilson and others as linked.
