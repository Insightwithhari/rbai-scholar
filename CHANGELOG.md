# Changes

What changed in RBAi Scholar and in this repository, newest first. Dates without a year are in 2026.

## 1 January 2027

- The README's Free and Pro section and [docs/api.md](docs/api.md) now say that connecting an app and listing its
  tools need a key or a sign-in. They still never use the allowance. Without either, the MCP endpoint answers
  HTTP 401, as [docs/mcp.md](docs/mcp.md) says.

## 31 December

- The README opens with the RBAi Scholar logo and a row of badges, each linking to its proof: the preprint, the MCP
  Registry entry, bio.tools, Toolome, the Hugging Face Space and dataset, and the two licences. Below them are the
  link-preview card and the first papers of a real answer, from one search on the live service. The images are in
  `assets/`, and [LICENSE-DATA.md](LICENSE-DATA.md) says that neither licence covers them. The citation also comes
  in BibTeX.
- The documentation now matches the live service. A search by meaning reads a query of up to 8,000 bytes
  (8,000 characters of plain English) whole, and keyword search reads every word. `topK` goes up to 400 for
  searches by meaning and similar papers, 200 for keyword search and 100 for a paper's references and citing papers.
  A paper's references and citing papers come most similar to that paper first. `oaStatus` takes OpenAlex's six
  values: gold, diamond, hybrid, bronze, green and closed. The changes are in [docs/api.md](docs/api.md),
  [docs/mcp.md](docs/mcp.md) and the agent skill's `references/tools.md`.
- The READMEs call the tested corpus the version of 15 September 2026, as the preprint does. Older files call the
  same 11,257,530 records the 14 October 2026 version.
- The benchmark README says what the questions share with their abstracts, as measured, and the preprint replaces
  the note that a paper was in preparation.
- `combined_query` in `benchmark/data/questions.json` is described as what it is: the question with its identifier
  appended. `benchmark/MANIFEST.json` records the file's new checksum, and no measured value changed.
- Added `.zenodo.json`, the description Zenodo reads when it archives a release.

## 30 December

- Added an Agent Skill in [skills/rbai-scholar](skills/rbai-scholar): when and how an AI agent should search
  RBAi Scholar, with worked examples run on the live service.
- Added `gemini-extension.json` and `.mcp.json` for the Gemini CLI extension gallery and plugin directories.
- The README and CITATION.cff cite the preprint.

## 29 December

- The README opening names the three ways to search and the remote MCP server.

## 18 December

- Added [docs/security.md](docs/security.md): how RBAi Scholar handles your data.

## 10 December

- Sign-in: after Allow or Deny, a page takes you back to the app by itself and has a Continue button in case it
  doesn't. Before, the browser could stay on the sign-in page after Allow in Gemini, because the browser cancelled
  the redirect to Google's return address.
- Without a key or sign-in, every MCP request, connecting and listing the tools included, answers HTTP 401 with a
  `WWW-Authenticate` header. That header is how an app that adds the server, such as Claude's "Add custom
  connector", can tell that it needs a sign-in. Keys work as before.

## 5 December

- A query and `topK` are taken whole up to the service's real limits, and a request past a limit is refused with
  the limit named. Before, a query was cut at 2,000 characters and a `topK` above 100 was lowered to 100, both
  without a word.

## 22 November

- Descriptions now name all three ways to search: by meaning, by exact terms, or both at once.

## 21 November

- First public release of this repository: the user guide, the REST API and MCP guides, client configurations,
  examples, and the benchmark (data, results, figures and the scorer).
- MCP Registry entry 1.0.4: links this repository, and the API key header is now optional, because ChatGPT and
  Claude can sign in with an email code instead. Entry 1.0.5 says the same in the header's description.
- Sign-in: sending a form twice (a double click on Continue or Allow) no longer ends the sign-in.
- The licence is now in two files: [LICENSE](LICENSE) (MIT, for the code) and [LICENSE-DATA.md](LICENSE-DATA.md)
  (CC BY 4.0, for the data and documentation).
- Added [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md) and this file.

## 18 November

- A paper's references and the papers citing it are ranked by how similar they are to that paper, and each
  result shows its similarity.
- Years are labelled "first published".
- A note says when the closest papers are only loosely related to the question.

## 16 November

- MCP Registry entry 1.0.3: over 24 million biomedical journal abstracts, more than 20 million of them in PubMed.

## 15 and 16 November

- Four tools added: look up papers by PMID or DOI, find similar papers, get a paper's references, and get the
  papers citing it. Results can be exported as RIS or BibTeX.

## 12 November

- Sign in with RBAi Scholar: ChatGPT and Claude connect with an email code, with no key needed.
- A daily allowance per key: 20 searches on the free plan and 500 on Pro.

## 4 October

- First MCP Registry entry (1.0.0).
