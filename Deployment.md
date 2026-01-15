# Deployment Guide

This project uses **Vercel** for continuous deployment.

## Automatic Deployment

The deployment pipeline is fully automated and connected to the GitHub repository.

- **Trigger**: Every time code is pushed to the `main` branch.
- **Action**: Vercel automatically builds and deploys the latest version of the application.
- **URL**: The live application is updated to reflect the changes in the `main` branch.

## How it Works

1.  **Development**: Developers work on feature branches.
2.  **Pull Request**: Changes are reviewed via Pull Requests.
3.  **Merge**: Once a Pull Request is merged into `main`, the deployment hook is triggered.
4.  **Build**: Vercel runs the `npm run build` command defined in `package.json`.
5.  **Live**: Upon successful build, the new version replaces the production instance.

## Environment Variables

For the deployment to succeed, the necessary environment variables (matching those in `.env.local` but tailored for production) must be configured in the **Vercel Project Settings**.

Required variables include:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY`
- `TMDB_API_KEY`
- `TMDB_ACCESS_TOKEN`
- `WATCHMODE_API`

## Access the Deployment

You can access the deployed application at the production URL provided in the Vercel dashboard, assuming you have authorized access.
