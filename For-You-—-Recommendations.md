# For You — Recommendations: Pipeline, Performance & Caching

DobbySense's "For You" recommendations are powered by a multi-stage pipeline designed for both accuracy and user experience. This document explains the full flow, why fetching can be slow, and how caching ensures fast responses for most users.

---

## Pipeline Overview

The recommendation process consists of three main stages:

1. **Embedding-based Candidate Selection**
   - The system retrieves top candidate movies and shows for the user using vector search in a shared embedding space.
   - This is done via database RPCs: `get_top_movies_for_user` and `get_top_shows_for_user`.

2. **FBS (Filter, Better-Similar) Post-Processing**
   - Each candidate is checked for quality using heuristics (e.g., minimum rating, year).
   - "Bad" items are either removed or replaced with better, similar alternatives fetched from TMDB.
   - This ensures the list is not only mathematically relevant but also meets quality standards.

3. **Fuzzy Logic Scoring and Ranking**
   - Remaining candidates are scored and ranked using fuzzy logic, which considers genre match, popularity, and user preferences.
   - This is especially important for new users (cold start), where genre preferences and popularity are weighted more heavily.

**Summary Flow:**
```
Embeddings (vector search)
   ↓
FBS (Filter, Better-Similar)
   ↓
Fuzzy Logic Scoring & Ranking
```

---

## Why Fetching Can Be Slow

- The pipeline involves multiple steps: vector search, FBS post-processing, fuzzy logic ranking, and fetching full metadata for each candidate.
- For new or cold-start users, the system cannot rely on cached results and must compute everything from scratch.
- Each step may involve database queries, external API calls (e.g., TMDB for similar items), and complex scoring logic.
- As a result, generating a fresh recommendation list can take several seconds.

---

## Caching Mechanism

To ensure a fast user experience, DobbySense uses a robust caching strategy:

- **Cache Tables:**
  - Recommendations are stored in the `movie_recommendations` and `show_recommendations` tables, keyed by user ID.
- **Cache Freshness:**
  - When a user requests recommendations (e.g., opens the "For You" page), the server first checks if there are fresh recommendations (less than 24 hours old) in the cache table.
- **Cache Miss:**
  - If no fresh cache is found, the server triggers the full recommendation pipeline, saves the new results to the cache, and returns them to the client.
- **User Experience:**
  - Most users receive instant responses from cache. Only the first request after cache expiry incurs the full computation cost.

---

## Key Details

- **Similarity metric:**
  - Uses PostgreSQL `vector` extension and the `<#>` distance operator (smaller = more similar).
- **RPC Signatures:**
  ```sql
  get_top_movies_for_user(p_user_id UUID, p_limit INT)
    RETURNS TABLE(movie_id BIGINT);

  get_top_shows_for_user(p_user_id UUID, p_limit INT)
    RETURNS TABLE(show_id BIGINT);
  ```
- **API Routes:**
  - `app/api/movies/forYou/route.ts`
  - `app/api/shows/forYou/route.ts`
- **Trainer / Exporter:**
  - `Trainer/export/matrixFactorization.py` generates and uploads embeddings.

---

## Summary

- The "For You" recommendations pipeline is accurate but computationally intensive.
- Caching ensures most users get fast results, while only cache misses trigger the full pipeline.
- The system balances mathematical relevance, quality, and user experience through its three-stage process.
