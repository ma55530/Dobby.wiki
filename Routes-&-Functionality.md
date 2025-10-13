## Frontend Routes

| Route | Description | Key Features |
|-------|-------------|--------------|
| `/` | **Landing page / Home** | Visually appealing home page, links to login/register, home feed |
| `/login` | **Login page** | Email/password login (Supabase Auth), link to `/register` |
| `/register` | **Registration page** | Create user account, form validation |
| `/movies` | **Browse all movies** | List all movies, filters by genre/year/rating etc., add to watchlist or rate movies |
| `/movies/[id]` | **Movie details page** | Display movie details (poster, description, trailer, ratings), add to watchlist, rate, recommend similar |
| `/moviesForYou` | **Personalized recommendations** | Display recommended movies for the user (Python recommendation API) |
| `/shows` | **Browse all movies** | List all movies, filters by genre/year/rating, add to watchlist or rate movies |
| `/shows/[id]` | **Movie details page** | Display show details (poster, description, trailer, ratings), add to watchlist, rate, recommend similar |
| `/showsForYou` | **Personalized recommendations** | Display recommended shows for the user (Python recommendation API) |
| `/chat` | **Main chat page** | List of all user conversations, start new conversation, search users |
| `/chat/[conversationId]` | **Conversation page** | Display messages, send new messages in real-time, show participants, timestamps |
| `/user` | **User profile page** | View user info, watchlist, and ratings |
| `/user/settings` | **User settings page** | Change password/email, toggle theme (dark/light), delete account |
| `/about` | **About page** | Project info, team members, etc.|


---

# Full API Reference

## Movies & Shows API

| API Route | Method | Description | Notes |
|-----------|--------|-------------|------|
| `/api/movies` | GET | Fetch all movies | Support filters (genre, year, rating) |
| `/api/movies/[id]` | GET | Fetch movie details by ID | - |
| `/api/movies/[id]/rate` | POST | Rate a movie | Requires user authentication |
| `/api/movies/[id]/watchlist` | POST | Add movie to user watchlist | Auth required |
| | DELETE | Remove movie from watchlist | Auth required |
| `/api/shows` | GET | Fetch all shows| Support filters (genre, year, rating) |
| `/api/shows/[id]` | GET | Fetch show details by ID | - |
| `/api/shows/[id]/rate` | POST | Rate a show | Requires user authentication |
| `/api/shows/[id]/watchlist` | POST | Add show to user watchlist | Auth required |
| | DELETE | Remove show from watchlist | Auth required |


---

## User API

| API Route | Method | Description | Notes |
|-----------|--------|-------------|------|
| `/api/user` | GET | Fetch logged-in user data | Auth required |
| | PATCH | Update user profile (email, password, theme) | Auth required |
| | DELETE | Delete user account | Auth required |
| `/api/user/watchlist` | GET | Fetch user watchlist | Auth required |
| `/api/user/ratings` | GET | Fetch all movie and show ratings by user | Auth required |

---

## Recommendations API

| API Route | Method | Description | Notes |
|-----------|--------|-------------|------|
| `/api/recommendMovies` | GET | Get personalized movie recommendations | Calls Python microservice |
| `/api/recommend/similar/[movieId]` | GET | Get movies similar to a given movie | Useful on movie detail page |
| `/api/recommendShows` | GET | Get personalized shows recommendations | Calls Python microservice |
| `/api/recommend/similar/[showId]` | GET | Get shows similar to a given movie | Useful on show detail page |

---

## Chat API

| API Route | Method | Description | Notes |
|-----------|--------|-------------|------|
| `/api/chat` | GET | Fetch all conversations for the logged-in user | Auth required |
| | POST | Create a new conversation | Provide list of participants |
| `/api/chat/[conversationId]` | GET | Fetch all messages in a conversation | Auth required |
| | POST | Send a new message | Supports text, emoji, attachments |
| `/api/chat/notifications` | GET | Fetch unread message count | Can be polled or use Realtime updates |


