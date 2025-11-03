<h1>For You — Recommendations</h1><br>
Two new database RPCs were added to power personalized recommendations:

- **`get_top_movies_for_user`**  
- **`get_top_shows_for_user`**

These return **top-N movie/show TMDB IDs** based on **nearest-neighbor search** over stored **vector embeddings**.  
The server calls these RPCs and assembles the results for the client.

<h2>Files & Structure</h2>

| Component | Path / Table | Description |
|------------|---------------|--------------|
| **Database** | `database_pg.sql` | Schema definitions and RPCs |
| **Tables** | `movie_embeddings`, `show_embeddings`, `user_embeddings` | Each contain `vector embeddings` |
| **RPCs** | `get_top_movies_for_user(p_user_id UUID, p_limit INT)`<br>`get_top_shows_for_user(p_user_id UUID, p_limit INT)` | Return top-N nearest items |
| **API Routes** | `app/api/movies/forYou/route.ts`<br>`app/api/shows/forYou/route.ts` | Call RPCs and fetch metadata |
| **Trainer / Exporter** | `Trainer/export/matrixFactorization.py` | Generates and uploads embeddings |

<h2>How It Works (High Level)</h2>

1. **Trainer stage**  
   - Creates user and item embeddings using matrix factorization.  
   - Uploads embeddings to Postgres tables (`user_embeddings`, `movie_embeddings`, `show_embeddings`).

2. **Database stage**  
   - RPC compares user’s embedding to all item embeddings using the **PostgreSQL vector extension**.  
   - Orders results by similarity (`<#>` distance operator).  
   - Returns the top-N item TMDB IDs.

3. **Server stage**  
   - Authenticates user (Supabase session).  
   - Calls the appropriate RPC.  
   - Fetches full metadata for each returned ID via internal endpoints:  
     - `/api/movies/:id`  
     - `/api/shows/:id`  
   - Optional ?limit= (default 20, capped at 100 in routes).
   - Aggregates and returns final result to the client.

<h2>Key Details</h2>

- **Similarity metric:**  
  Uses PostgreSQL `vector` extension and the `<#>` distance operator (smaller = more similar).

- **RPC Signatures:**
  ```sql
  get_top_movies_for_user(p_user_id UUID, p_limit INT)
    RETURNS TABLE(movie_id BIGINT);

  get_top_shows_for_user(p_user_id UUID, p_limit INT)
    RETURNS TABLE(show_id BIGINT);
