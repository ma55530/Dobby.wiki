Documentation about the initial phase of the project:
The stack we are going to use for this project will be Next.js, Supabase and Vercel. To initiate the project we called the `npx create-next-app` where we chose the default settings (App router, Typescript, Tailwind, eslint, Turbopack). Then we called `npx shadcn@latest init` to get the shadcn UI Library in our code base. 
Then we called `npx shadcn@latest add https://supabase.com/ui/r/password-based-auth-nextjs.json`, this command completely sets up Supabase for our project including server/client side rendering, middleware and complete auth routing that we are gonna customize later. In the code base we can see the /auth route now.
Now we are going to quickly set up the theme provider with `npm install next-themes` and then create components/theme-provider.tsx:
```
"use client"
 
import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"
 
export function ThemeProvider({
  children,
  ...props
}: React.ComponentProps<typeof NextThemesProvider>) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}
```
That is a wrapper on our entire project that gives us the themes that are automatically defined in the global.css file.
Now we are just gonna implement the themes in app/layout.tsx:
```
import { ThemeProvider } from "@/components/theme-provider"

...

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en" suppressHydrationWarning className="lg:h-screen">
      <body
        className={`${geistSans.variable} ${geistMono.variable} antialiased lg:h-full`}
      >
        <ThemeProvider
          attribute="class"
          defaultTheme="system"
          enableSystem
          disableTransitionOnChange
        >
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```
Now we can use the colors defined in global.css and add new ones.

Before even starting to build our UI we are gonna make a theme switcher in components/theme-switcher.tsx:
```
"use client"

import * as React from "react"
import { Moon, Sun } from "lucide-react"
import { useTheme } from "next-themes"

import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"

export function ModeToggle() {
  const { setTheme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <Sun className="h-[1.2rem] w-[1.2rem] scale-100 rotate-0 transition-all dark:scale-0 dark:-rotate-90" />
          <Moon className="absolute h-[1.2rem] w-[1.2rem] scale-0 rotate-90 transition-all dark:scale-100 dark:rotate-0" />
          <span className="sr-only">Toggle theme</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          Light
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          Dark
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          System
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```
Now we can implement that theme switcher button wherever we want in our project, it's good to put the theme switcher immediately forcing us to build UI based on both dark and light mode.
To get the dropdown menu to work in theme switcher we call `npx shadcn@latest add dropdown-menu`.
We now built the base for our project! 