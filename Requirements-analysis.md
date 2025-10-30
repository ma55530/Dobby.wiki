# Dobby - Requirements Analysis

## 1. Functional Requirements

| Requirement ID | Description                                                                                   | Priority | Source                    | Acceptance Criteria                                                                                          |
|----------------|-----------------------------------------------------------------------------------------------|----------|---------------------------|-------------------------------------------------------------------------------------------------------------|
| F-001 | The system allows users to sign in or register using their Google account (OAuth 2.0). | High | Stakeholder Requirement | The user can authenticate via Google, and the system successfully creates or retrieves their Supabase profile. |
| F-002 | The system allows users to recover access to their account via Google OAuth recovery options. | Medium | Stakeholder Requirement | If a user cannot log in, they are informed that account recovery is handled through Google. After successful Google recovery, the user can log in again via “Sign in with Google.” |
| F-003 | The system allows users to edit their profile (username, avatar, preferences, privacy settings). | Medium | Stakeholder Requirement | User can modify and save profile information; changes persist in Supabase. |
| F-004          | The system allows browsing and searching for movies and TV shows.                              | High     | Stakeholder Requirement   | The user can search media content and view metadata (title, poster, genre, rating).                        |
| F-005          | The system displays detailed media content information via the TMDB API.                       | High     | External API              | Media details are correctly displayed with all relevant information.                                        |
| F-006 | The system supports advanced search filters. | Low | Stakeholder Requirement | Search results dynamically update based on applied filters. |
| F-007          | The system allows users to add media to favorites and watchlist.                               | High     | Stakeholder Requirement   | The user can add or remove content from favorites/watchlist, and the change is synchronized with the backend. |
| F-008          | The system generates personalized recommendations based on user history and similarity with other users. | High     | Stakeholder / Backend     | Recommendations are generated and displayed in the user interface in real time.                             |
| F-009          | The system allows users to rate and review movies/TV shows.                                     | High     | Stakeholder Requirement   | The user can submit ratings and reviews, which are stored in Supabase.                                      |
| F-010 | The system allows users to create and share custom lists. | Medium | Stakeholder Requirement | User can create, edit, and share thematic lists; lists are visible to other users. |
| F-011 | The system allows users to follow or unfollow other users. | Medium | Stakeholder Requirement | User can follow another user and see their activity in a social feed. |
| F-012          | The system allows sending recommendations and messages to other users.                         | Medium   | Stakeholder Requirement   | Messages and recommendations are successfully sent and visible to recipients in their feed.                 |
| F-013 | The system provides a personalized activity feed (recent reviews, ratings, and recommendations from followed users). | Medium | Stakeholder Requirement | User sees an updated feed of relevant social activity. |
| F-014          | The system provides a modern and responsive UI suitable for both mobile and desktop devices.  | High     | Design Requirement        | The interface is responsive, functional, and visually aligned with Tailwind CSS and shadcn/ui specifications. |
| F-015 | The system supports notifications (e.g., when someone follows you, reacts to your review, or sends a message). | Medium | Stakeholder Requirement | User receives in-app or email notifications for relevant events. |
| F-016 | The system allows administrators to manage user accounts and reported content. | High | Admin Requirement | Admin can deactivate users, remove reviews, and moderate reports. |

---

## 2. Non-Functional Requirements

| Requirement ID | Description                                                                                             | Priority |
|----------------|---------------------------------------------------------------------------------------------------------|----------|
| NF-001         | The system must ensure secure authentication and data encryption through Supabase.                     | High     |
| NF-002         | Recommendation response time must not exceed 2 seconds per user request.                                | High     |
| NF-003         | The system must support at least 10,000 concurrent users.                                              | High     |
| NF-004         | The system must be designed to allow easy maintenance and scalable modular architecture.              | High     |
| NF-005         | The interface must be responsive and accessible on all modern web browsers and mobile devices.        | High     |
| NF-006         | The system must have documented backend and frontend code and provide appropriate manuals for users and administrators. | High     |

---

## 3. Stakeholders

| Stakeholder        | Role / Interest                                                                                   |
|-------------------|--------------------------------------------------------------------------------------------------|
| User              | End user of the system; initiates registration, browsing, rating, and recommendations.          |
| Administrator     | Manages users and content, supervises the system, and maintains the backend.                     |
| Development Team  | Responsible for development and maintenance of frontend, backend, and recommendation microservice. |
| Client / Stakeholder | Provides project requirements and guidelines, monitors development and system functionality.    |

---

## 4. Actors and Their Functional Requirements

## Primary Actors

### A-1 User (Initiator)
- Can register, log in, and manage their profile (F-001, F-002)  
- Can browse, search, and view media details (F-003, F-004)  
- Can add content to favorites/watchlist and rate media (F-005, F-006)  
- Can send recommendations and messages to other users (F-007)  
- Receives personalized recommendations from the system (F-008)  
- Uses a responsive and modern interface (F-009)  


## Supporting / External Systems (Secondary Actors)

### A-2 Supabase (System)
- Serves as the backend database for user data, media preferences, and interactions (F-001, F-002, F-005, F-006)
- Stores user profiles, favorites/watchlists, ratings, and messages (F-003, F-004, F-007)
- Ensures secure authentication and data retrieval for the Dobby Web App (F-001, F-002) 

### A-3 TMDB API (External System)
- Provides media information including movies, series, and related details (F-003, F-004)
- Supplies metadata required for browsing, searching, and viewing media (F-003, F-004)
- Acts as the authoritative source for media content displayed to users (F-003, F-004)

### A-4 DobbySense (Recommendation Engine)
- Generates personalized media recommendations for users (F-008)
- Analyzes user behavior, ratings, and preferences to suggest relevant content (F-008)
- Communicates with the Dobby Web App to display recommendations (F-008)

---
<p align="center">
  <img width="994" height="637" alt="dobby - use case" src="https://github.com/user-attachments/assets/aee67625-7c94-4f18-a59f-763627e08a9b" />
</p>
