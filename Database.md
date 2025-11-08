This is a comprehensive explanation of our Supabase PostgreSQL database. 

# ER Model
![er-model-png](https://raw.githubusercontent.com/ma55530/Dobby/main/assets/er-model.png)

# Users & Profiles
```sql
CREATE TABLE profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    username TEXT UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    age INT CHECK (age >= 0),
    avatar_url TEXT,
    bio TEXT,
    theme TEXT DEFAULT 'light',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```
First table we need is the profiles table that gets it's user id from the Supabase auth table. We track the basic profile info and timestamps. We also track the avatar_url that is going to be stored in the Supabase storage.
updated_at will be a function that tracks the latest update:
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE 'plpgsql';
```
Now we can create a trigger for this function for our profiles table:
```sql
CREATE TRIGGER trigger_update_profiles_updated_at
BEFORE UPDATE ON profiles
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```
so it gets called on every UPDATE

# Movies & Shows Cache
```sql
CREATE TABLE movies (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,
    title TEXT NOT NULL,
    genre TEXT[],
    poster_url TEXT,
    release_date DATE,
    rating_average NUMERIC(3,1),
    last_fetched TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE shows (
    id BIGSERIAL PRIMARY KEY,
    tmdb_id INTEGER UNIQUE NOT NULL,
    title TEXT NOT NULL,
    genre TEXT[],
    poster_url TEXT,
    first_air_date DATE,
    rating_average NUMERIC(3,1),
    last_fetched TIMESTAMPTZ DEFAULT NOW()
);
```
This is a small cache for movies and shows we fetch from the TMDB API so we avoid unnecessary API calls, we just save the basic info about it that we are gonna use for the display.

# Ratings
```sql
CREATE TABLE ratings (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
    movie_id BIGINT REFERENCES movies(id) ON DELETE CASCADE,
    show_id BIGINT REFERENCES shows(id) ON DELETE CASCADE,
    rating INTEGER CHECK (rating >= 1 AND rating <= 10),
    review TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, movie_id, show_id),
    CHECK ((movie_id IS NOT NULL AND show_id IS NULL) OR (movie_id IS NULL AND show_id IS NOT NULL))
);

CREATE TRIGGER trigger_update_ratings_updated_at
BEFORE UPDATE ON ratings
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```
Ratings for movies and shows are saved together with a checker that makes sure exactly one of them is NULL and that each user can rate a movie once. We also save the review comment and some timestamp info. We also create a trigger for updating the rating.

# Watchlists
```sql
CREATE TABLE watchlists (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, name)
);

CREATE TABLE watchlist_items (
    id BIGSERIAL PRIMARY KEY,
    watchlist_id BIGINT REFERENCES watchlists(id) ON DELETE CASCADE,
    movie_id BIGINT REFERENCES movies(id) ON DELETE CASCADE,
    show_id BIGINT REFERENCES shows(id) ON DELETE CASCADE,
    added_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(watchlist_id, movie_id, show_id),
    CHECK ((movie_id IS NOT NULL AND show_id IS NULL) OR (movie_id IS NULL AND show_id IS NOT NULL))
);
```
The user is gonna be able to create multiple watchlists for their porfile, for example: "Must watch!", "Westerns", "90s Classics"... Each playlist can contain a single movie or show once and.

# Social
```sql
CREATE TABLE follows (
    follower_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
    following_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
    followed_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (follower_id, following_id),
    CONSTRAINT no_self_follow CHECK (follower_id <> following_id)
);
```
Social table is very simple, we map the follower id together with following id and we also track the following timestamp. There is a CONSTRAINT that makes sure that the user can't follow themselves.

# Indexes
```sql
CREATE INDEX idx_profiles_username ON profiles(username);
CREATE INDEX idx_movies_title ON movies(title);
CREATE INDEX idx_shows_title ON shows(title);
CREATE INDEX idx_follows_follower ON follows(follower_id);
CREATE INDEX idx_follows_following ON follows(following_id);
```
We made indexing for searches that are going to be frequent to speed up the query speed.

# RLS
```sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE ratings ENABLE ROW LEVEL SECURITY;
ALTER TABLE watchlists ENABLE ROW LEVEL SECURITY;
ALTER TABLE watchlist_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE follows ENABLE ROW LEVEL SECURITY;
```
We need ROW LEVEL SECURITY to have safe client side backend rendering, otherwise our database could be compromised by unwanted and unauthoried parties.
After we created RLS on all tables, we are going to create some policies:
```sql
CREATE POLICY "Users can view all profiles"
ON profiles FOR SELECT USING (true);

CREATE POLICY "Users can update their own profile"
ON profiles FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can insert their own profile"
ON profiles FOR INSERT WITH CHECK (auth.uid() = id);
```