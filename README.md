# Bermuda: law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Bermudian law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>

The law of Bermuda as a git history: one file per section or schedule, one commit per consolidation of a law, and the last amending law in its "Amended by" list as the commit's author. Bermuda Laws Online keeps only each law's current consolidation, so most laws here have one version for now; later consolidations are added as new commits (the Employment Act 2000 and the Motor Car Act 1951 already have two), and `git log` and `git blame` show what each one changed. Picking a date gives the text this record holds that day.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Bermuda's national law, which global-law reads at `bermuda/national/acts/`.

**What is in it now:** the consolidated laws of Bermuda Laws Online, Acts and statutory instruments, being added from 26 November 2026 towards all 1,555 the site lists: the Constitution, the Criminal Code Act 1907, the Companies Act 1981, the Interpretation Act 1951 and the court Acts first. [`laws.csv`](laws.csv) lists every law held, with its number, folder and consolidation day; the history notes printed under the sections are in [`data/amendments.csv`](data/amendments.csv) and the laws' "Amended by" lists in [`data/amended-by.csv`](data/amended-by.csv).

Each Act is in `acts/<year>/<number>-<short title>/` and each statutory instrument in `statutory-instruments/<year>/<number>-<short title>/`, one file per section or schedule (`acts/2000/38-employment/section-12.md` is section 12, vacation leave, of the Employment Act 2000, 2000 : 38); the Constitution's sections are in `constitution/` and the Order's own in `constitution/order/`. Each law's `end.md` holds its "Amended by" list; `data/paths.json` maps each law's id (`employment-act-2000`) to its folder, and [`STRUCTURE.md`](STRUCTURE.md) gives the rules.

The text is in English, as the consolidated PDFs print it, one paragraph per line; each history note (`[Section 12 amended by 2019 : 39 s. 2 effective 1 January 2020]`) is a line of its own.

## Questions as git commands

| Question | Command |
| --- | --- |
| Every change to section 12 of the Employment Act | `git log --follow -p --word-diff -- acts/2000/38-employment/section-12.md` |
| Which consolidation each line of section 12 comes from | `git blame acts/2000/38-employment/section-12.md` |
| Every version of section 12, with its consolidation day | `git log --follow --diff-filter=AM --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- acts/2000/38-employment/section-12.md` |
| Section 12 as it stood on 14 November 2026 | `python tools/in_force_on.py 2026-11-14 acts/2000/38-employment section-12` |

**Outside git**, we also host this record publicly, for free:

