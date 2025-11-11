# Stack
The stack we are going to use for this project will be Next.js, Supabase and Vercel. To initiate the project we called the npx create-next-app where we chose the default settings (App router, Typescript, Tailwind, eslint, Turbopack). Then we called npx shadcn@latest init to get the shadcn UI Library in our code base. Then we called npx shadcn@latest add https://supabase.com/ui/r/password-based-auth-nextjs.json, this command completely sets up Supabase for our project including server/client side rendering, middleware and complete auth routing that we are gonna customize later. Now we can see the /auth route in our codebase.

# Auth
Authentication has been handled with Supabase Auth. Previously we called `npx shadcn@latest add https://supabase.com/ui/r/password-based-auth-nextjs.json` which initialized our Auth routes and we can now enter the login page together with "forgot password" page, "sign up" page etc. Auth settings are managed over Supabase Dashboard where we can choose the password security level, fake email filtering, etc.

This is an example of one signed up and verified user:
![Alt text](https://raw.githubusercontent.com/ma55530/Dobby/main/assets/auth1.png)

We can directly edit the Auth routes in page.tsx per endpoint. This will be our starting Auth for our app.

Supabase also allows us to include Google as our login provider, so after creating the Google Cloud login client, we just import the Secret Key into Supabase Dashboard and we can now use Google's one-click login.

Important thing to note are the redirects. After sign-up or login, our goal is to get the user redirected to "/" page, that means we need to do some backend work to allow that redirects (since all redirects are blocked by default). In GCP console we need to allow redirects to pages that start with "https://dobby-sand.vercel.app/" ("http://localhost:3000/" is there by default), and in Supabase console we have to allow these redirects: "https://dobby-sand.vercel.app/**" and "http://localhost:3000/**". Now we have working redirects for both production and development stages.