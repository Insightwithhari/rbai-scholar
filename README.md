<p align="center">
  <img alt="The RBAi Scholar mark: an open book with a network of citation nodes" src="https://raw.githubusercontent.com/Insightwithhari/rbai-scholar/main/assets/rbai-scholar-logo.svg" width="96">
</p>

<h1 align="center">RBAi Scholar</h1>

<p align="center"><b>Find biomedical papers by what they mean, by exact terms, or both at once.</b></p>

<!-- Each badge states one fact and links to the page that proves it. Star, fork and download counts are left out
on purpose, and so is a CI badge, because GitHub Actions don't run on this account for now. -->
<p align="center">
  <a href="https://doi.org/10.64898/2026.11.26.769466"><img alt="bioRxiv preprint, DOI 10.64898/2026.11.26.769466" src="https://img.shields.io/badge/bioRxiv-10.64898%2F2026.11.26.769466-B31B1B"></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Insightwithhari%2Frbai-scholar/versions/latest"><img alt="Listed in the MCP Registry as io.github.Insightwithhari/rbai-scholar" src="https://img.shields.io/badge/MCP_Registry-io.github.Insightwithhari%2Frbai--scholar-0B65C9?logo=modelcontextprotocol&logoColor=white"></a>
  <a href="https://bio.tools/rbai-scholar"><img alt="Listed in bio.tools as rbai-scholar" src="https://img.shields.io/badge/bio.tools-rbai--scholar-0B65C9"></a>
  <br>
  <a href="https://toolome.bio/tools/rbai-scholar/?ref=badge"><img alt="Featured on Toolome" src="https://toolome.bio/badge/featured.svg"></a>
  <a href="https://huggingface.co/spaces/thdi/rbai-scholar"><img alt="Open the RBAi Scholar search in a Hugging Face Space" src="https://huggingface.co/datasets/huggingface/badges/raw/main/open-in-hf-spaces-sm.svg"></a>
  <a href="https://huggingface.co/datasets/thdi/rbai-scholar-benchmark"><img alt="The benchmark as a Hugging Face dataset" src="https://huggingface.co/datasets/huggingface/badges/raw/main/dataset-on-hf-sm.svg"></a>
  <a href="LICENSE"><img alt="Code licence: MIT" src="https://img.shields.io/badge/code-MIT-64748B"></a>
  <a href="LICENSE-DATA.md"><img alt="Benchmark data licence: CC BY 4.0" src="https://img.shields.io/badge/benchmark_data-CC_BY_4.0-64748B"></a>
  <!-- Zenodo: once Zenodo is switched on for this repository and archives a release, add its DOI badge here, as
  rbai-cli's README does. Use the concept DOI that Zenodo shows, which always points to the newest version:
  <a href="https://doi.org/10.5281/zenodo.NUMBER"><img alt="DOI 10.5281/zenodo.NUMBER" src="https://zenodo.org/badge/DOI/10.5281/zenodo.NUMBER.svg"></a> -->
</p>

<p align="center">
  <a href="https://thedreamlabinnovations.com/rbai-scholar#quickstart">Get a free key</a> ·
  <a href="https://thedreamlabinnovations.com/rbai-scholar">Website</a> ·
  <a href="docs/mcp.md">Setup for every app</a> ·
  <a href="docs/api.md">REST API</a> ·
  <a href="benchmark/README.md">How we tested it</a> ·
  <a href="https://huggingface.co/spaces/thdi/rbai-scholar">Try it on Hugging Face</a>
</p>

<p align="center">
  <img alt="RBAi Scholar: 24.6 million biomedical abstracts, searched by meaning. 20M+ in PubMed. REST API and MCP server. Free API key, 20 searches a day." src="https://raw.githubusercontent.com/Insightwithhari/rbai-scholar/main/assets/rbai-scholar-card.png" width="720">
</p>

RBAi Scholar is a remote MCP server and a REST API for semantic search over more than 24 million biomedical journal
abstracts, more than 20 million of them in PubMed. MCP, the Model Context Protocol, is the standard way AI apps connect
to outside tools, so you can ask in plain language from ChatGPT, Claude, Cursor or VS Code, or call the API from your
own code. You get back real papers, each with its DOI, authors, journal, year, citation count and abstract.

