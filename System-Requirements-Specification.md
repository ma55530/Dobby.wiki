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
<p>Register and Log In</p>
</li>
<li>
<p>Browse and Search Media</p>
</li>
<li>
<p>View Media Details</p>
</li>
<li>
<p>Manage Favorites and Watchlist</p>
</li>
<li>
<p>Rate and Review Media</p>
</li>
<li>
<p>Send Recommendations and Messages</p>
</li>
<li>
<p>Receive Personalized Recommendations</p>
</li>
<li>
<p>Maintain and Monitor System</p>
</li>
</ul>
![High-Level Use Case Diagram](High level use case.svg)

---

<h3>2. Use Case Diagram for Key Features</h3>
<ul>
<li>More detailed diagrams related to specific features, such as user login processes, data management, or transaction handling.</li>
<li>In the early phases of the project, it is important to clearly define the core functionalities of the system; this allows for more precise development planning and breaking down functionalities into smaller tasks.</li>
</ul>  

---

<h3>3. Use Case Diagram for User Roles</h3>
<ul>
<li>Identifies the main user actors and their interactions with the system.</li>
<li>Defines different types of users and the functionalities they require.</li>
<li>Provides a better understanding of priorities and specific needs of different user groups.</li>
</ul>  

---

<h3>4. Use Case Diagram for Core Business Processes</h3>
<ul>
<li>Shows how the system supports the core business processes of the organization.</li>
</ul>

---

<h3>5. Use Case Diagram for Critical Systems and Integrations</h3>
<ul>
<li>Illustrates the interactions of the system with external systems or integrations.</li>
</ul>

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


<h2>4. Use Case Diagrams by Actor Role</h2>

Actor | Main Use Cases
-- | --
User | Edit Profile, Advanced Search, Create Lists, Follow Users, View Feed, Notifications
Administrator | Manage Users, Moderate Content
Supabase | Authentication, Data Storage, Security
TMDB API | Provide Media Data
DobbySense | Generate Personalized Recommendations


<hr>
<h2>8. Summary</h2>
<p>This SRS defines the use cases, diagrams, and functional coverage of the Dobby full-stack system.<br>
It connects high-level requirements to concrete interactions between users, backend services, and external APIs, ensuring a complete and traceable specification.</p></body></html><!--EndFragment-->
</body>
</html>