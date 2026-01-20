## Component Diagram

Below is the component diagram for the Dobby application.

```plantuml
@startuml Dobby Architecture (Minimal)

package "Client" {
  [Web Browser]
}

package "Dobby App" {
  package "Frontend" {
    [Next.js App]
    [React Components]
  }

  package "Backend" {
    [API Routes]
  }

  [Web Browser] --> [Next.js App] : HTTP/HTTPS
  [Next.js App] --> [React Components]
  [Next.js App] --> [API Routes]
}

package "Supabase" {
  [Supabase Auth]
  [PostgreSQL DB]
  [Storage / Realtime]
}

[API Routes] --> [Supabase Auth] : AuthZ/AuthN
[API Routes] --> [PostgreSQL DB] : CRUD / queries
[API Routes] --> [Storage / Realtime] : Files / live updates

package "ML Engine" {
  [DobbySense Trainer]
  [Embedding Generator]
}

[PostgreSQL DB] --> [DobbySense Trainer] : Ratings data
[DobbySense Trainer] --> [Embedding Generator]
[Embedding Generator] --> [PostgreSQL DB] : Store embeddings

package "External" {
  [TMDB API]
  [Google Colab]
}

[TMDB API] --> [Next.js App] : Movie data
[Google Colab] --> [DobbySense Trainer] : Run/train jobs

@enduml
```
## Deployment Diagram

Below is the deployment diagram for the Dobby application.

//TODO Luka