# Connecting to RBAi Scholar

## Contents

- Keys and sign-in
- MCP setup by app
- REST API with curl
- Checking the connection

## Keys and sign-in

- MCP endpoint: `https://scholar.thedreamlabinnovations.com/v1/mcp` (Streamable HTTP).
- REST base URL: `https://scholar.thedreamlabinnovations.com/v1/corpus`.
- A key starts with `rbai_sk_`. The user gets one free at https://thedreamlabinnovations.com/rbai-scholar#quickstart by entering an email address and the code that arrives. It works about a minute later, two at most.
- Send the key as `x-api-key: rbai_sk_...` or `Authorization: Bearer rbai_sk_...`. An app that can't set headers can put it at the end of the address: `https://scholar.thedreamlabinnovations.com/v1/mcp?key=rbai_sk_...`. Anyone who has that address can spend the user's searches, so treat it like a password.
- Apps with OAuth (claude.ai, Claude Desktop, ChatGPT) need no key. They open the RBAi Scholar sign-in page, the user enters an email and the 6-digit code, and clicks Allow. Searches then use that account's allowance, and a new email gets a free account.
- Without a sign-in or a key, every MCP request answers HTTP 401 with a `WWW-Authenticate` header, connecting and listing the tools included.
- Keep keys in environment variables or the app's secret store. Never write one into a file that gets committed, and never print one in an answer.

## MCP setup by app

**claude.ai and Claude Desktop.** Customize, then Connectors, then Add, then Add custom connector. Paste the address, choose Sign in when needed, click Add, then Connect.

**ChatGPT** (where the plan allows custom MCP servers). Plugins, then +, then Add custom MCP server. Paste the address, choose OAuth, then Create as a plugin.

**Claude Code.**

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

VS Code, Claude Desktop's configuration file and other apps are covered in the repository's [docs/mcp.md](https://github.com/Insightwithhari/rbai-scholar/blob/main/docs/mcp.md).

## REST API with curl

Every route takes JSON and answers JSON. Put the key in the `RBAI_SCHOLAR_KEY` environment variable first.

`POST /search` also answers without a key, 10 searches a day per address. Add `"mode": "keyword"` for exact terms:

```bash
curl -s https://scholar.thedreamlabinnovations.com/v1/corpus/search \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $RBAI_SCHOLAR_KEY" \
  -d '{"query": "BRCA1 AND \"homologous recombination\" NOT mouse", "mode": "keyword", "topK": 5, "yearFrom": 2015}'
```

`POST /papers` looks up to 50 PMIDs or DOIs:

```bash
curl -s https://scholar.thedreamlabinnovations.com/v1/corpus/papers \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $RBAI_SCHOLAR_KEY" \
  -d '{"ids": ["21376230", "10.1038/s41586-021-03819-2"]}'
```

`POST /similar`, `POST /references` and `POST /citing` take one paper as `id`:

```bash
curl -s https://scholar.thedreamlabinnovations.com/v1/corpus/similar \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $RBAI_SCHOLAR_KEY" \
  -d '{"id": "21376230", "topK": 5, "yearFrom": 2020}'
```

Send `"format": "ris"` or `"format": "bibtex"` on any route to get a citation file for Zotero, Mendeley, EndNote or LaTeX instead of JSON. Save it with `curl -OJ`.

In Windows PowerShell, quotes inside `-d` are easy to break. Write the JSON to a file and send it with `curl.exe ... --data-binary "@body.json"` instead.

## Checking the connection

- `GET https://scholar.thedreamlabinnovations.com/v1/corpus/stats` needs no key and costs nothing. It answers with `papersIndexed` and `"status": "operational"`.
- Connecting an MCP app and listing its tools never use the allowance. Only tool calls do.