## What an answer looks like

On 31 December 2026 we sent one question to the REST API, without a key: *how do chaperones prevent protein
aggregation*. RBAi Scholar searched 24,610,186 abstracts and put these three papers first:

| | Paper | Journal and year | Citations |
|---|---|---|---|
| 1 | [Chaperone-like food components: from basic concepts to food applications](https://doi.org/10.1039/c7fo01902e) | Food & Function, 2018 | 21 |
| 2 | [Protein Folding Assisted by Chaperones](https://doi.org/10.2174/0929866053587165) | Protein and Peptide Letters, 2005 | 188 |
| 3 | [Aha1 Can Act as an Autonomous Chaperone to Prevent Aggregation of Stressed Proteins](https://doi.org/10.1074/jbc.m114.590141) | Journal of Biological Chemistry, 2014 | 34 |

Each paper also came with its authors, PubMed ID, open-access status and abstract. RBAi Scholar keeps adding papers,
so the same question can bring back a slightly different list later. The command that sends this search is under
[For programmers](#for-programmers-the-rest-api).

<details>
<summary>The first lines of that answer, as the API sent them</summary>

```jsonc
{
  "query": "how do chaperones prevent protein aggregation",
  "mode": "semantic",
  "topK": 3,
  "count": 3,
  "results": [
    {
      "doi": "10.1039/c7fo01902e",
      "title": "Chaperone-like food components: from basic concepts to food applications",
      "authors": "Ali Akbari, Fatemeh Bamdad, Jianping Wu",
      "year": "2018",
      "journal": "Food & Function",
      "citations": 21,
      "isOpenAccess": false,
      // ...more fields, among them its PubMed ID, scores and abstract, then the other two papers
```

</details>

## Why use it

- **Your words don't have to match the paper's.** Ask *"which protein stops neurons dying after a stroke"*
  and it finds papers that never use those words.
- **Exact terms when you need them.** Gene symbols, variants and accessions (`TP53`, `p.Gly12Asp`, `rs334`),
  `"quoted phrases"`, `AND` / `OR` / `NOT`.
- **Both at once.** Put the term that must appear in quotes inside a question, and only papers that contain
  it come back, ranked by meaning: *role of "MDM2" in stabilising mutant p53*.
- **Filters:** year, journal, author, open access, citation count, language, and study type: trials, meta-analyses,
  reviews, guidelines, case reports, observational studies. Or look up one paper by its
  DOI, PubMed ID or title words.
- **Real papers only.** Every result is a published paper with its DOI, and its PubMed ID when it has one, so your
  assistant points you to papers that exist.
- **Check, expand, save.** Hand it a reference list and it says which PubMed IDs and DOIs are real papers (up to 50
  in one search). Give it one paper and it finds the papers closest to it. Ask which papers in RBAi Scholar it cites,
  or which of them cite it. Ask for the results as RIS or BibTeX and import them into Zotero, Mendeley or EndNote.
- **Free to start:** 20 searches a day with a free key.

## Start in two minutes

### 1. Get a free key

Enter your email at [thedreamlabinnovations.com/rbai-scholar](https://thedreamlabinnovations.com/rbai-scholar#quickstart),
type the code we email you, and copy your key. It starts with `rbai_sk_` and works about a minute later.
ChatGPT and Claude don't need a key: they sign you in with the same email code (step 2).

### 2. Add RBAi Scholar to your app

**ChatGPT or Claude (website, desktop app or phone).** Add a custom connector with this address:

```
https://scholar.thedreamlabinnovations.com/v1/mcp
```

Most people only need this address. ChatGPT, Claude, Cursor and VS Code all connect to it directly, as the steps
below show. The local connector, [Insightwithhari/rbai-scholar-mcp](https://github.com/Insightwithhari/rbai-scholar-mcp),
is only for apps that can start an MCP server on your own computer but can't connect to one by its address.

- **Claude:** Customize → Connectors → Add → Add custom connector. Paste the address, choose
  **Sign in when needed**, click Add, then **Connect**. The Free plan allows one custom connector.
- **ChatGPT** (where your plan allows custom MCP servers): Plugins → + → Add custom MCP server. Paste the
  address, choose **OAuth**, then Create as a plugin.

An RBAi Scholar page opens: enter your email, type the 6-digit code we email you, and click **Allow**. Your
searches then use your own account's daily allowance (a new email gets a free account).

Prefer a key? Put it at the end of the address (`…/v1/mcp?key=rbai_sk_your_key_here`) and choose **No sign-in**
in Claude or **No authentication** in ChatGPT. Keep that address to yourself: anyone who has it can spend your
searches.

**Claude Code**

```bash
claude mcp add --transport http rbai-scholar https://scholar.thedreamlabinnovations.com/v1/mcp \
  --header "x-api-key: rbai_sk_your_key_here"
```

**Cursor, Kiro, Windsurf and most other apps** (`mcp.json`):

```json
{
  "mcpServers": {
    "rbai-scholar": {
      "url": "https://scholar.thedreamlabinnovations.com/v1/mcp",
      "headers": { "x-api-key": "rbai_sk_your_key_here" }
    }
  }
}
```

**VS Code or Cursor in one click.** Each button adds the hosted server with the entry above. That entry holds
`rbai_sk_your_key_here` in place of a key, so after you add the server, replace it with your own key in the app's
MCP configuration.

<p>
  <a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522rbai-scholar%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fscholar.thedreamlabinnovations.com%252Fv1%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522x-api-key%2522%253A%2522rbai_sk_your_key_here%2522%257D%257D"><img alt="Add RBAi Scholar to VS Code" src="https://img.shields.io/badge/VS_Code-Add_RBAi_Scholar-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" height="28"></a>
  <a href="https://cursor.com/en/install-mcp?name=rbai-scholar&config=eyJ1cmwiOiJodHRwczovL3NjaG9sYXIudGhlZHJlYW1sYWJpbm5vdmF0aW9ucy5jb20vdjEvbWNwIiwiaGVhZGVycyI6eyJ4LWFwaS1rZXkiOiJyYmFpX3NrX3lvdXJfa2V5X2hlcmUifX0%3D"><img alt="Add RBAi Scholar to Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="28"></a>
</p>

VS Code, Claude Desktop's configuration file and other apps: [docs/mcp.md](docs/mcp.md).

### 3. Ask

Your assistant decides when to search. Try:

- *Find recent papers on how alpha-synuclein spreads between neurons in Parkinson's disease.*
- *What has been found since 2020 about off-target effects of CRISPR base editors?*
- *Papers by Jennifer Doudna on genome editing, 2020 onwards.*
- *Open-access studies on the TP53 R273H mutation.*
- *Highly cited papers on antibiotic resistance in Klebsiella pneumoniae.*
- *Are these real papers: PMID 21376230, 10.1038/s41586-021-03819-2?*
- *Find papers like PMID 21376230 from 2022 onwards, as a RIS file for Zotero.*
- *Which papers cite PMID 21376230, and what does it cite?*
- *Meta-analyses since 2020 on SGLT2 inhibitors in heart failure.*

## Free and Pro

| | Searches | Price |
|---|---|---|
| No key (the website and the REST API) | 10 a day | free |
| Free key | 20 a day | free |
| Pro key | 500 a day | ₹49 a month or ₹490 a year |

One key works in your apps and in the REST API, with one allowance for both. Only searches count against it.
Connecting an app and listing its tools never use the allowance, but they still need a key or a sign-in.
Allowances reset at 00:00 UTC (5:30 am in India).

## For programmers: the REST API

```bash
curl -s https://scholar.thedreamlabinnovations.com/v1/corpus/search \
  -H 'Content-Type: application/json' \
  -d '{"query": "how do chaperones prevent protein aggregation", "topK": 3}'
```

That works without a key, 10 searches a day. With a key, add `-H "x-api-key: rbai_sk_your_key_here"`. The
answer is JSON: the ranked papers with their abstracts, and how your query was read.

| Mode | Use it for | Example |
|---|---|---|
| `semantic` (default) | a question in plain language | `which protein stops neurons dying after a stroke` |
| `keyword` | gene symbols, variants, accessions, exact phrases, `AND` / `OR` / `NOT` | `BRCA1 AND "homologous recombination" NOT mouse` |
| hybrid: `semantic` with a term in quotes | a question where one gene, drug or method must be mentioned | `role of "MDM2" in stabilising mutant p53` |

`POST /v1/corpus/papers` looks up to 50 PubMed IDs or DOIs, `POST /v1/corpus/similar` finds the papers closest to one
paper, and `POST /v1/corpus/references` and `POST /v1/corpus/citing` list the papers in RBAi Scholar that a paper cites
or that cite it; all four need a key. Every route takes `format` (`ris` or `bibtex` for a citation file), the searches
and lists take `offset` for the next page, and `/search` and `/similar` take `studyType`.

Every field, filter and error: [docs/api.md](docs/api.md). Python and Node.js examples, no packages needed:
[examples/](examples).

## How well does it work?

We tested it against PubMed, OpenAlex and NIH's LitSense 2.0. Every number can be recomputed from the files in
this repository with one command.

The tests ran on one fixed version of the corpus, the version of 15 September 2026: 11,257,530 records, of which
11,149,057 can be returned by a search. Older files in this repository call the same records the 14 October 2026
version. The live service keeps adding papers (24.6 million records on 16 November 2026), so the same question
asked later can bring back a slightly different list. On 16 November we re-sent the same questions to the live
service: questions in your own words found their paper in the top 10 for 63.8% (65.0% on the tested version),
questions with one required term for 93.3% (93.9%), and short identifier queries in keyword mode for 77.9% (79.1%):
[benchmark/results/live-24m-2026-11-16.json](benchmark/results/live-24m-2026-11-16.json). The published numbers
don't change with it: they are recomputed from the saved results in this repository, not from new searches.
Results on newer versions of the corpus will be added as new, dated files next to these, never in their place.

No single mode serves every need, so each was tested on the need it serves:

- **Questions in your own words.** 500 questions were each written about one paper, the way a researcher would ask, without
  reusing the phrases of its abstract. The paper a question came from was in RBAi Scholar's top 10 for 65% of them, against 28% for
  OpenAlex (46% when we asked it again in November 2026, after it moved to the same embedding model), 19% for LitSense 2.0 and
  under 1% for PubMed, and the lead held on the 380 targets kept out of development.
- **A question with one required term.** With the term marked in quotes, hybrid search found the paper in the
  top 10 for 94% of 328 questions, against 42% for LitSense 2.0 given the same term.
- **Short exact queries** (a gene symbol, a compound, an acronym) are what keyword mode is for: it found the
  paper in the top 10 for 79% of 86 such queries, against 35% for meaning-based search.
- **A first page worth reading.** In 4,389 blinded relevance grades, meaning-based search gave the most relevant
  first page, while hybrid search most often put the paper you have in mind first. A second blinded round of 5,752 grades,
  with OpenAlex's lists fetched again in November 2026, confirmed both. In that round our keyword mode's first page scored
  below OpenAlex's current keyword search (nDCG@10 0.384 against 0.449).
- **Expert labels.** On RELISH, ordering candidates labelled by scientists, RBAi Scholar's ranking scored above
  MedCPT's article encoder (nDCG@10 0.843 against 0.796).

<p align="center">
  <a href="benchmark/figures/fig5-comparators.svg"><img alt="Three charts. a: the share of questions whose paper was in the top 10. For 500 questions, 0.650 for RBAi Scholar and 0.186 for LitSense 2.0. For 328 questions with one required term, 0.939 for RBAi Scholar's hybrid mode and 0.421 for LitSense 2.0 given the term. b: nDCG@10 on RELISH, 0.843 for RBAi Scholar and 0.796 for MedCPT's article encoder. c: MRR@50 when MedCPT re-ranks RBAi Scholar's own candidates, where MedCPT's cross-encoder scores higher on all three question sets." src="https://raw.githubusercontent.com/Insightwithhari/rbai-scholar/main/benchmark/figures/fig5-comparators.svg" width="880"></a>
</p>

The chart is [benchmark/figures/fig5-comparators.svg](benchmark/figures/fig5-comparators.svg). Panel a shows how
often the paper a question came from was in the top 10, for RBAi Scholar and for LitSense 2.0 given the same input.
Panel b shows the RELISH scores. In panel c, MedCPT's cross-encoder re-ranked RBAi Scholar's own candidates and
scored higher than RBAi Scholar's ranking on all three question sets. The values it plots, with their 95% intervals,
are in [benchmark/results/figures/](benchmark/results/figures/): `litsense-500.json`, `litsense-hybrid-332.json`,
`relish.json` and `medcpt.json`.

Retrieval depth, the comparisons with MedCPT, the three index implementations and the statistics:
[benchmark/README.md](benchmark/README.md). To recompute everything: `node benchmark/score.mjs`
(Node.js 18 or newer, nothing to install).

## Good to know

- It searches titles and abstracts, not full texts.
- It finds papers; it does not judge them. Read the papers your assistant cites before you rely on them.

## When something goes wrong

| You see | What to do |
|---|---|
| a message that searching needs you to sign in or a key | sign in (ChatGPT, Claude) or add your key (step 2) |
| 403, `invalid_api_key` | a new key needs about a minute; after regenerating a key, use the new one |
| "You've used today's 20 free RBAi Scholar searches" in an app, or 429 `quota_exceeded` from the REST API | the day's searches are used up; they come back at 00:00 UTC (5:30 am in India), or upgrade to Pro |

More: [docs/mcp.md](docs/mcp.md#when-it-does-not-work).

## What's in this repository

```
docs/api.md     REST API reference: fields, filters, errors, limits
docs/mcp.md     setup for ChatGPT, Claude, Claude Code, Cursor, VS Code and others
mcp/            those app configurations as files
examples/       Python and Node.js search examples
skills/         an Agent Skill (SKILL.md) that teaches an AI agent when and how to search RBAi Scholar
benchmark/      the evaluation: questions, every system's results, the grades, and the scorer
assets/         the logo, the link-preview card and the social preview image
server.json     the MCP Registry entry
plugin.json, mcp.json   the Agent Plugins package that plugin directories such as cursor.directory read
```

The search service's own code is not published. Its embeddings and its search index are not published either.
The benchmark contains no abstract text, because abstracts
belong to their publishers and authors; it has DOIs, PubMed IDs, titles, years and journals instead.

## Cite and licence

If you use RBAi Scholar or its benchmark in your work, please cite the preprint that describes them:

> Chaudhary H, Chowhan RK (2026). RBAi Scholar: Semantic and hybrid biomedical literature search for researchers
> and AI assistants. *bioRxiv*. <https://doi.org/10.64898/2026.11.26.769466>

The same reference in BibTeX, for LaTeX and reference managers:

```bibtex
@article{chaudhary2026rbaischolar,
  title   = {RBAi Scholar: Semantic and hybrid biomedical literature search for researchers and AI assistants},
  author  = {Chaudhary, Hariom and Chowhan, Rimpy Kaur},
  journal = {bioRxiv},
  year    = {2026},
  doi     = {10.64898/2026.11.26.769466},
  url     = {https://doi.org/10.64898/2026.11.26.769466}
}
```

[CITATION.cff](CITATION.cff) holds the same reference, and GitHub's "Cite this repository" button gives it in ready
formats.

Code (the scorer, examples, configurations and the agent skill) is MIT ([LICENSE](LICENSE)). The benchmark data,
results, figures and documentation are CC BY 4.0 ([LICENSE-DATA.md](LICENSE-DATA.md)). Bibliographic metadata comes
from OpenAlex (CC0) and PubMed. What changed and when: [CHANGELOG.md](CHANGELOG.md). To report a problem or suggest a
change, see [CONTRIBUTING.md](CONTRIBUTING.md); for anything security-related, [SECURITY.md](SECURITY.md).

Made by [The Dream Lab Innovations](https://thedreamlabinnovations.com).
