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


