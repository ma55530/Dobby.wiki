<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dobby - System Requirements Specification (Use Case Model)</h1>
<h2>1. Use Case Overview</h2>
<p>This section presents the main use cases derived from the functional requirements.<br>
The diagrams and descriptions outline how users and external systems interact with the Dobby system.</p>
<hr>
<h2>2. High-Level Use Case Diagram of the Entire System</h2>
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
<p><em>(UML Diagram Placeholder – "High-Level Use Case Diagram")</em></p>
<hr>
<h2>3. Use Case Diagrams by Key Feature</h2>



## UC-01 – User Registration and Login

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

## UC-02 – Account Access Issues (Google OAuth)**  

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

## UC-03 – Browse and Search Media

**Main Actor:** User  
**Goal:** To browse and search movies or TV shows in the system.  
**Participants:** User, TMDB API  
**Precondition:** User is logged into the system.  

**Main Flow:**

1. The user navigates to the “Browse” page. (*F-003*)
2. The user enters a keyword or selects filters.
3. The system queries TMDB API for matching results. (*F-004*)
4. The system displays movie/TV metadata (title, poster, genre, rating). (*F-004*)
5. The user selects an item to view details.

**Alternative Scenarios:**

* TMDB API unavailable → cached or default content is displayed.
* No results found → “No matches found” message displayed.

---

## UC-04 – Manage Favorites and Watchlist

**Main Actor:** User  
**Goal:** To add or remove media items from favorites or watchlist.  
**Participants:** User, Supabase  
**Precondition:** User is logged in.  

**Main Flow:**

1. The user selects a media item. (*F-005*)
2. The user adds or removes the item from favorites/watchlist. (*F-005*)
3. The system updates the Supabase record.
4. The updated list is displayed to the user.
5. Changes are synchronized across sessions.

**Alternative Scenarios:**

* No internet connection → action is queued for later synchronization.
* Database error → system shows an error and keeps previous state.

---

## UC-05 – Rate and Review Media

**Main Actor:** User  
**Goal:** To submit a rating and optional review for a selected movie or show.  
**Participants:** User, Supabase  
**Precondition:** User has previously viewed the media.  

**Main Flow:**

1. The user opens the media details page. (*F-006*)
2. The user enters a rating and optional review text.
3. The system validates and saves data to Supabase. (*F-006*)
4. The system updates the average rating in real time.
5. The user can edit or delete their review.

**Alternative Scenarios:**

* Invalid input → system requests correction.
* Database error → user notified and prompted to retry.

---

## UC-06 – Send Recommendations and Messages

**Main Actor:** User  
**Goal:** To send a recommendation or message to another user.  
**Participants:** User, Supabase  
**Precondition:** Both sender and receiver have active accounts.  

**Main Flow:**

1. The user opens another user’s profile. (*F-007*)
2. The user composes a message or selects a movie to recommend.
3. The system stores and sends the message via Supabase. (*F-007*)
4. The recipient receives a notification and sees the message in their feed.
5. The sender’s history is updated.

**Alternative Scenarios:**

* Recipient offline → message delivered later.
* Message content invalid (empty, spam) → validation error shown.

---

## UC-07 – Generate Personalized Recommendations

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

## UC-08 – Responsive User Interface

**Main Actor:** User  
**Goal:** To interact  

<hr>
<h2>4. Use Case Diagrams by Actor Role</h2>

Actor | Main Use Cases
-- | --
User | Register, Log In, Recover Password, Browse Media, View Details, Rate and Review, Manage Favorites, Send Recommendations
Administrator | Manage Users, Monitor System
Supabase | Authentication, Data Storage, Security
TMDB API | Provide Media Data
DobbySense | Generate Personalized Recommendations


<hr>
<h2>8. Summary</h2>
<p>This SRS defines the use cases, diagrams, and functional coverage of the Dobby full-stack system.<br>
It connects high-level requirements to concrete interactions between users, backend services, and external APIs, ensuring a complete and traceable specification.</p></body></html><!--EndFragment-->
</body>
</html>