# System Architecture and Design – Dobby

## 1. System Architecture

### Architecture Overview

**Architecture Style:**  
The *Dobby* system is based on a **microservices architecture** combined with a **client–server model**.  
The frontend (Next.js) acts as the client that communicates with backend services (FastAPI and Supabase) via REST APIs.  
This architecture enables **high modularity, scalability, and independent maintenance** of subsystems.

The choice of a microservices style is guided by the principles of:
- **Loose coupling** between components,  
- **High cohesion** within services,  
- **Independent scalability**, and  
- **Ease of future extensions and maintenance**.

---

### Subsystems

| Subsystem | Responsibility |
|------------|----------------|
| **Next.js Frontend** | Client-side web application built using Next.js (React) with Tailwind CSS and shadcn/ui components. Displays the user interface and communicates with backend services through REST API calls. |
| **FastAPI Microservice (DobbySense)** | Python service responsible for processing user data and generating personalized recommendations using collaborative and content-based filtering algorithms. |
| **Supabase Backend** | PostgreSQL database and authentication service. Manages user accounts, preferences, watchlists, messages, and reviews. |
| **TMDB API (external service)** | Provides movie and TV show metadata (title, genre, synopsis, image, rating). |

---

### Deployment Platform Mapping

The application is deployed in a **cloud environment**:
- The frontend (Next.js) is hosted on **Vercel**.  
- The FastAPI microservice runs on **Render** or **Railway**.  
- **Supabase** provides authentication, PostgreSQL storage, and API endpoints.

This “serverless” and cloud-native approach ensures **automatic scaling**, **high availability**, and **minimal maintenance overhead**.

---

### Data Storage

The system uses a **relational PostgreSQL database** (via Supabase).  
Data is organized in normalized tables storing:
- User profiles and preferences,  
- Viewing history and ratings,  
- Messages and peer recommendations,  
- Movie and TV show metadata.

Image assets (user avatars, posters) are stored in **Supabase Storage** (object storage).

---

### Network Protocols

Communication between components is established through:
- **HTTPS** – secure client-server communication,  
- **REST API** – data exchange between Next.js frontend and FastAPI services,  
- **WebSocket (planned)** – for future real-time messaging and notifications.

---

### Global Control Flow

1. The user authenticates via **Supabase OAuth 2.0**.  
2. The frontend retrieves user data and preferences.  
3. When recommendations are requested, the frontend sends a request to the **DobbySense microservice** via REST API.  
4. FastAPI processes the request, analyzes history and preferences, and returns personalized recommendations.  
5. The frontend displays results to the user.  
6. Interaction data (favorites, ratings, messages) are persisted in Supabase.

---

### Hardware and Software Requirements

| Component | Requirements |
|------------|--------------|
| **Server** | Cloud environment (Vercel / Render) with Node.js 18+ and Python 3.11+ |
| **Frontend** | Modern web browsers (Chrome, Firefox, Safari, Edge); responsive on desktop and mobile devices |
| **Database** | PostgreSQL 14+ (Supabase) |
| **RAM/CPU** | Minimum 2 GB RAM and 2 vCPUs for the development environment |
| **Local Development OS** | Windows, macOS, or Linux with Docker support |

---

## 2. Rationale for Architectural Choices

The chosen **microservices architecture** provides:
- **Scalability** – each service (frontend, API, recommendations) can scale independently,  
- **Fault tolerance** – a failure in one service (e.g., recommendations) does not crash the entire system,  
- **Development flexibility** – frontend and backend can use different technologies (JavaScript + Python),  
- **Seamless integration** – easy connection with external APIs such as TMDB.

**Alternative considered:**  
A **monolithic architecture** was evaluated but rejected due to limited scalability and maintenance complexity.  
Microservices allow easier expansion in the future with parallel development and easier maintenance.

**Design principles applied:**
- **High cohesion** – each service has a focused, well-defined role.  
- **Loose coupling** – communication occurs via REST APIs without direct dependencies.  
- **Security** – Supabase OAuth ensures safe authentication and authorization.  
- **Flexibility and extensibility** – new microservices and APIs can be added with minimal system impact.

---

## 3. High-Level System Organization

### Client–Server Model

Dobby follows a **client–server architecture**:
- **Client (Next.js)** → sends HTTP requests to FastAPI and Supabase backends.  
- **Servers** → process requests, fetch data, and return JSON responses.

### Database

The system uses a **PostgreSQL** relational database provided by Supabase.  
It stores normalized and relational data including users, messages, ratings, watchlists, and viewing history.

### File System

User profile images and media posters are stored in **Supabase Storage** (object storage service).

