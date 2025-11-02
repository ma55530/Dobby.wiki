<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dobby - System Requirements Specification</h1>
<h2>1. Use Case Overview</h2>
<p>This section presents the main use cases derived from the functional requirements.<br>
The diagrams and descriptions outline how users and external systems interact with the Dobby system.</p>
<hr>

<h2>2. Use Case Diagrams</h2>

<h3>1. High-Level Use Case Diagram of the Entire System</h3>
<p><strong>Purpose:</strong><br>
Illustrates the main functionalities from the perspective of end users and supporting systems.</p>
<p><strong>Main Actors:</strong></p>
<ul>
<li>
<p><strong>User:</strong> interacts with the web application.</p>
</li>
<li>
<p><strong>Administrator:</strong> manages system data and users.</p>
</li>
<li>
<p><strong>Supabase:</strong> backend service for authentication, storage, and data persistence.</p>
</li>
<li>
<p><strong>TMDB API:</strong> external provider of media information.</p>
</li>
<li>
<p><strong>DobbySense Engine:</strong> recommendation subsystem.</p>
</li>
</ul>
<p><strong>Main Use Cases:</strong></p>
<ul>
<li>
<p>Browse and Search Media</p>
</li>
<li>
<p>Manage Favorites and Watchlist</p>
</li>
<li>
<p>Rate and Review Media</p>
</li>
<li>
<p>Receive Personalized Recommendations</p>
</li>
<li>
<p>Maintain and Monitor System</p>
</li>
</ul>
<br>
<img width="678" height="505" alt="High_level_use_case" src="https://github.com/user-attachments/assets/e83a1a71-5d63-45dd-b5c5-bb64a0d2c085" />

---

## 2. Use Case Diagrams for Key Features
These diagrams illustrate the main functional areas of the Dobby system in more detail.

### 2.1 Authentication & User Management
<p align="center"> 
<img width="702" height="369" alt="UC010203usecase" src="https://github.com/user-attachments/assets/f2a64c2b-fa63-4d7d-91f4-43ea3b46fca6" />
</p>

**Description:**  
This diagram shows user authentication and account management features. Users can register, log in via Google OAuth, recover accounts, and edit their profiles. Interactions with Supabase and Google OAuth are depicted.

---

### 2.2 Media Discovery 
<p align="center">  
<img width="425" height="502" alt="UC0405usecase" src="https://github.com/user-attachments/assets/234e6f0a-6387-40d1-b24a-c00e45291a36" />
</p>

**Description:**  
Illustrates media browsing, searching, filtering, viewing details, managing favorites and watchlists, and submitting ratings or reviews. Shows integration with TMDB API and Supabase for data persistence.

---

### 2.3 Interaction & Engagement
<p align="center">  
<img width="844" height="384" alt="UC060708usecase" src="https://github.com/user-attachments/assets/965b6b78-4a98-43b3-b705-f6587d06ac5a" />
</p>

**Description:**  
Describes how users engage with content and express their personal preferences. Users can rate media, write reviews of arbitrary length, add media to their favorites, create custom lists, and control who can view or access these lists.

---

### 2.4 Social activity & Recommendations
<p align="center">  
<img width="1116" height="386" alt="UC09101112usecase" src="https://github.com/user-attachments/assets/cd0538de-c10e-4f68-8067-a928c6b3e394" />
</p>

**Description:**  
Focuses on social interactions and personalized recommendations. Users can follow others, view activity feeds, send messages or recommendations, receive notifications, and get content suggestions via the DobbySense engine.

 

---


<h2>3. Use Cases Description</h2>

<h3>UC-01 – User Registration and Login</h3>

**Main Actor:** User  
**Goal:** To register a new account and log into the Dobby system.  
**Participants:** User, Supabase  
**Precondition:** User has a valid Google account.  

**Main Flow:**  

1. The user selects “Register”. (*F-001*)  
2. The system redirects the user to Google for authentication.  
3. Google verifies the user's identity and returns an authentication token.  
4. The system creates or retrieves the corresponding user record in Supabase.  
5. The user is successfully logged into the Dobby system. (*F-001*)  

**Alternative Scenarios:**

* Invalid email → system displays an error and prompts re-entry.
* Email already registered → user is prompted to log in instead.
* Supabase connection failure → system retries the request or shows an error message.  

---

<h3>UC-02 – Account Access Issues (Google OAuth)</h3>

**Main Actor:** User  
**Goal:** To regain access to the Dobby system using Google account recovery.  
**Participants:** User, Google OAuth Service  
**Precondition:** User has an existing Google account linked to Dobby.  

**Main Flow:**  
1. The user selects “Sign in with Google”. (*F-002*)  
2. If authentication fails, the system shows an error message.  
3. The user follows Google’s account recovery process (outside the app).  
4. After successful recovery, the user retries login via “Continue with Google”.  

