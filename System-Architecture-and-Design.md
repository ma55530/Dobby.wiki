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

![Dobby Architecture](https://github.com/ma55530/Dobby/blob/main/assets/Dobby-Architecture-Scheme.png)



# Database

This project uses **Supabase PostgreSQL** as the main database solution.  
Supabase provides authentication, row-level security, and a hosted PostgreSQL instance, which perfectly integrates with the Next.js frontend and FastAPI microservice.  
The database is normalized and designed to support user management, movie and show data caching, ratings, watchlists, and social interactions.

---

## ER Model

The entity–relationship model defines seven main entities: `profiles`, `movies`, `shows`, `ratings`, `watchlists`, `watchlist_items`, and `follows`.

**ER Diagram:**  
<div align="center">
  <img width="905" height=auto alt="er-model" src="https://github.com/user-attachments/assets/a5f6a63d-d517-4328-8f1a-f9bf93698261" />
</div>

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

### Generic Functionality

Classes related to the core functionality (e.g., users, movies, shows, ratings, watchlists, follows):

**Classes with Attributes and Methods:**

- **User**
  - **Attributes:** id, username, email, created_at, updated_at
  - **Methods:** getWatchlist() (public), getRatings() (public)
- **Movie**
  - **Attributes:** id, title, overview, poster_path, release_date, vote_average
  - **Methods:** getMovieDetails(id) (public), getMovieReviews(id) (public)
- **Show**
  - **Attributes:** id, title, poster_path, release_date, vote_average, overview
  - **Methods:** getShowDetails() (public)
- **Rating**
  - **Attributes:** id, user_id, movie_id, show_id, rating, created_at
  - **Methods:** addRating(userId, movieId, rating) (public), updateRating(ratingId, rating) (public)
- **Watchlist**
  - **Attributes:** id, user_id, movie_id, show_id, type, added_at
  - **Methods:** createWatchlist() (public), addToWatchlist(userId, movieId) (public)
- **Follow**
  - **Attributes:** follower_id, following_id, followed_at
  - **Methods:** followUser() (public), unfollowUser() (public)

**Relationships for core functionalities:**

- `User` 1 --- * `Rating`
- `Movie` 1 --- * `Rating`
- `Show` 1 --- * `Rating`
- `User` 1 --- * `Watchlist`
- `Watchlist` * --- * `Movie`
- `Watchlist` * --- * `Show`
- `User` * --- * `User` (`Follow`)


---

### Fronted Architecture (Pages layer)

This diagram models the presentation layer of the application. It includes classes representing pages, UI components, and navigation flows. The focus is on how the user interacts with the system, and how data from backend services is consumed and displayed. This layer communicates with the API layer to fetch and update information like movies, shows, ratings, and watchlists.

<img width="1816" height=auto alt="frontendArchitecture" src="https://github.com/user-attachments/assets/f1e16682-f000-4adc-a581-e8a3d45db70e" />

---

### API & Services layer

This diagram represents the backend services and business logic. It shows classes responsible for handling requests, processing data, and interacting with the database. The layer abstracts the internal workings of the system from the frontend, exposing services like fetching movie/show details, submitting ratings, managing watchlists, and handling user follow relationships.

<img width="2286" height=auto alt="APIArchitecture" src="https://github.com/user-attachments/assets/84d4e415-e8bf-4ad1-8db6-de4b3abaae73" />

---

### ML Reccomendation System & Integration Flow

This diagram illustrates the machine learning recommendation engine and its integration with the system. It includes classes responsible for data processing, feature extraction, model prediction, and generating personalized recommendations. Relationships with other layers, like API and Data Models, are shown to highlight how recommendations are retrieved and served to users.

<img width="2600" height=auto alt="dobbySenseArchitecture" src="https://github.com/user-attachments/assets/f9b11fbc-35f3-4595-bf64-76bd5d1f0b4e" />

---

### Data Models & Type System

This diagram focuses on core entities and their relationships. It captures attributes, methods, and associations, representing the structure of the underlying database and type system. This layer ensures data integrity and supports both the frontend and backend operations.

<img width="3146" height=auto alt="dataArchitecture" src="https://github.com/user-attachments/assets/ab290827-73d6-4f87-816c-de2058c45ec5" />


# Dynamic Behavior of the Application

---

The dynamic behavior of the **Dobby** application is defined by how the system manages user interactions—specifically the transition from an anonymous visitor to a registered movie critic. By analyzing these behaviors, we ensure that the flow between the frontend, the authentication layer and the database is seamless and error-free.

---

### UML State Diagram: Review Lifecycle

The UML state diagram is necessary for understanding the behavior of the **Review** object. It clearly shows the changes in states over time, depending on user actions and content conditions.



* **Idle**: The initial state where the system waits for the user to select a movie/show for review.
* **Reviewing**: The state where the user is actively inputting a rating and optional text.
* **PostCheck (Dynamic Branching)**: A choice point triggered by the "Post Review" action. The system decides the next state based on whether text was provided.
* **Rating**: A persistent state for reviews that contain only a numerical score.
* **Review**: An active state for reviews with text, allowing social interactions such as likes, comments and sharing.


![StateDiagram](https://github.com/ma55530/Dobby/blob/add_assets/assets/uml_state_diagram.png)

## UML Activity Diagrams: Authentication & Onboarding

While the state diagram tracks the "status" of a review, the activity diagram focuses on the **functional workflow** of user onboarding. It maps the complex logic required to synchronize authentication with personalized user preferences.

* **Multi-Layer Flow**: The process depicts a cross-platform execution starting from the **Client (Next.js)**, passing through **Server APIs**, and validating against **Supabase Auth**.
* **Conditional Onboarding**: For new users (Sign up), the flow includes a specific "Genre Selection" branch. This ensures that the user's profile is not just created, but also populated with initial preferences in the PostgreSQL database.
* **Process Synchronization**: The diagram shows how the system handles parallel tasks, such as returning a user session while simultaneously triggering background updates for recommendation engines.
* **Termination**: The activity concludes only when the user is successfully redirected to a personalized Home page, ensuring a complete and secure entry point.

![ActivityDiagram](https://github.com/user-attachments/assets/f17f4d3c-b406-47b1-83f5-16903a9bf0d6)



