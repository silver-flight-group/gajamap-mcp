# Gaja Map (가자맵) MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-silver-flight-group-gajamap-mcp-60cf9abd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-silver-flight-group-gajamap-mcp-60cf9abd)

Korean places, addresses, and transit directions for AI assistants, as a hosted MCP server and plain HTTP API.
Built only from open public data whose licenses allow commercial and AI use, with the source and date on every answer.

- MCP endpoint: `https://api.gajamap.com/mcp` (Streamable HTTP, stateless; protocol 2026-07-28, 2025-11-25,
  2025-06-18, and 2025-03-26)
- Docs: [api.gajamap.com/llms.txt](https://api.gajamap.com/llms.txt), [OpenAPI 3.1](https://api.gajamap.com/openapi.json)
- Works without a key (100 calls a day per IP). A free key raises that to 300 a day; keys, pricing, and coverage: **[gajamap.com/developers](https://gajamap.com/developers/)**
- Official MCP Registry: `com.gajamap/korea`

This repository holds only the listing files (this README and `server.json`). The server is hosted; there is no code
to run here.

## Tools (all read-only)

| Tool | What it does |
|---|---|
| `search_places` | Places by name or kind near a station, landmark, or address, in Korean or English ("강남역 근처 지금 여는 약국") |
| `get_place` | Road and lot address, building and floor, phone, hours when known, source details |
| `nearby` | What is around a point: address, nearest stations, landmarks, counts by kind |
| `directions` | Nationwide transit (subway, bus, KTX, intercity buses), walking, and driving, with lines, transfers, and clock times |
| `geocode` | Korean address to coordinates, with the places registered there |
| `reverse_geocode` | Coordinates to the nearest road and lot address, area, and station |
| `map_link` | A shareable gajamap.com link for a place, point, or route, plus an OpenStreetMap link |

## Connect

MCP clients (Claude, Cursor, and others):

```json
{
  "mcpServers": {
    "gajamap": {
      "type": "http",
      "url": "https://api.gajamap.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Claude Code:

```sh
claude mcp add --transport http gajamap https://api.gajamap.com/mcp \
  --header "Authorization: Bearer $GAJAMAP_KEY"
```

Plain HTTP:

```sh
curl -sG https://api.gajamap.com/v1/tools/search_places \
  -H "Authorization: Bearer $GAJAMAP_KEY" \
  --data-urlencode "query=약국" --data-urlencode "near=강남역" \
  --data-urlencode "open_now=true" --data-urlencode "limit=2"
```

## Why an AI may use these answers

Kakao staff wrote on 2026-12-08 that Kakao Local API responses may not be passed to an external LLM
([DevTalk 153340](https://devtalk.kakao.com/t/153340)), and NAVER's Search API terms ban putting its data into AI.
Google Maps has no walking or driving directions in Korea. Gaja Map uses none of those. Its sources, with the date we
checked each license:

| What | Source | License (checked) |
|---|---|---|
| Businesses | 소상공인시장진흥공단 상가(상권)정보; 행정안전부 LOCALDATA permits | data.go.kr "이용허락범위 제한 없음", no restriction (2026-12-11) |
| Clinics and pharmacies | 건강보험심사평가원 (HIRA); hours from 국립중앙의료원 | KOGL type 1, attribution (2026-12-11) |
| Addresses and buildings | 행정안전부 도로명주소 건물DB | No restriction (2026-12-11) |
| Sights, roads, station exits | OpenStreetMap; Wikidata | ODbL; CC0 |
| Station elevators and transfers | 서울교통공사, 국가철도공단, 국토교통부, and city operators | No restriction (2026-12-11 to 12-12) |
| Transit timetable | 한국교통연구원 국가교통DB (KTDB) GTFS, base year 2025 | Free with attribution; commercial and AI use not yet confirmed in writing by KTDB |

Keep the source line sent with each answer. If you store and redistribute OpenStreetMap-derived data as a database,
ODbL share-alike applies. This is a summary of public license terms, not legal advice.

## What it does not know

Opening hours exist mainly for clinics, pharmacies, public facilities, and places mapped in OpenStreetMap. There are
no ratings, reviews, menus, or fares, and transit times in the tools are scheduled, not live. The tools say so in
`notes` instead of guessing. Query text is not stored.

## Contact

Silver Flight Group, LLC · brian@silverflightgroup.com · [Privacy](https://gajamap.com/privacy) ·
[Terms](https://gajamap.com/terms)

The files in this repository are MIT licensed. The data and the hosted service are covered by the terms above.
