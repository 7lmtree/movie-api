# Movie API

A hosted HTTP API for **movies**, **TV series**, and **live sports**.

Use it for catalog metadata (search, trending, title details) and resolved playback sources (multi-quality MP4, subtitles, downloads). Responses are JSON and CORS-enabled.

This repository is an overview. The live API, full reference, and API keys are on the official EmnexMovies developer portal.

## Official API

| | |
| --- | --- |
| Developer portal & docs | [https://developers.emnexmovies.cc](https://developers.emnexmovies.cc) |
| API reference | [https://developers.emnexmovies.cc/docs](https://developers.emnexmovies.cc/docs) |
| Base URL | `https://api.emnexmovies.cc` |

**Start here → [developers.emnexmovies.cc](https://developers.emnexmovies.cc)**

Get a key on the portal, then send it as `x-api-key` (recommended) or `api_key`.

## Quickstart

```bash
# Trending
curl "https://api.emnexmovies.cc/api/trending" \
  -H "x-api-key: YOUR_API_KEY"

# Search
curl "https://api.emnexmovies.cc/api/search/stranger%20things" \
  -H "x-api-key: YOUR_API_KEY"

# Title detail
curl "https://api.emnexmovies.cc/api/movie/{id}" \
  -H "x-api-key: YOUR_API_KEY"

# Playable sources (TV: add season & episode)
curl "https://api.emnexmovies.cc/api/sources/{id}?season=1&episode=1" \
  -H "x-api-key: YOUR_API_KEY"
```

IDs are `subjectId` strings returned by discover and search.

## What the API covers

- **Discover** — homepage rows, trending, rankings, genre/country filters
- **Titles** — detail, seasons, dubs, recommendations
- **Search** — movies, TV, and sports by title
- **Sources** — multi-quality MP4 stream and download URLs
- **Subtitles** — ready-to-use VTT tracks
- **Live sports** — matches, scores, leagues, HLS streams, replays, highlights

## Main endpoints

Base: `https://api.emnexmovies.cc`

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/homepage` | Curated homepage rows |
| GET | `/api/trending?perPage=` | Trending titles |
| GET | `/api/ranking-list` | Top-ranked titles |
| GET / POST | `/api/filter` | Browse by genre, country, channel, page |
| GET | `/api/movie/{id}` | Full title detail |
| GET | `/api/recommendations/{id}` | Related titles |
| GET | `/api/search/{query}?page=` | Search the catalog |
| GET | `/api/sources/{id}?season=&episode=` | MP4 sources and captions |
| GET | `/api/subtitles/{id}?season=&episode=` | Subtitle tracks |
| GET | `/api/sports/types` | Supported sports |
| GET | `/api/sports/matches?sport=&page=` | Live / upcoming / ended matches |
| GET | `/api/sports/match/{id}?sport=` | Match streams and highlights |
| GET | `/api/sports/leagues?sport=` | Leagues for a sport |

For the complete field list, errors, quotas, and changelog, use the official docs:

**[https://developers.emnexmovies.cc/docs](https://developers.emnexmovies.cc/docs)**

## Errors

| Status | Meaning |
| --- | --- |
| `401` | Missing or invalid API key |
| `403` | Key disabled or expired |
| `404` | Unknown endpoint or resource |
| `429` | Rate limited or monthly quota exceeded |
| `502` | Upstream temporarily unavailable |

## Next step

1. Open [https://developers.emnexmovies.cc](https://developers.emnexmovies.cc)
2. Create an API key
3. Follow [https://developers.emnexmovies.cc/docs](https://developers.emnexmovies.cc/docs)

Support: [support@emnexmovies.cc](mailto:support@emnexmovies.cc)
