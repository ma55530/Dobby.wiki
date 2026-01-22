This is a comprehensive explanation of our Supabase PostgreSQL database. 

# ER Model
![er-model-png](https://raw.githubusercontent.com/ma55530/Dobby/main/assets/er-model.png)

### Profiles table
Stores user profile information linked to auth.users. Includes personal details (username, email, name, age, avatar, bio), theme preference, and timestamps. Automatically updated when modified.

### Movies table
Caches minimal movie data from TMDB (ID, title, genres, poster, release date, rating). Used for quick reference and local storage of movie info.

### Shows table
Caches minimal TV show data from TMDB (ID, title, genres, poster, first air date, rating). Used similarly to movies for local show references.

### Movie Ratings table
Stores user-submitted ratings and optional reviews for movies. Each user can rate a movie only once. Includes timestamps and updates automatically on edit.

### Show Ratings table
Stores user-submitted ratings and optional reviews for shows. Each user can rate a show only once. Includes timestamps and auto-updates on edit.

### Watchlists table
Holds collections of movies/shows created by users. Each watchlist has a name, visibility level (public, private, followers), and creation timestamp. Users can have multiple watchlists.

### Watchlist Items table
Connects movies or shows to a specific watchlist. Each item represents either a movie or a show (never both). Ensures users can only modify items in their own watchlists.

### Follows table
Defines the social graph — tracks which users follow others. Prevents self-following and cascades deletions. Used to manage access to “followers-only” watchlists.

### Movie Embeddings table
Holds vector embeddings (64-dim) representing movie features for AI similarity or recommendation tasks.

### Show Embeddings table
Holds vector embeddings (64-dim) representing show features for recommendations.

### User Embeddings table
Stores vector embeddings for users, used to match user preferences with movies/shows in recommendations.

### Movie Recommendations table
Stores movie recommendations generated for each user. Includes timestamps and updates automatically on edit.

### Show Recommendations table
Stores show recommendations for each user, with timestamps and auto-update on changes.

### Messages table
Stores messages sent in conversations. Includes sender, content, timestamps, and read status. Supports optional metadata and message types.

### Conversations table
Holds conversation metadata for chat. Can be a group or direct conversation and stores creation/update timestamps.

### Conversation Participants table
Links users to conversations, defining who is in each chat. Tracks when users joined the conversation.

### Comments table
Stores user comments on posts. Supports parent-child relationships for replies and tracks creation timestamps and reply counts.

### Posts table
Stores posts created by users. Includes title, content, and counters for likes, dislikes, and comments.

### Notifications table
Tracks notifications for users, including type, actor, target resource, content, read status, and timestamps.

### Reactions table
Stores user reactions to posts. Tracks type of reaction and prevents multiple reactions per user per post.

### Rating table
Stores general ratings for movies and shows. Includes user ID, content ID, rating value, and timestamps.


### Functions & Triggers

update_updated_at_column() → Automatically updates updated_at timestamp on row changes.

handle_new_user() → Creates default profile and starter watchlists (“Recently Searched”, “Favourites”) when a new user is registered.

get_top_movies_for_user() / get_top_shows_for_user() → Return top recommended items for a user using vector similarity (<#> operator).

### Row Level Security (RLS) & Policies

RLS is enabled for all sensitive tables (profiles, watchlists, watchlist_items, ratings, follows).
Policies enforce that:

Users can only modify or delete their own data.

Public and followers-only content is shared according to visibility.

All profiles are viewable but only self-editable.