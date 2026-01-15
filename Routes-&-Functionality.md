# Frontend Routes

| Route | Description | Key Features |
|-------|-------------|--------------|
| `/` | **Landing Page** | Public page rerouting depending on if the user is authorized |
| `/auth/login` | **Login** | User login page |
| `/auth/sign-up` | **Sign Up** | User registration page |
| `/home` | **Home Feed** | Authenticated user home; displays feed, "create review", etc. |
| `/movies` | **Movies Browser** | Browse movies with search and filters |
| `/movies/[id]` | **Movie Details** | Detailed view of a specific movie |
| `/movies/forYou` | **Recommended Movies** | Personalized movie recommendations |
| `/shows` | **TV Shows Browser** | Browse TV shows with search and filters |
| `/shows/[id]` | **Show Details** | Detailed view of a specific TV show |
| `/shows/forYou` | **Recommended Shows** | Personalized show recommendations |
| `/profile` | **My Profile** | Current user's profile, ratings, and stats |
| `/users/[id]` | **User Profile** | View other users' profiles and ratings |
| `/watchlist` | **My Watchlist** | Manage personal watchlist(s) |
| `/messages` | **Messaging** | Chat interface for conversations |

---

# API Reference

## Content & Discovery

| API Route | Method | Description |
|-----------|--------|-------------|
| `/api/movies` | GET | Search and list movies (TMDB integration) |
| `/api/shows` | GET | Search and list TV shows |
| `/api/recommendation-engine` | GET/POST | Core logic for generating recommendations |
| `/api/dobbySenseAPI/fold-in` | POST | Recommendation engine "fold-in" operations |
| `/api/dobbySenseAPI/genreLayer` | GET/POST | Genre-based recommendation layering |
| `/api/genres` | GET | List available genres |

## User & Social

| API Route | Method | Description |
|-----------|--------|-------------|
| `/api/user` | GET | Get current authenticated user details |
| `/api/users` | GET | List/Search users |
| `/api/friends` | GET | Manage user friends |
| `/api/follows` | GET | Manage user follows |
| `/api/reviews` | GET, POST | CRUD operations for movie/show reviews |
| `/api/watchlist` | GET, POST, DELETE | Manage items in the watchlist |
| `/api/watchlists` | GET | Retrieve user watchlists (collections) |
| `/api/notifications` | GET | Fetch user notifications |

## Messaging

| API Route | Method | Description |
|-----------|--------|-------------|
| `/api/conversations` | GET | List conversations for the current user |
