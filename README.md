# @pipeworx/china-accounting-standards

China's Accounting Standards for Business Enterprises (ASBE, 企业会计准则, often called PRC GAAP): the list of standards the Ministry of Finance publishes, and the text of any one standard by number, whole or one article at a time, with the version and effective date it read.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6458+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `cn_asbe_list_standards()` — the Basic Standard and every numbered standard on the Ministry's list, each with its Chinese title, issuing document number where the title carries one, the date the Ministry lists, and a flag on the newest listed version of each number. Answers "which ASBE covers leases" or "is there more than one version of ASBE 22".
- `cn_asbe_get_standard({ number, article?, version?, from_article? })` — the text of one standard. With `article` (a number, or Chinese such as `第三十六条`) it returns that article with its chapter and section. Without it, it returns the chapter outline and the articles in order, about 12,000 characters per call, with `next_from_article` to continue. `number: 0` or `"basic"` reads the Basic Standard. `version` picks an older listed version by document number or year. Answers "what does article 36 of ASBE 33 say".

Every `cn_asbe_get_standard` answer carries a `version` block: `document_number`, `listed_date`, `page_posted_date`, `effective_date` with the sentence it was read from, `is_latest_listed_version` and `other_listed_versions`.

Both return `found: false` with a `reason` (`unparsed_number`, `unparsed_article`, `standard_not_listed`, `version_not_listed`, `article_not_in_standard`) when the request cannot be answered, and throw `upstream_down` when the Ministry's pages cannot be read or no longer parse.

## Auth

Keyless.

## Data sources

- Ministry of Finance of China, Accounting Standards for Business Enterprises — the whole pack. Read live on each call; nothing is stored. Text and titles are in Chinese as published; nothing is translated.

What the next person would otherwise rediscover:

- Several standards are listed twice, once under the 2006 document and once under a later one (22, 23, 24, 25, 30 and 37 at the time of writing). The default is the newest listed version; the older one is still what some companies apply, so the answer always names the other.
- The date beside a list entry is when that version was posted. The effective date is stated in the standard's last article, and the standards issued in 2006 state none in their own text, so `effective_date` is `null` for them and a caveat says so.
- The text is the standard itself. Interpretations (准则解释), application guidance and later amending notices are separate documents and are outside this pack.
- A paragraph that begins by citing another article is not a new article. Articles are accepted only in rising order, so a citation at the start of a paragraph stays inside the article it belongs to.
- One long standard (ASBE 25, insurance contracts) is published with single words split across many inline tags; inline tags are removed without a separator before the text is read.
- The site answers 502 now and then. Each page is asked for once more before the tool reports `upstream_down`, and a standards list that comes back nearly empty is treated as a failure, never returned as a short list.
- The Basic Standard is published as the 2014 ministerial order that amended it, with the amended text following the order. The order's opening paragraphs come back as `notes` on a full read.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "china-accounting-standards": {
      "url": "https://gateway.pipeworx.io/china-accounting-standards/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/china-accounting-standards/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/china-accounting-standards/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/china-accounting-standards/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6458+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/cn_asbe_list_standards \
  -H 'Content-Type: application/json' \
  -d '{}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/cn_asbe_list_standards`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-china-accounting-standards` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/china-accounting-standards/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "china-accounting-standards": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-china-accounting-standards"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about China Accounting Standards data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
