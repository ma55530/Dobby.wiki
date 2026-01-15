# Dobby Project Setup Guide

This guide covers the installation, configuration, and running procedures for the **Dobby** project. The project consists of a Next.js frontend (`dobby-next.js`) and a Matrix Factorization recommendation engine (`dobbySense`).

## Prerequisites

Ensure you have the following installed on your machine:

*   **Node.js** (v18.17 or later recommended) - [Download](https://nodejs.org/)
*   **npm** (comes with Node.js)
*   **Python** (v3.9 or later) - [Download](https://www.python.org/)
*   **Docker** (Optional, for containerizing the recommendation engine) - [Download](https://www.docker.com/)
*   **Supabase CLI** (Optional, for local backend development) - [Installation Guide](https://supabase.com/docs/guides/cli)

---

## 1. Web Application (`dobby-next.js`)

This is the main application containing the frontend and API routes.

### Installation

1.  Navigate to the project directory:
    ```bash
    cd dobby-next.js
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

### Environment Configuration

Create a `.env` (or `.env.local`) file in the `dobby-next.js` directory with the following variables. You will need to obtain API keys for Supabase, TMDB, and Watchmode.

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY=your_supabase_anon_key

# The Movie Database (TMDB) API
TMDB_API_KEY=your_tmdb_api_key
TMDB_ACCESS_TOKEN=your_tmdb_access_token

# Watchmode API
WATCHMODE_API=your_watchmode_api_key
```

### Running Development Server

To start the local development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Building for Production

To build the application for production:

```bash
npm run build
```

To start the production server after building:

```bash
npm start
```

### Linting

To check for code issues:

```bash
npm run lint
```

---

## 2. Recommendation Engine (`dobbySense`)

The `dobbySense` folder contains the Machine Learning model for movie recommendations.

### Setup (Python)

1.  Navigate to the directory:
    ```bash
    cd dobbySense
    ```

2.  (Recommended) Create and activate a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  Install dependencies:
    ```bash
    pip install -r trainer/requirements.txt
    ```

### Running the Model

The main training logic is located in `trainer/`. You can explore the `matrixFactorization.ipynb` notebook using Jupyter or VS Code, or run Python scripts if available.

### Docker Support

Refer to the `dobbySense/README.md` for detailed Docker instructions. Typically, to build the container:

```bash
docker build -t dobby-recommender .
```

---

## 3. Database (Supabase)

The `supabase` folder contains database migrations and configuration.

### Deployment

If you are using a hosted Supabase project, you can link it and push migrations:

```bash
supabase link --project-ref your-project-ref
supabase db push
```

### Local Development

To run Supabase locally (requires Docker):

```bash
supabase start
```

This will spin up a local Postgres database, Authentication server, and other Supabase services.

---

## Project Structure Overview

*   `/dobby-next.js` - Main Next.js application (Frontend & API).
*   `/dobbySense` - Python based recommendation engine (ML Model).
*   `/supabase` - Database migrations and configuration.
*   `/assets` - Static assets for the project documentation/repo.
