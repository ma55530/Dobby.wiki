Authentication has been handled with Supabase Auth. Previously we called `npx shadcn@latest add https://supabase.com/ui/r/password-based-auth-nextjs.json` which initialized our Auth routes and we can now enter the login page together with "forgot password" page, "sign up" page etc. Auth settings are managed over Supabase Dashboard where we can choose the password security level, fake email filtering, etc.

This is an example of one signed up and verified user:
![Alt text](https://raw.githubusercontent.com/ma55530/Dobby/main/assets/auth1.png)

We can directly edit the Auth routes in page.tsx per endpoint. This will be our starting Auth for our app.

Supabase also allows us to include Google as our login provider, so after creating the Google Cloud login client, we just import the Secret Key into Supabase and we can now use Google's one-click login.