### Graphical User Interface

The web UI is developed using **Next.js**, **Tailwind CSS**, and **shadcn/ui**.  
It is **fully responsive**, supports both dark and light themes, and provides intuitive navigation for browsing, reviewing, and viewing recommendations.

---

## 4. Application Organization

### Frontend and Backend Layers

| Layer | Description |
|--------|--------------|
| **Frontend (Next.js)** | Organized into *pages*, *components*, *services*, and *context* layers. Responsible for UI rendering, input validation, and API communication. |
| **Backend (FastAPI + Supabase)** | FastAPI handles recommendation logic and exposes REST endpoints. Supabase manages authentication, data storage, and user management. |

---

### MVC Architecture (within the microservice)

Within the FastAPI microservice, the **Model–View–Controller (MVC)** pattern is applied:
- **Model:** SQLAlchemy models for database tables (User, Movie, Rating, Watchlist).  
- **Controller:** FastAPI routes (`/recommend`, `/user`, `/favorites`).  
- **View:** JSON responses sent to the frontend.

---

### High-Level Architecture Diagram 

![dobby architecture](https://github.com/user-attachments/assets/4b99e438-a576-4ca5-93a9-2eec58211e74)



# Database

This project uses **Supabase PostgreSQL** as the main database solution.  
Supabase provides authentication, row-level security, and a hosted PostgreSQL instance, which perfectly integrates with the Next.js frontend and FastAPI microservice.  
The database is normalized and designed to support user management, movie and show data caching, ratings, watchlists, and social interactions.

---

## ER Model

The entity–relationship model defines seven main entities: `profiles`, `movies`, `shows`, `ratings`, `watchlists`, `watchlist_items`, and `follows`.

**ER Diagram:**  
*(Insert your ER diagram image here)*

---

## Table Descriptions

### **profiles**
| Attribute    | Data Type                           | Description                              |
|--------------|------------------------------------|------------------------------------------|
| id           | UUID (PK, FK → auth.users.id)      | Unique identifier referencing Supabase Auth user |
| username     | TEXT                               | Unique username of the user              |
| email        | TEXT                               | User’s email address                     |
| age          | INT                                | User’s age (must be ≥ 0)                |
| avatar_url   | TEXT                               | URL to user’s avatar stored in Supabase Storage |
| bio          | TEXT                               | Short user biography                     |
| theme        | TEXT                               | UI theme preference (“light” or “dark”) |
| created_at   | TIMESTAMPTZ                        | Timestamp when profile was created       |
| updated_at   | TIMESTAMPTZ                        | Timestamp when profile was last updated  |

---

### **movies**
| Attribute        | Data Type           | Description                       |
|-----------------|-------------------|-----------------------------------|
| id              | BIGSERIAL (PK)     | Unique identifier for the movie   |
| tmdb_id         | INTEGER (UNIQUE)   | TMDB movie identifier             |
| title           | TEXT               | Movie title                       |
| genre           | TEXT[]             | List of genres                    |
| poster_url      | TEXT               | URL to movie poster               |
| release_date    | DATE               | Movie release date                |
| rating_average  | NUMERIC(3,1)       | Average rating                    |
| last_fetched    | TIMESTAMPTZ        | Timestamp of last TMDB fetch      |

---

### **shows**
| Attribute        | Data Type           | Description                       |
|-----------------|-------------------|-----------------------------------|
| id              | BIGSERIAL (PK)     | Unique identifier for the show    |
| tmdb_id         | INTEGER (UNIQUE)   | TMDB show identifier              |
| title           | TEXT               | Show title                        |
| genre           | TEXT[]             | List of genres                    |
| poster_url      | TEXT               | URL to show poster                |
| first_air_date  | DATE               | First air date                    |
| rating_average  | NUMERIC(3,1)       | Average rating                    |
| last_fetched    | TIMESTAMPTZ        | Timestamp of last TMDB fetch      |

---

### **ratings**
| Attribute    | Data Type                 | Description                                |
|-------------|--------------------------|--------------------------------------------|
| id          | BIGSERIAL (PK)            | Unique rating identifier                   |
| user_id     | UUID (FK → profiles.id)   | User who gave the rating                   |
| movie_id    | BIGINT (FK → movies.id, nullable) | Rated movie (nullable)              |
| show_id     | BIGINT (FK → shows.id, nullable) | Rated show (nullable)                |
| rating      | INTEGER                   | Rating value (1–10)                        |
| review      | TEXT                      | Optional user review                        |
| created_at  | TIMESTAMPTZ               | Rating creation timestamp                   |
| updated_at  | TIMESTAMPTZ               | Last update timestamp                        |

**Constraints:**
- Each user can rate a specific movie or show only once.  
- Only **one** of `(movie_id, show_id)` can be non-null.

---

### **watchlists**
| Attribute    | Data Type                 | Description                    |
|-------------|--------------------------|--------------------------------|
| id          | BIGSERIAL (PK)            | Unique watchlist identifier    |
| user_id     | UUID (FK → profiles.id)   | Owner of the watchlist         |
| name        | TEXT                      | Watchlist name                 |
| created_at  | TIMESTAMPTZ               | Creation timestamp             |

**Constraint:**  
- Each user can have multiple watchlists, but names must be unique per user.

---

### **watchlist_items**
| Attribute       | Data Type                      | Description                       |
|----------------|--------------------------------|-----------------------------------|
| id             | BIGSERIAL (PK)                  | Unique identifier                 |
| watchlist_id   | BIGINT (FK → watchlists.id)     | Related watchlist                 |
| movie_id       | BIGINT (FK → movies.id, nullable)| Linked movie                     |
| show_id        | BIGINT (FK → shows.id, nullable)| Linked show                       |
| added_at       | TIMESTAMPTZ                     | Time of adding item               |

**Constraint:**  
- Each watchlist item refers to either a movie or a show, not both.

---

### **follows**
| Attribute      | Data Type                  | Description                    |
|----------------|----------------------------|--------------------------------|
| follower_id    | UUID (FK → profiles.id)     | User who follows               |
| following_id   | UUID (FK → profiles.id)     | User being followed            |
| followed_at    | TIMESTAMPTZ                 | Timestamp of following         |

**Primary Key:** `(follower_id, following_id)`  
**Constraint:**  
- Users cannot follow themselves.

---

## Indexes

| Index Name            | Table       | Columns           |
|-----------------------|------------|-----------------|
| idx_profiles_username | profiles   | username         |
| idx_movies_title      | movies     | title            |
| idx_shows_title       | shows      | title            |
| idx_follows_follower  | follows    | follower_id      |
| idx_follows_following | follows    | following_id     |

---

## Security (RLS Policies)

Row Level Security (RLS) is enabled on all user-related tables to protect private data and ensure client-side safety in Supabase.




# Class Diagram

---

### 1.1 Generic Functionality

Classes related to the core functionality (e.g., users, movies, shows, ratings, watchlists, follows):

**Classes with Attributes and Methods:**

- **Profile**
  - **Attributes:** id, username, email, age, avatar_url, bio, theme
  - **Methods:** getProfile() (public), updateProfile() (public)
- **Movie**
  - **Attributes:** id, tmdb_id, title, genre, poster_url, release_date, rating_average
  - **Methods:** fetchMovieData() (public)
- **Show**
  - **Attributes:** id, tmdb_id, title, genre, poster_url, first_air_date, rating_average
  - **Methods:** fetchShowData() (public)
- **Rating**
  - **Attributes:** id, user_id, movie_id, show_id, rating, review
  - **Methods:** addRating() (public), updateRating() (public)
- **Watchlist**
  - **Attributes:** id, user_id, name
  - **Methods:** createWatchlist() (public), deleteWatchlist() (public)
- **WatchlistItem**
  - **Attributes:** id, watchlist_id, movie_id, show_id, added_at
  - **Methods:** addItem() (public), removeItem() (public)
- **Follow**
  - **Attributes:** follower_id, following_id, followed_at
  - **Methods:** followUser() (public), unfollowUser() (public)

**Relationships:**

- `Profile` 1 --- * `Rating`
- `Profile` 1 --- * `Watchlist`
- `Watchlist` 1 --- * `WatchlistItem`
- `Movie` 1 --- * `Rating`
- `Show` 1 --- * `Rating`
- `Profile` * --- * `Profile` (`Follow`)


---

## 2. Dynamic Behavior of the Application

### 2.1 UML State Diagram

**Selected Object:** `Rating`

**States:**

- Created
- Published
- Updated
- Deleted

**Events and Transitions:**

- **Created → Published:** user submits a rating
- **Published → Updated:** user edits rating or review
- **Updated → Deleted:** user deletes rating
- **Published → Deleted:** user deletes rating without updates

> This diagram illustrates how user ratings evolve over time, and how the system tracks their state.

---

### 2.2 UML Activity Diagram

**Process:** Adding a Movie to a Watchlist

**Activities:**

1. User selects a watchlist
2. System displays available movies
3. User selects a movie
4. System checks if the movie is already in the list
5. If not, the system adds the movie to the watchlist
6. System confirms addition to the user




