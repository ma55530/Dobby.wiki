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


![StateDiagram](https://github.com/user-attachments/assets/341b0098-cd5f-431a-9611-5f1ddf415ea1)

## UML Activity Diagrams: Authentication & Onboarding

While the state diagram tracks the "status" of a review, the activity diagram focuses on the **functional workflow** of user onboarding. It maps the complex logic required to synchronize authentication with personalized user preferences.

* **Multi-Layer Flow**: The process depicts a cross-platform execution starting from the **Client (Next.js)**, passing through **Server APIs**, and validating against **Supabase Auth**.
* **Conditional Onboarding**: For new users (Sign up), the flow includes a specific "Genre Selection" branch. This ensures that the user's profile is not just created, but also populated with initial preferences in the PostgreSQL database.
* **Process Synchronization**: The diagram shows how the system handles parallel tasks, such as returning a user session while simultaneously triggering background updates for recommendation engines.
* **Termination**: The activity concludes only when the user is successfully redirected to a personalized Home page, ensuring a complete and secure entry point.

![ActivityDiagram](https://github.com/user-attachments/assets/f17f4d3c-b406-47b1-83f5-16903a9bf0d6)