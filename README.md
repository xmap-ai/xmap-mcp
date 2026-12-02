<p align="center"><img src="assets/icon.svg" width="96" alt="xMap logo"></p>

<h1 align="center">xMap MCP server</h1>

<p align="center">
Location intelligence for AI agents: places nearby, brands, geocoding, land parcels, property listings,
demographics, footfall and road traffic.<br>
<code>https://mcp.xmap.ai/mcp</code> · <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.xmap-ai/xmap">MCP Registry: <code>io.github.xmap-ai/xmap</code></a>
</p>

xMap's MCP server lets Claude, ChatGPT, Cursor, VS Code / Copilot and any other MCP client answer questions
about places and areas from xMap's data instead of guessing or searching the web:

- *"Find cafes within 500 m of Times Square."*
- *"How many Starbucks are there in Austin, and where?"*
- *"Who owns this lot in Travis County, Texas, and what is it assessed at?"*
- *"What is the population and median income around this site?"*
- *"How busy is the area around Shibuya station on weekends?"*

It is a hosted, remote server (Streamable HTTP). There is nothing to install or run, so this repository holds
its documentation, not the server's source code.

## Connect

You need an xMap account. The free plan is enough to try it: [platform.xmap.ai](https://platform.xmap.ai).
Step-by-step guides and one-click install links for each app are at **[platform.xmap.ai/mcp](https://platform.xmap.ai/mcp)**.

First create an API key at [platform.xmap.ai/keys](https://platform.xmap.ai/keys). Every call uses your
account's key and plan, also when an app signs in for you.

### claude.ai and ChatGPT (sign in, no key to paste)

Add a custom connector with the URL `https://mcp.xmap.ai/mcp` and no key. The app opens xMap to sign in, and
you're connected.

### Claude Code

```bash
claude mcp add --transport http xmap https://mcp.xmap.ai/mcp
# or with your API key:
claude mcp add --transport http xmap https://mcp.xmap.ai/mcp --header "Authorization: Bearer $XMAP_API_KEY"
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` (VS Code asks for the key once and stores it securely):

```json
{
  "inputs": [
    { "type": "promptString", "id": "xmap-key", "description": "xMap API key", "password": true }
  ],
  "servers": {
    "xmap": {
      "type": "http",
      "url": "https://mcp.xmap.ai/mcp",
      "headers": { "Authorization": "Bearer ${input:xmap-key}" }
    }
  }
}
```

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "xmap": {
      "url": "https://mcp.xmap.ai/mcp",
      "headers": { "Authorization": "Bearer <your xMap API key>" }
    }
  }
}
```

### Any other client

Streamable HTTP at `https://mcp.xmap.ai/mcp`. Authenticate with either:

- An API key: `Authorization: Bearer <key>` or `x-api-key: <key>`. This works in every client.
- OAuth 2.1 (MCP authorization spec): an unauthenticated request gets `401` with `WWW-Authenticate` pointing at
  `https://mcp.xmap.ai/.well-known/oauth-protected-resource`. Sign-in is currently enabled for claude.ai, ChatGPT
  and local (localhost) clients; for other apps, use an API key.

## Tools

All tools are read-only.

| Tool | What it does |
|---|---|
| `find_location` | Geocode a place name or address to coordinates |
| `find_places_nearby` | Places near a point or a named place, by category (cafes, hospitals, …), nearest first |
| `list_brand_categories` | Brand categories (coffee, fast food, grocery, …) |
| `find_brands` | Find brands by name or category |
| `find_brand_locations` | Locations of a brand in an area |
| `find_closed_places` | Places that closed recently in an area |
| `get_parcel_at_point` | The land parcel at a point: owner, assessed value, use |
| `find_parcel_by_address` | Land parcels by address |
| `search_land_parcels` | Search parcels in an area by owner, value, size or use |
| `search_property_listings` | Properties for sale or rent |
| `list_property_changes` | New owners, sales and value changes in an area |
| `get_parcel_history` | A parcel's change history |
| `get_demographics` | Population, income and more for an area |
| `get_footfall` | How busy an area is: footfall per day, busiest hours and days |
| `get_origin_destination_trips` | Where visitors to an area come from |
| `get_road_traffic` | Road traffic around a place |
| `check_data_coverage` | Which countries and dates the footfall and traffic data cover (free) |
| `get_xmap_account` | Your plan and remaining quota (free) |

Coverage differs by dataset and country. For footfall and traffic, ask the agent to run `check_data_coverage` first.

## Pricing and limits

Each tool call counts against your xMap plan, exactly like the same call to the
[xMap REST API](https://platform.xmap.ai). The free Developer plan includes 1,000 credits, no card needed; see [pricing](https://xmap.ai/pricing).
When a quota runs out, the tool says which product and when it resets.

## Privacy and security

- The server holds no data of yours. Each call is made with your own API key, so your plan, quotas and usage page
  apply as they do for the REST API.
- Footfall is aggregated. Origin-destination trips are pseudonymous: no names or contact details, and device
  identifiers are replaced with pseudonymous IDs.
- Revoke an app's access at any time under Connected apps on [platform.xmap.ai](https://platform.xmap.ai).

## Support

Open an issue in this repository, or contact us through [xmap.ai](https://xmap.ai).

## License

The documentation and examples in this repository are under the [MIT License](LICENSE). The xMap service and its data
are covered by xMap's terms of service.
