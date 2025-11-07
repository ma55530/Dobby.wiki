## Database Version Control with Supabase

To have a successful project, we need a good **database version control and migrations system**. We chose to use the built-in Supabase migration system, which works off **pure SQL syntax**, unlike some popular ORMs.

### Motivation

Let's say we have a set database. We have tables, functions, indexes, and other elements, but we decide we need to change the `profiles` table and add a new attribute. We could simply run an `ALTER TABLE` query and add the attribute, or we could use the Supabase Dashboard.

### Problem

Our database gets **extremely cluttered** this way. We don't know exactly what we have until we perform a DB dump, which is too verbose for a human to read (it can be over 100,000+ lines). If we use standard migrations (writing our own queries and pushing them to the DB), we won't have a **readable database**, and a person joining the project will have a hard time understanding the database structure.

### Fix: Using Supabase Declarative Schema

We use the **Supabase declarative schema**. We have a single SQL file that is the **"ONLY source of truth."** This means the declarative schema and the production Supabase DB will always be **1:1**.

For example, if we want to add an attribute to a table, we don't use `ALTER TABLE` queries. We go to our source-of-truth SQL file, find the `CREATE TABLE` query for the table we want to change, and then we simply add another row, just as if we were creating it initially. Supabase will then **diff** the file and the remote Supabase DB and calculate exactly what it needs to do to make it 1:1 **WITHOUT LOSING DATA**! Then, we simply push those Supabase-created queries, and that's it.

### How to Implement the Declarative Schema

1.  **Install the Supabase CLI tool:**
    * [https://github.com/supabase/cli](https://github.com/supabase/cli)
2.  **Initialize your project:**
    * Go to your project directory and call `supabase init`.
    * This will create a `supabase` folder with a `config.toml` file where you can edit migration settings (we're keeping it default for now).
    * > **Note:** Instead of a single source-of-truth file, you can split them into multiple files (e.g., one file per table). If you run the Supabase query, the order of files scanned is alphabetical. Because one file can reference a table that doesn't yet exist, you can set up the exact scan order in `config.toml`, which is extremely useful.
3.  **Log in to Supabase:**
    * From the project root directory (you will always use this directory for calling Supabase commands), call `supabase login` and enter the verification number you get from the browser.
4.  **Link your project:**
    * Call `supabase link` and select your project.
    * This will create a `.temp` folder inside the `supabase` folder containing the credentials to your Supabase project (it's included in `.gitignore` by default when you call `supabase init`).
5.  **Pull, Diff, and Push:**
    * Call `supabase db pull`. This creates a migration file inside a new `migrations` folder. That file contains every single command needed to build up your remote project from start to finish.
    * Next, create a new folder named `schemas` next to the `migrations` folder and insert your source-of-truth file there.
    * Call `supabase db diff -f <name_of_the_migration>`. This creates a new migration that includes everything needed to sync the recently pulled migration with your source-of-truth schema.
    * Review that file to ensure everything is correct, and then call `supabase db push`.
    * > **Note:** We already had an upstream Supabase DB, which is why we needed to call `pull` first, then insert our source-of-truth file, and call `diff`. If you had the `schemas` folder before pulling, it would mess up the migrations by mixing the schema file with the initial remote migration file. If you did **not** have an upstream Supabase DB, you don't need to call `pull`.
6.  **Check the Dashboard:**
    * You can now check the Supabase Dashboard. All changes will be applied, and your data will be saved!
    * To make future changes, just go into the source-of-truth file, make the change, call `supabase db diff -f <migration_name>`, and then `supabase db push`.

---

### Migrations Management Strategy

You can always keep the migration files, as it's good practice. However, if you prefer a cleaner look, you can delete them and call the `pull` command every time before making changes (this is the main advantage of the declarative schema).

* **Keeping Migration Files:** They will pile up, and each new one will be an **add-on** to the previous one.
* **Deleting Migration Files:** Deleting them all and pulling the DB will create one migration file that contains everything. Then, with `diff`, you create the add-on migration you want.

Before the declarative schema, if you lost one migration file, it would be extremely hard to keep track of your database without performing a DB dump. This way, you always have the source of truth exactly how you want it.