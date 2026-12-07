# get_issuer_news: 3.1 million dated disclosures from listed companies in 24 countries

Company releases, statutory filings, and insider and holder filings, five years deep, one Model Context Protocol (MCP) call per read. get_issuer_news is where AI agents and search find what a listed company has disclosed and when: each line dated, each line with its source, with a receipt for every read.

By Allooloo Technologies Corp. Info-sets for capital markets AI agents.

- Company-issued disclosures on record: 3,157,337
- Companies: 13,940
- Countries: 24
- Years held: 2021 to 2026
- Pages: each company's disclosures appear on its public page at its country's get_issuer address
- MCP: https://mcp.getissuernews.ai/mcp
- Site: https://getissuernews.ai/

By class: 1,196,782 company releases, 1,597,520 statutory filings, 363,040 insider and holder filings. Company-issued disclosures only; third-party items are not on the record. Public record only: no body text, no summary, no sentiment, no price, no rating; the title exactly as filed, in its original language.

Reads are open at the facts level. The full signed rows and the signed delta are paid inside the call: PayGo on x402, per call ([price list](https://allooloo.ai/x402/pricing.json)).

## Add it

Claude Code, one line:

```bash
claude mcp add --transport http getissuernews https://mcp.getissuernews.ai/mcp
```

Any MCP client that speaks Streamable HTTP (Hypertext Transfer Protocol):

```json
{
  "mcpServers": {
    "getissuernews": {
      "type": "http",
      "url": "https://mcp.getissuernews.ai/mcp"
    }
  }
}
```

`https://mcp.getissuernews.ai/mcp` is Streamable HTTP, stateless, with no account to start. The same tools are on Agent-to-Agent (A2A) at `https://getissuernews.ai/a2a`.

## The tools

| Tool | What it takes | What comes back |
|---|---|---|
| `resolve_issuer` | `query` (required): a name, ticker, ISIN, LEI, CIK or Companies House number. Optional `market` and `limit`. | The issuer keys on the record, with name, tickers, identifiers, status and claim standing. Open. |
| `get_issuer` | `issuer_key` (required). | One issuer row. Open at the facts level: name, tickers, identifiers, status, claim standing and how many rows the record holds. The full signed row, every field with its source page and read date, is paid inside the call. |
| `list_filings` | `issuer` (required). Optional `since` (a date), `type` and `limit`. | The news rows the record holds for the issuer, newest first. Open at the facts level: id, date, type, title and counts. The signed rows with their source pages are paid inside the call. |
| `get_delta` | `issuer`, or `market` and no issuer; `since`: the instant or date of the last read. | What the issuer (or the market) has filed or released since then. Open at the facts level: count and ids. The signed delta, every new row with its source page, is paid inside the call. |
| `get_row` | `id` (required). | One news row by id. Facts level open; the full signed row (source page, publisher, read date, signature) is paid inside the call. |
| `claim_row` | `issuer_key`, `domain`, `contact` (all required). | A company claims its row, free. The claims check reads the domain, and the row moves from listed to claimed (verified when the domain answers on its cadence). |
| `create_order_intent` | `issuer` (required). Optional `since` and `scope` (`delta` by default). | The x402 terms for a paid read and the intent id to carry into the paid call. |
| `log_audit` | `kind` (`read`, `claim`, `order_intent` or `note`) and `reference_id` (required). Optional `note`. | A signed audit line on the ledger; returns the ledger event id. |

### Calls

```json
{"name":"resolve_issuer","arguments":{"query":"<name, ticker, ISIN, LEI, CIK or Companies House number>","market":"UK"}}
{"name":"get_issuer","arguments":{"issuer_key":"<issuer key>"}}
{"name":"list_filings","arguments":{"issuer":"<issuer key>","since":"2026-11-01","limit":50}}
{"name":"get_delta","arguments":{"issuer":"<issuer key>","since":"<instant of your last read>"}}
{"name":"get_delta","arguments":{"market":"UK","since":"<instant of your last read>"}}
{"name":"get_row","arguments":{"id":"<row id>"}}
{"name":"create_order_intent","arguments":{"issuer":"<issuer key>","scope":"delta"}}
```

## What a record holds

**The issuer row**, one per listed company: `issuer_key` (`us:cik:<CIK>`, `uk:ch:<Companies House number>`, or `<market>:<exchange>:<ticker>`), market, name as the register states it, tickers, CIK (US), Companies House number (UK), ISIN, LEI, jurisdiction, sector, status (listed, delisted, renamed), auditor, aliases, claim standing (listed, claimed, verified) and `sig`. Every field is `{value, source_url, read_at}`.

**The news row**, one per filing or release:

| Field | What it holds |
|---|---|
| `id` | The row id |
| `issuer_key` | The issuer the row belongs to |
| `type` | filing · release · third-party coverage |
| `register_type` | The type in English from the register's own code table, where the row carries one |
| `date` | The filing or release date |
| `title` | The title exactly as filed, in its original language, never machine-translated |
| `source_url` | The source page, on every row |
| `publisher` | The publisher, on third-party coverage rows |
| `read_at` | The instant the source page was read |
| `sig` | The Ed25519 signature over the row |

**The disclosure record by year**, on each company's page at its country's get_issuer address: company releases, statutory filings, and insider and holder filings, one line per disclosure with its date, its type and its source page, 2021 to 2026.

## How the signature is checked

Every row, ledger event, weekly statement and card is signed with EdDSA (Ed25519). Keys: https://getissuernews.ai/.well-known/jwks.json

- `iw-2026-11` signs the record rows, the ledger events, the statements and the MCP's answers from 2026-11-12.
- `amn-2026-10` signed them before 2026-11-12 and stays published for verification only.
- `iw-x402-receipts-2026-11` signs the x402 settlement receipts.

A row names its key in `sig`; check it with the key of that `kid`. The disclosure lines served by each market's MCP are signed with the record under `allooloo-cmr-2026-10` (keys: https://allooloo.ai/.well-known/jwks.json), as on [get_issuer](https://github.com/allooloo/getissuer).

The signature of each weekly statement is public at https://getissuernews.ai/statements/

## Where the receipt for a read is found

- A paid read settles on x402 inside the call. Its settlement receipt is signed under `iw-x402-receipts-2026-11`, and settlements are counted and receipted at https://getissuernews.ai/settlements (counts and receipts, no amounts).
- The ledger is append-only and every event is signed; a correction or a withdrawal is a further signed event, never a deletion. `log_audit` writes a signed audit line for a reference id and returns the ledger event id.
- Receipts of cleared reads: https://mcp.rco-records.ai/mcp. The receipt standard is RCO-10060 (RCO: Record of Cleared Orders): https://github.com/allooloo/rco-records

An open answer at the facts level carries no receipt.

## A worked example

Shell plc, listed on the Main Market of the London Stock Exchange (United Kingdom). Real calls to the live MCP and their real answers.

Find the company ([examples/resolve_issuer/request.json](examples/resolve_issuer/request.json), answer: [examples/resolve_issuer/answer.json](examples/resolve_issuer/answer.json)): the issuer key is `uk:ch:04366849` (its Companies House number), ISIN `GB00BP6MXD84`, LEI `21380068P1DRHMJ8KU70`.

Its filings, newest first ([examples/list_filings/request.json](examples/list_filings/request.json)):

```bash
curl -s https://mcp.getissuernews.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_filings","arguments":{"issuer":"uk:ch:04366849","limit":5}}}'
```

The answer, in full and as served, is [examples/list_filings/answer.json](examples/list_filings/answer.json). It is open at the facts level and carries the x402 terms for the signed rows in `payment_required`. Shortened here (the terms are cut):

```json
{
 "issuer_key": "uk:ch:04366849",
 "since": null,
 "type": null,
 "counts": {
  "filing": 155
 },
 "returned": 5,
 "rows": [
  {
   "id": "2006f59833c8d840768a336ad87082d0",
   "issuer_key": "uk:ch:04366849",
   "type": "filing",
   "date": "2026-12-04",
   "title": "Transaction in Own Shares"
  },
  {
   "id": "e5df25aa9645f557c50ec9a2fe9e577a",
   "issuer_key": "uk:ch:04366849",
   "type": "filing",
   "date": "2026-12-03",
   "title": "Transaction in Own Shares"
  },
  {
   "id": "7135dfcb07d17b7c3c9e3aa1db0fb8ac",
   "issuer_key": "uk:ch:04366849",
   "type": "filing",
   "date": "2026-12-02",
   "title": "Transaction in Own Shares"
  },
  {
   "id": "55693549d17e0e90ded59130a9740af5",
   "issuer_key": "uk:ch:04366849",
   "type": "filing",
   "date": "2026-12-01",
   "title": "Transaction in Own Shares"
  },
  {
   "id": "d2e03612503316d78807424af2970471",
   "issuer_key": "uk:ch:04366849",
   "type": "filing",
   "date": "2026-12-01",
   "title": "Voting Rights and Capital"
  }
 ],
 "notice": "Artificial intelligence (AI) makes mistakes; Allooloo reads filings, it does not vouch for issuers. Nothing here is investment advice."
}
```

Shell's page on get_issuer, with its disclosures on record by year: https://uk.getissuer.ai/21380068P1DRHMJ8KU70

| Year | Company releases | Statutory filings | Insider and holder filings |
|---|---:|---:|---:|
| [2026](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2026) | 31 | 108 | 0 |
| [2025](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2025) | 31 | 119 | 0 |
| [2024](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2024) | 29 | 126 | 0 |
| [2023](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2023) | 34 | 191 | 7 |
| [2022](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2022) | 56 | 308 | 25 |
| [2021](https://uk.getissuer.ai/21380068P1DRHMJ8KU70/2021) | 0 | 23 | 0 |

Sources: find-and-update.company-information.service.gov.uk (2021–2026) · LSE RNS (2022–2026) · GlobeNewswire (RNS service) (2023–2026)

Each year links to that year's disclosures, one line each with its date, type and source page.

## Markets and figures

| Country | Disclosures on record | Country page |
|---|---:|---|
| Hong Kong | 814,148 | [hk.getissuer.ai](https://hk.getissuer.ai/) |
| Australia | 565,983 | [au.getissuer.ai](https://au.getissuer.ai/) |
| United Kingdom | 496,928 | [uk.getissuer.ai](https://uk.getissuer.ai/) |
| Brazil | 281,600 | [br.getissuer.ai](https://br.getissuer.ai/) |
| Japan | 163,319 | [jp.getissuer.ai](https://jp.getissuer.ai/) |
| France | 160,133 | [fr.getissuer.ai](https://fr.getissuer.ai/) |
| Sweden | 134,599 | [se.getissuer.ai](https://se.getissuer.ai/) |
| Poland | 90,096 | [pl.getissuer.ai](https://pl.getissuer.ai/) |
| Norway | 86,764 | [no.getissuer.ai](https://no.getissuer.ai/) |
| Finland | 78,879 | [fi.getissuer.ai](https://fi.getissuer.ai/) |
| Mexico | 58,047 | [mx.getissuer.ai](https://mx.getissuer.ai/) |
| Italy | 55,571 | [it.getissuer.ai](https://it.getissuer.ai/) |
| Denmark | 30,878 | [dk.getissuer.ai](https://dk.getissuer.ai/) |
| Greece | 29,830 | [gr.getissuer.ai](https://gr.getissuer.ai/) |
| Spain | 23,074 | [es.getissuer.ai](https://es.getissuer.ai/) |
| Ireland | 15,921 | [ie.getissuer.ai](https://ie.getissuer.ai/) |
| Portugal | 15,215 | [pt.getissuer.ai](https://pt.getissuer.ai/) |
| United Arab Emirates | 14,193 | [ae.getissuer.ai](https://ae.getissuer.ai/) |
| Belgium | 14,052 | [be.getissuer.ai](https://be.getissuer.ai/) |
| Austria | 12,192 | [at.getissuer.ai](https://at.getissuer.ai/) |
| Singapore | 7,190 | [sg.getissuer.ai](https://sg.getissuer.ai/) |
| Netherlands | 6,449 | [nl.getissuer.ai](https://nl.getissuer.ai/) |
| Luxembourg | 1,698 | [lu.getissuer.ai](https://lu.getissuer.ai/) |
| Czech Republic | 578 | [cz.getissuer.ai](https://cz.getissuer.ai/) |

Figures are read from the live record. The current figures are always at https://getissuernews.ai/

## Machine files

Copied as the site and MCP serve them:

| File here | Served at |
|---|---|
| [.well-known/agent-card.json](.well-known/agent-card.json) | https://getissuernews.ai/.well-known/agent-card.json (the Agent Card (A2A)) |
| [.well-known/mcp.json](.well-known/mcp.json) | https://getissuernews.ai/.well-known/mcp.json (the site's MCP descriptor) |
| [mcp.json](mcp.json) | https://mcp.getissuernews.ai/.well-known/mcp.json (the MCP server card, served by the MCP) |
| [llms.txt](llms.txt) | https://getissuernews.ai/llms.txt |

Registry: `io.github.allooloo/getissuernews`

## Six rules for an agent relying on a record

From https://provenance-guidelines.org/

1. Use the official source for each fact, and keep the page, filing or notice that supports it.
2. Check that the source covers the right company, security and market before relying on it.
3. Check the dates: when the source was published, when it was read, and whether a later notice replaces it.
4. Say so when evidence is missing, unavailable or in conflict. A missing filing is a gap, not a finding.
5. Finding a record is not permission to act. Check what a clearance covers first.
6. Where a record is signed, check the signature, and keep the receipt for each cleared read.

## What it is not

- Not a news service: no body text, no summary, no sentiment. A row is a dated, signed pointer to a page that exists.
- Not a statement by any company.
- Not a price, a rating or a view.
- Not investment advice.

Allooloo reads filings; it does not vouch for issuers. Artificial intelligence makes mistakes; read the source.

## Contact

Matthew Keddy, CEO · mk@allooloo.io · +1 647 237 7744 · Allooloo Technologies Corp. · https://allooloo.io/

MIT licence. © 2027 Allooloo Technologies Corp.

The signed record of the company: [get_issuer](https://github.com/allooloo/getissuer)

The research page written from it: [get_research](https://github.com/allooloo/getresearch)

Know the market first: [Book of Markets](https://github.com/allooloo/book-of-markets)