**Alternative Scenarios:**  
- User’s Google account disabled → Dobby access denied.  
- OAuth token expired → system requests re-authentication.  

---

<h3>UC-03 – Edit User Profile</h3>

**Main Actor:** User  
**Goal:** To edit personal profile details such as username, avatar, or preferences.  
**Participants:** User, Supabase  
**Precondition:** User is logged in.  

**Main Flow:**

1. The user navigates to “Profile Settings.” (*F-003*)  
2. The user updates one or more fields (e.g., username, avatar, visibility).  
3. The system validates input and updates data in Supabase.  
4. The updated profile is displayed to the user.  

**Alternative Scenarios:**

* Invalid data → user is prompted to correct fields.  
* Database error → changes are not saved, and an error message is displayed.  

---

<h3>UC-04 – Browse and Search Media</h3>

**Main Actor:** User  
**Goal:** To browse and search movies or TV shows in the system.  
**Participants:** User, TMDB API  
**Precondition:** User is logged into the system.  

**Main Flow:**

1. The user navigates to the “Browse” page. (*F-004*)
2. The user enters a keyword or selects filters.
3. The system queries TMDB API for matching results. (*F-005*)
4. The system displays movie/TV metadata (title, poster, genre, rating). (*F-005*)
5. The user selects an item to view details.

**Alternative Scenarios:**

* TMDB API unavailable → cached or default content is displayed.
* No results found → “No matches found” message displayed.  

---

<h3>UC-05 – Advanced Search and Filtering</h3>

**Main Actor:** User  
**Goal:** To refine media search results using advanced filters.  
**Participants:** User, TMDB API  
**Precondition:** User has opened the search interface.  

**Main Flow:**

1. The user applies one or more filters (genre, rating, year). (*F-006*)
2. The system queries TMDB API using selected parameters.  
3. Filtered results are displayed dynamically.  

**Alternative Scenarios:**

* API rate limit reached → system retries or shows cached results.  
* No matches → system displays “No results found.”  

---

<h3>UC-06 – Manage Favorites and Watchlist</h3>

**Main Actor:** User  
**Goal:** To add or remove media items from favorites or watchlist.  
**Participants:** User, Supabase  
**Precondition:** User is logged in.  

**Main Flow:**

1. The user selects a media item. (*F-007*)
2. The user adds or removes the item from favorites/watchlist.
3. The system updates the Supabase record.
4. The updated list is displayed to the user.
5. Changes are synchronized across sessions.

**Alternative Scenarios:**

* No internet connection → action is queued for later synchronization.
* Database error → system shows an error and keeps previous state.  

---

<h3>UC-07 – Rate and Review Media</h3>

**Main Actor:** User  
**Goal:** To submit a rating and optional review for a selected movie or show.  
**Participants:** User, Supabase  
**Precondition:** User has previously viewed the media.  

**Main Flow:**

1. The user opens the media details page. (*F-009*)
2. The user enters a rating and optional review text.
3. The system validates and saves data to Supabase.
4. The system updates the average rating in real time.
5. The user can edit or delete their review.

**Alternative Scenarios:**

* Invalid input → system requests correction.
* Database error → user notified and prompted to retry.  

---

<h3>UC-08 – Create and Share Custom Lists</h3>

**Main Actor:** User  
**Goal:** To create personalized lists and share them with others.  
**Participants:** User, Supabase  
**Precondition:** User is logged in.  

**Main Flow:**

1. The user navigates to “My Lists.” (*F-010*)  
2. The user selects “Create New List” and adds media items.  
3. The system stores the list in Supabase.  
4. The user can mark the list as public or private.  
5. Other users can view or follow public lists.  

**Alternative Scenarios:**

* Invalid list name → user prompted to rename.  
* Network failure → list creation queued until reconnected.  

---

<h3>UC-09 – Send Recommendations and Messages</h3>

**Main Actor:** User  
**Goal:** To send a recommendation or message to another user.  
**Participants:** User, Supabase  
**Precondition:** Both sender and receiver have active accounts.  

**Main Flow:**

1. The user selects a media item or opens a chat. (*F-012*)  
2. The user writes a message or attaches a media recommendation.  
3. The system saves and delivers the message through Supabase.  
4. The recipient receives a notification. (*F-015*)  

**Alternative Scenarios:**

* Recipient offline → message delivered later.
* Message content invalid (empty, spam) → validation error shown.

---

<h3>UC-10 – Follow Users and View Activity Feed</h3>

**Main Actor:** User  
**Goal:** To follow other users and view their activity feed.  
**Participants:** User, Supabase  
**Precondition:** User has a valid account and is logged in.  

**Main Flow:**

1. The user visits another user’s profile. (*F-011*)  
2. The user clicks “Follow.”  
3. The system records the relationship in Supabase.  
4. The follower’s feed updates with new activities from followed users. (*F-013*)  

