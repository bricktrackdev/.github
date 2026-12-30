<p align="center">
  <a href="https://www.bricktrack.dev?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=org-profile"><img src="https://raw.githubusercontent.com/bricktrackdev/.github/main/profile/banner.png" alt="BrickTrack – LEGO Price Tracker API prices, history and alerts" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-bricktrack.dev-111827)](https://www.bricktrack.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.bricktrack.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.bricktrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile)

</p>

**BrickTrack** tracks **LEGO set prices**: add a set number (like `75192`) or a LEGO link to your watchlist, BrickTrack checks it on schedule, keeps every check as price history and emails you when the price drops, reaches your target or the set is back in stock. Everything in the app is available through a REST API, an MCP server and a Chrome extension.

### Why BrickTrack?

- **A watchlist that runs on its own** — each LEGO set is checked on schedule, from every 5 minutes to every 24 hours depending on the plan.
- **Price history for any set number** — read every price BrickTrack has seen, free and without tracking the set.
- **Alerts by email** — price drops, target prices and sets back in stock.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a set checked daily) and failed checks are refunded. Free for 50 products.
- **Use it your way** — the same API key works with the REST API, the MCP server and the Chrome extension.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.bricktrack.dev/api/v1/history \
  -H "Authorization: Bearer $BRICKTRACK_API_KEY" \
  --data-urlencode "set_number=75192"
```

### Official SDKs

Use BrickTrack from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@bricktrack/sdk`](https://www.npmjs.com/package/@bricktrack/sdk) | `npm install @bricktrack/sdk` |
| Python | [`bricktrack`](https://pypi.org/project/bricktrack/) | `pip install bricktrack` |
| Go | [`bricktrack-go`](https://pkg.go.dev/github.com/bricktrackdev/bricktrack-go) | `go get github.com/bricktrackdev/bricktrack-go` |
| .NET | [`BrickTrack`](https://www.nuget.org/packages/BrickTrack) | `dotnet add package BrickTrack` |
| Ruby | [`bricktrack`](https://rubygems.org/gems/bricktrack) | `gem install bricktrack` |
| PHP | [`bricktrack/sdk`](https://packagist.org/packages/bricktrack/sdk) | `composer require bricktrack/sdk` |
| Java | [`bricktrack-java`](https://github.com/bricktrackdev/bricktrack-java) | build from source, see its README |
| CLI | [`@bricktrack/cli`](https://www.npmjs.com/package/@bricktrack/cli) | `npm install -g @bricktrack/cli` |
| MCP server | [`@bricktrack/mcp`](https://www.npmjs.com/package/@bricktrack/mcp) | `npx -y @bricktrack/mcp` |

### Repositories

- [**LEGO Price Alerts API**](https://github.com/bricktrackdev/lego-price-alerts-api) — Get an email when a LEGO set price drops or reaches your target
- [**LEGO Price History API**](https://github.com/bricktrackdev/lego-price-history-api) — Every price BrickTrack read for a LEGO set, with lowest, highest and average
- [**LEGO Price Tracker API**](https://github.com/bricktrackdev/lego-price-tracker-api) — A watchlist of LEGO sets, checked on schedule
- [**LEGO Set Search API**](https://github.com/bricktrackdev/lego-set-search-api) — Find the set number of any LEGO set by name or theme

### Tools

[MCP server](https://www.bricktrack.dev/api/mcp) · [Claude plugin](https://github.com/bricktrackdev/bricktrack-plugin) · [API docs](https://www.bricktrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · [OpenAPI](https://www.bricktrack.dev/openapi.json)

---

📚 [API reference](https://www.bricktrack.dev/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🔑 [Get your API key](https://www.bricktrack.dev/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🌐 [www.bricktrack.dev](https://www.bricktrack.dev?utm_source=github&utm_medium=referral&utm_campaign=org-profile)
