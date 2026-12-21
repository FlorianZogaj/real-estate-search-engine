# Conversational search for Swiss homes

We built this search engine for the [robinreal.ai](https://robinreal.ai/) challenge at **Datathon 2026**, hosted by the [Analytics Club at ETH Zürich](https://www.analytics-club.org/).

Renters can describe a home in English or German, then refine their search without repeating earlier requirements. The system filters listings by rent, distance and other constraints, then ranks the matches using descriptions, photos and nearby amenities.

[Watch the demo](demo_video.mp4) or [view the slides](Presentation.pdf).

> **“Bright apartment within 1.5 km of ETH Zürich.”**
>
> **“Now only show me results under CHF 2,000.”**

The first search shows 20 listings. Adding the rent ceiling leaves nine, all within the original search radius. The top result costs CHF 1,890 a month. Its explanation points to the floor-to-ceiling windows, one reason it ranked highly for natural light.

[![Search results showing the updated CHF 2,000 limit, ranked property cards and a 1.5 km search radius around ETH Zürich](docs/robin-search.png)](demo_video.mp4)

## How the search works

```mermaid
flowchart LR
    Q[Query + history] --> P[Claude Sonnet]
    P -->|Requirements| D[SQLite filters]
    D --> R[Hybrid ranking]
    P -->|Preferences| R
    I[Captions + image vectors] --> R
    R --> L[Claude reranking]
    L --> UI[Cards + map]
```

1. **Interpret the request.** Claude extracts requirements and preferences in a single call. The parser treats “must have a balcony” as a filter and “ideally with a balcony” as a ranking preference. The FastAPI server remembers up to eight turns per conversation.
2. **Find eligible listings.** SQLite filters handle price, rooms, location and amenities. The geocoder converts landmarks to coordinates. “Within 1.5 km” sets a distance limit. “Near ETH” favors closer listings using straight-line distance.
3. **Rank by preference.** For a request like “bright,” the system adds German search terms such as *hell* and *lichtdurchflutet*. BM25 scores matches in listing titles, descriptions and photo captions. Jina CLIP v2 also compares the query directly with photo embeddings. A photo of a sunlit room can help a listing rank even when the description says nothing about light.
4. **Explain the shortlist.** When at least three candidates remain, the system can ask Claude Sonnet 4.6 to rerank up to 30 homes and explain each match. The web app requests 20 candidates per search and plots listings with coordinates as numbered pins on a Leaflet map.

<details>
<summary>How the first-pass score changes with available data</summary>

The ranking function uses four weight combinations. Text combines the listing copy (80%) and generated captions (20%). Nearby amenities include public transport, schools and shops. When affordability matters, the ranker compares price per square metre with the median among candidates.

| Available signals | Text | Features | Amenities | Soft attributes | Landmark | Photos |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base | 35% | 25% | 20% | 20% | — | — |
| Landmark | 24.5% | 17.5% | 14% | 14% | 30% | — |
| Photo embeddings | 28% | 20% | 16% | 16% | — | 20% |
| Both | 22% | 15% | 12% | 11% | 25% | 15% |

The search service applies the result limit before ranking. On broad searches, a strong match outside the retrieved page can be missed. The API exposes the first-pass components in `score_breakdown`. Claude can change the final order.

</details>

## Data availability

The organizers provided temporary access to Swiss property listings and photos through AWS. The event dataset, generated captions and image embeddings are unavailable in this repository. Running conversational search requires compatible listings and access to the Claude API.
