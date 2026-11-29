<div align="center">

<img src="logo.png" alt="Kyrodata" width="88" height="88">

# IBGE MCP by Kyrodata

**The whole IBGE, one smart connection: every public IBGE API, searchable and validated through Kyrodata.**

[![mcp registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0.1%2Fservers%3Fsearch%3Dcom.kyrodata%2Fibge%26version%3Dlatest&query=%24.servers%5B0%5D.server.version&label=mcp%20registry&color=635BFF&style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.kyrodata/ibge&version=latest)
[![Glama connector](https://img.shields.io/badge/glama-connector-635BFF?style=flat-square)](https://glama.ai/mcp/connectors/com.kyrodata/ibge)
[![License: MIT](https://img.shields.io/badge/license-MIT-635BFF?style=flat-square)](LICENSE)

</div>

IBGE (Instituto Brasileiro de Geografia e Estatística) is Brazil's official statistics agency.
This is a **remote** [Model Context Protocol](https://modelcontextprotocol.io) server that puts
its public APIs behind 14 tools an AI assistant can chain: find a SIDRA table, understand its
variables, then read the numbers, with the query checked before it reaches IBGE.
There is nothing to install or run: point your agent at the hosted endpoint.

```
https://mcp.kyrodata.com/ibge
```

> **Unofficial.** Not affiliated with, endorsed by or sponsored by IBGE. Data is IBGE open
> data, free to use with attribution; every answer cites its source.

## Get a key

Create one at [kyrodata.com/user/api-keys](https://kyrodata.com/user/api-keys). It is shown
only once. Discovery (`initialize`, `tools/list`) answers without a key; tool calls need one.
Same key and credits as the main [Kyrodata MCP](https://github.com/kyrodata/mcp).

## Connect

**Any agent that accepts a header** (Cline, Claude Code, Cursor, VS Code, Codex, n8n,
Zapier, Make):

```json
{
  "mcpServers": {
    "ibge": {
      "url": "https://mcp.kyrodata.com/ibge",
      "headers": { "Authorization": "Bearer YOUR_KYRODATA_API_KEY" }
    }
  }
}
```

Command-line equivalents:

```bash
claude mcp add --transport http ibge https://mcp.kyrodata.com/ibge \
  --header "Authorization: Bearer $KYRODATA_API_KEY"

codex mcp add ibge --url https://mcp.kyrodata.com/ibge \
  --bearer-token-env-var KYRODATA_API_KEY

gemini mcp add --transport http --header "Authorization: Bearer $KYRODATA_API_KEY" \
  ibge https://mcp.kyrodata.com/ibge
```

**Chat assistants** (claude.ai, ChatGPT) have no field for a key — they ask for your
authorization instead. Add it as a custom connector with the same URL and sign in when
prompted. Walkthrough per client: **[kyrodata.com/developers](https://kyrodata.com/en-US/developers?utm_source=github&utm_medium=readme&utm_campaign=ibge-mcp)**.

## What you get

| Tool | What it answers |
| --- | --- |
| `ibge_search_tables` | Find SIDRA tables by subject, in everyday words |
| `ibge_describe_table` | Variables, levels, periods and categories of one table |
| `ibge_get_table_data` | Read the values, with the query validated first |
| `ibge_find_places` | Place name → official IBGE code (all 5,571 municipalities) |
| `ibge_get_boundary` | Area, centroid, bounding box and GeoJSON of a place |
| `ibge_get_city_profile` | IBGE Cidades indicators for a municipality |
| `ibge_get_country_indicators` | International country profiles by ISO-2 code |
| `ibge_get_name_frequency` | Census first-name frequency by decade, sex and place |
| `ibge_get_release_calendar` | Upcoming IBGE releases |
| `ibge_get_survey_metadata` | Surveys, status and editions |
| `ibge_lookup_cnae` | CNAE 2.0 activity classification |
| `ibge_query_geodesy` | Geodetic stations, tide gauges, datum and height conversion |
| `ibge_search_news` | IBGE News Agency, including release texts |
| `ibge_search_publications` | Catalogue of statistical and geoscientific products |

`tools/list` on the live endpoint is the authoritative list. All tools are read-only.

## How it answers

- **Validated reads.** A wrong variable, period, level or category comes back naming the
  field and the valid options, instead of IBGE's bare error.
- **Every answer carries a citation line** and the SIDRA link.
- **IBGE's symbols are kept** (`-` true zero, `X` withheld, `..` not applicable). Labels stay
  in Portuguese, as IBGE publishes them.

## Running it as a local command (you almost certainly should not)

`bridge/server.py` is a stdio-to-HTTP forwarder, and the `Dockerfile` packages
it. **This is not the server.** The server is remote, and any client that speaks
remote MCP should connect straight to the URL above — one hop fewer, nothing to
install. The bridge exists for two cases only: a client that can only launch a
local command, and a directory that will not score what it cannot build, start
and introspect.

```bash
docker build -t ibge-mcp .
docker run -i --rm -e KYRODATA_API_KEY=kd_live_... ibge-mcp
```

It implements no tools of its own: `initialize`, `tools/list` and `tools/call`
are forwarded verbatim, so there is no second copy of the catalogue here that
could drift from the server. Zero third-party dependencies, and the key never
goes into the image.

## Notes

- Transport is `streamable-http`. The deprecated HTTP+SSE transport is not served.
- Keys go in the `Authorization` header. A key in a query string is not accepted.

MIT for this repository's contents. The hosted service has its own
[terms](https://kyrodata.com/en-US/terms).