**Alternative Scenarios:**

* User already followed → system shows “Following.”  
* Feed service unavailable → cached or partial data displayed.  

---

<h3>UC-11 – Generate Personalized Recommendations</h3>

**Main Actor:** User  
**Goal:** To receive personalized movie and TV show recommendations.  
**Participants:** User, DobbySense Engine, Supabase  
**Precondition:** User has provided ratings or favorites history.  

**Main Flow:**

1. The user navigates to the “Recommendations” page. (*F-008*)
2. The system requests user preference data from Supabase.
3. DobbySense analyzes historical interactions and similarity scores.
4. Engine generates a ranked list of recommended items. (*F-008*)
5. System displays the results in the user interface.

**Alternative Scenarios:**

* Insufficient data → system shows trending or popular content instead.
* Engine timeout → user prompted to retry or check connection.

---

<h3>UC-12 – Notifications</h3>

**Main Actor:** User  
**Goal:** To receive real-time updates about relevant events (messages, followers, reactions).  
**Participants:** User, Supabase, Notification Service  
**Precondition:** User has notification permissions enabled.  

**Main Flow:**

1. An event occurs (new message, follow, or review reaction). (*F-015*)  
2. The system creates a notification record in Supabase.  
3. Notification is displayed in-app or via email.  
4. User can mark notifications as read or clear them.  

**Alternative Scenarios:**

* Email service unavailable → notification stored for later delivery.  
* User disabled notifications → system logs event silently.  

---

<h3>UC-13 – Admin Moderation</h3>

**Main Actor:** Administrator  
**Goal:** To manage users, content, and reports.  
**Participants:** Administrator, Supabase  
**Precondition:** Admin is logged in with elevated privileges.  

**Main Flow:**

1. Admin opens the “Admin Dashboard.” (*F-016*)  
2. Admin views reports or flagged content.  
3. Admin can deactivate users or delete inappropriate content.  
4. Changes are stored in Supabase and reflected in the UI.  

**Alternative Scenarios:**

* Invalid permissions → access denied.  
* Database error → system logs failure and retries.  

---


<h2>4. Sequence Diagrams</h2>

### 4.1 User Registration and Login
<p align="center">  
<img width="636" height="482" alt="UC01sequence" src="https://github.com/user-attachments/assets/1e30d40d-c54d-4a63-ab5d-1124e48c468a" />
</p>

**Description:**  
Shows the interaction between the User, Google OAuth, and Supabase during the registration or login process. Highlights authentication flow, account creation/retrieval, and error handling scenarios.

---

### 4.2 Browse and Search Media
<p align="center">  
<img width="559" height="455" alt="UC04sequence" src="https://github.com/user-attachments/assets/5c754632-69ac-456e-b127-5c0c624979e2" />
</p>

**Description:**  
Illustrates how the User interacts with the Dobby Web App and the TMDB API to browse or search for media. Includes fetching metadata, applying filters, and displaying search results.

---

### 4.3 Send Recommendations and Messages
<p align="center">  
<img width="847" height="497" alt="UC09sequence" src="https://github.com/user-attachments/assets/b553fccf-475f-4208-9c8f-757972ac8681" />
</p>

**Description:**  
Depicts the flow of sending a recommendation or message from one user to another. Shows how the message is stored in Supabase and how notifications are triggered for the recipient.

---

### 4.4 Generate Personalized Recommendations
<p align="center"> 
<img width="948" height="495" alt="UC11sequence" src="https://github.com/user-attachments/assets/3b1c9cce-746e-4752-9a5d-5a092b1663e3" />
</p>

**Description:**  
Shows the interaction between the User, Supabase, and the DobbySense Engine to generate personalized movie and TV show recommendations. Highlights retrieval of user history, similarity computation, and display of ranked recommendations.


<hr>
<h2>5. Key Functionality Coverage in Use Cases</h2>

| Use Case ID | Use Case Name                             | Functional Requirements Covered |
|-------------|------------------------------------------|--------------------------------|
| UC-01       | User Registration and Login              | F-001                          |
| UC-02       | Account Access Issues (Google OAuth)     | F-002                          |
| UC-03       | Edit User Profile                         | F-003                          |
| UC-04       | Browse and Search Media                   | F-004, F-005                   |
| UC-05       | Advanced Search and Filtering             | F-006                          |
| UC-06       | Manage Favorites and Watchlist            | F-007                          |
| UC-07       | Rate and Review Media                     | F-009                          |
| UC-08       | Create and Share Custom Lists             | F-010                          |
| UC-09       | Send Recommendations and Messages         | F-012                          |
| UC-10       | Follow Users and View Activity Feed       | F-011, F-013                   |
| UC-11       | Generate Personalized Recommendations     | F-008                          |
| UC-12       | Notifications                             | F-015                          |
| UC-13       | Admin Moderation                           | F-016                          |

</body>
</html>