- **[Ask Claude about Bermuda law](https://global-law.lexifina.com/v1/try_claude?country=bermuda)**: opens Claude with a first question ready.
- **[Ask ChatGPT](https://global-law.lexifina.com/v1/try_chatgpt?country=bermuda)**: the same question in ChatGPT.
- **[Search Bermuda law on our site](https://lexifina.com/law?country=bermuda&q=vacation+leave)**: a search for "vacation leave", with each provision's text and its versions, no account needed.
- **[Developer REST API](https://global-law.lexifina.com/v1/search_law?query=vacation+leave&jurisdiction=bermuda)**: the same search as JSON, with no key. See the [documentation here](https://lexifina.com/api/global-law).

Both assistants read the record through the free Global law connector (MCP, `https://global-law.lexifina.com/mcp`); the first time, the chat gives you the link that adds it. Ask in English.

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add bermuda/national/acts
python3 tools/law.py show 2026-11-14 bermuda/national/acts/acts/2000/38-employment/section-12.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated at noon, Bermuda time, on the day its consolidated PDF was produced, and carries that day in its `In-force:` and `Consolidated:` trailers (`Date-source: pdf-created`):

- it is the day of the consolidation, the law as amended up to then, not the day any amendment took effect;
- the days amendments took effect are in the history notes and `data/amendments.csv`, and each law's latest is in its `Latest-note-effective:` trailer, which is usually earlier than the commit's day (the Constitution's latest change, by BR 122 / 2017, took effect on 21 August 2020; its PDF was produced on 19 October 2026), and these days are not applied to the commits or to `tools/in_force_on.py`;
- for a day before a law's consolidation, `tools/in_force_on.py` says there is no version, because the source keeps none;
- the site prints text not yet in force in green; that text is left out of main (a few laws have some, such as the Bail Act 2005).

The first six law commits are credited to the publisher, `Attorney-General's Chambers, Bermuda (Bermuda Laws Online)`; from 26 November 2026 each law commit is credited to the last amending law in the law's "Amended by" list (`2026 : 36 (latest amending law listed)`), or to the law itself when it lists none, and says which in an `Author-basis:` trailer. All carry `Kind: consolidated`. A consolidation can carry several amendments at once, so this credits the newest, not each line.

## How it is checked

- `tools/build/check_text.py` reads every PDF again with poppler's `pdftotext`, not the PyMuPDF reader the build uses: the letters and digits of each law's files, in `index.txt` order, equal those of its PDF, word for word (the crest, running header and page numbers excepted).
- `tools/build/check_repo.py` checks that every trailer parses, every commit carries `In-force:`, there are no merges or carriage returns, dates never go backwards and none is after the build day, and the date tool prints the stored text.
- Two builds from the same PDFs gave the same HEAD, and global-law's `check_corpus.py` passes. [`data/source-sha256.tsv`](data/source-sha256.tsv) lists each PDF's sha256 and address, and [`REPRODUCE.md`](REPRODUCE.md) the steps.
- [vulnerabilities/](vulnerabilities/): possible drafting mistakes in this law, found by global-law's detectors and checked by hand. Not run yet.

## What it does not show

- **Earlier text.** Bermuda Laws Online keeps no earlier consolidations, so each history starts at the current one. The Annual Laws (Acts and statutory instruments as made, from 1993) are used only for a few principal Acts with no consolidation here (from a third-party copy, see Sources), and no amendment is replayed.
- **Case law.** Not here: Bermuda's judgments are kept apart from the legislation.
- **Formatting.** Italics, bold and the PDF layout are lost; schedule tables are flattened to one line per printed row, so a cell that wraps can come after the next cell.
- **The authoritative text.** The site says its consolidations "are provided for informational purposes only and do not yet have official sanction"; the authoritative text is the 1989 Revised Laws with replacement pages, the Annual Laws and the Gazette.

## Sources

| Source | Kind | Past versions | Notes |
| --- | --- | --- | --- |
| [Bermuda Laws Online](https://www.bermudalaws.bm) (Attorney-General's Chambers) | Consolidated laws, as PDFs | no, only the current consolidation | Each PDF from its own address (`/Laws/Consolidated Law/<year>/<title>`); the history notes and "Amended by" lists name each amending law and the day it took effect |
| [Hugging Face: endomorphosis/ipfs_bermuda_laws](https://huggingface.co/datasets/endomorphosis/ipfs_bermuda_laws) (third-party dataset) | Principal Acts as enacted, from Bermuda Laws Online's Annual Laws | no | Secondary copy of the annual-law PDFs' text layer (`Source-status:` trailer), used only for principal Acts the consolidations do not hold; each dated on the Operative Date the Act prints |

## Licence

See [`LICENSE`](LICENSE). The legal text is Crown copyright (Copyright and Designs Act 2004, s. 199(1): "Her Majesty is entitled to copyright in every Act of the Legislature"); the site says "This website and its contents are Crown Copyright The Government of Bermuda - All Rights Reserved", sets no terms of use, and has given no licence to reuse it. Lexifina's own contributions (the tools, the arrangement into files, the commit messages and the data tables) are CC0 1.0.

No AI model wrote or changed legal text, and none runs at build time; the scripts were written by an AI model (see [`REPRODUCE.md`](REPRODUCE.md)).

## Visualisations

- [visualisations/](visualisations/): charts drawn from this repository. Not drawn yet.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
