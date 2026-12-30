# RBAi Scholar tools and routes

## Contents

- The six tools
- Filters
- Paging and citation files
- What an answer holds
- What counts as a search
- Errors

## The six tools

| MCP tool | REST route | Input | What comes back |
|---|---|---|---|
| `search_corpus` | `POST /search` | `query` (required), `topK` (default 20), filters | papers matched by meaning, ranked with similarity, term overlap, citations and recency. A term in quotes is required (hybrid search) |
| `search_corpus_keyword` | `POST /search` with `"mode": "keyword"` | the same | papers that contain the exact terms |
| `get_papers` | `POST /papers` | `ids`, 1 to 50 PMIDs or DOIs | each paper found, in the order asked, plus `notFound` (valid identifiers not in RBAi Scholar) and `unrecognized` (neither a PMID nor a DOI) |
| `find_similar_papers` | `POST /similar` | `id` (one PMID or DOI), `topK`, filters | the papers closest in meaning to that paper, the paper itself left out |
| `get_references` | `POST /references` | `id`, `topK`, `offset` | the papers it cites that are in RBAi Scholar, the most similar to it first, and how many works it cites in all |
| `get_citing_papers` | `POST /citing` | `id`, `topK`, `offset` | the papers in RBAi Scholar that cite it (the 500 most cited of them), the most similar to it first, and how often it is cited in all |

`search_corpus` reads a query of up to 8,000 bytes, which is 8,000 characters of plain English, and refuses a longer one with the limit named. `search_corpus_keyword` reads every word. `topK` goes up to 400 for `search_corpus` and `find_similar_papers`, 200 for `search_corpus_keyword` and 100 for `get_references` and `get_citing_papers`, and a larger number is refused. Identifiers can be written in any common form: `21376230`, `PMID: 21376230`, a pubmed.ncbi.nlm.nih.gov link, or a DOI with or without `https://doi.org/` or `doi:`. Citation links come from OpenAlex. Each citation answer says how its papers are ordered.

**Keyword syntax.** Bare terms are combined with AND. `OR` joins alternatives. `NOT term` or `-term` leaves a term out. `"quoted words"` must be adjacent and in that order. A keyword query that matches too many papers to rank in time is declined with a suggestion.

**Quotes mean two things.** Inside a search by meaning, quotes mark a term that must appear, which makes the search hybrid. Inside a keyword search, quotes mark an exact phrase.

## Filters

`search_corpus`, `search_corpus_keyword` and `find_similar_papers` take these:

| Filter | Meaning |
|---|---|
| `yearFrom`, `yearTo` | publication years, inclusive |
| `studyType` | one or more of `randomized controlled trial`, `clinical trial`, `meta-analysis`, `systematic review`, `review`, `practice guideline`, `case report`, `observational study`. A type includes its narrower ones, as in PubMed, so `clinical trial` also finds randomized controlled trials and `review` also finds systematic reviews. Only papers with a PMID have types |
| `author`, `journal`, `titleSearch` | whole words, in any case |
| `isOpenAccess` | open-access papers only |
| `oaStatus` | open-access status as OpenAlex records it: `gold`, `diamond`, `hybrid`, `bronze`, `green` or `closed`. The tool description also names `open`, but that is not an OpenAlex value and matches no paper. Use `isOpenAccess` for every open-access paper |
| `minCitations` | at least this many citations |
| `language` | a language code, such as `en` |
| `doi`, `pmid` | look up one known paper (the search tools only) |

Nearly every paper has the `type` `article`, so use `studyType`, not `type`, to find trials, reviews or guidelines.

## Paging and citation files

- Every tool except `get_papers` takes `offset` for the next page: 0, then `topK`, then 2 × `topK`, with the other inputs unchanged. `offset` + `topK` is at most 200, or 500 for `get_references` and `get_citing_papers`.
- Every tool takes `format`. Leave it out for the readable list, or ask for `ris` (Zotero, Mendeley, EndNote), `bibtex` (Zotero, Mendeley, LaTeX) or `json`. A format costs nothing extra.

## What an answer holds

Each paper has its title, authors, year, journal, DOI, PMID when it has one, citation count, open-access status, article type, PubMed study types when it has any, and abstract. With many results the abstracts are shortened, and the answer says so.

The REST answer also gives the scores. `similarity` is the closeness in meaning (semantic and hybrid), `textRelevance` is the word-match score (keyword), and `relevance` is the ranking score scaled from 0 to 1. Keyword answers add `keywordExpression`, which shows how the query was read. Years are the year a paper was first published, often its online date, so PubMed may show a later year.

## What counts as a search

- Each call of any of the six tools is one search, and so is each request to the five search routes. MCP and REST calls with the same key share one allowance.
- A `get_papers` call of up to 50 identifiers is one search, even when none of them is found. A later page is another search.
- These never count: connecting an app, listing its tools, `GET /stats`, and calls that couldn't run. Those are invalid input, an `offset` past the end, a paper that isn't in RBAi Scholar, and a paper whose reference list or citing papers aren't available.
- Allowances: 20 a day with a free key, 500 with Pro, and 10 a day per address for `POST /search` without a key. They reset at 00:00 UTC (5:30 am in India).

## Errors

Every REST error is JSON with `error` (a sentence) and usually `code`. MCP tools answer with a message that says the same.

| HTTP | `code` | Meaning | What to do |
|---|---|---|---|
| 400 | (none) | a malformed request, such as no `query`, an unknown `mode` or `studyType`, `yearFrom` after `yearTo`, more than 50 `ids`, or `offset` + `topK` over the limit | fix the request |
| 400 | `top_k_too_large`, `query_too_long` | `topK` over the tool's most, or a search by meaning over 8,000 bytes | ask for fewer papers, or send the query's central sentences or use keyword search |
| 400 | `query_too_broad`, `quoted_term_too_common` | a keyword query, or an author, journal or title filter, matches too many papers to rank in time | add a more specific term or narrow the filter |
| 401 | `missing_api_key` | no key on a REST route that needs one. The MCP endpoint answers 401 with a `WWW-Authenticate` header when there is no sign-in or key | sign in, or send a key |
| 403 | `invalid_api_key` | the key is unknown or revoked, or was issued a minute or two ago | wait, or use the current key |
| 404 | `paper_not_found` | the paper is not in RBAi Scholar | check the identifier. Not counted |
| 422 | `paper_not_searchable` | `/similar`: the paper has no stored embedding | start from another paper. Not counted |
| 422 | `no_citation_data` | the paper's reference list or citing papers aren't available | try the paper's DOI if you used its PMID. Not counted |
| 429 | `anonymous_limit` | the 10 searches a day without a key are used up | they come back at 00:00 UTC, or use a free key |
| 429 | `quota_exceeded` | the key's searches for the day are used up | wait for `Retry-After` (00:00 UTC) |
| 429 | `rate_limited` | too many requests in a second | wait a moment and retry |
| 503 | `busy`, `embedding_unavailable`, `index_unavailable` | briefly unavailable | retry after `Retry-After` |
| 502 | `worker_error` | an unexpected failure | retry after a few seconds |

In an MCP app, a used-up allowance reads like "You've used today's 20 free RBAi Scholar searches", and connecting and listing the tools keep working.
