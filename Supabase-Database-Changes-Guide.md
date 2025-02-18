
# Supabase Database Changes Guide
This guide explains how to make database changes (migrations) with the Supabase CLI and what to do if you create a new table.

## Prerequisites
* Make sure you have [Node.js](https://nodejs.org/en/) installed.
* If you have not installed the Supabase CLI, refer to the [Supabase CLI Docs](https://supabase.com/docs/guides/cli).

### 1. Login to Supabase
Before making any changes to your database, you need to be logged in to your Supabase organization via the CLI:
```bash
npx supabase login
```
If you do not have the Supabase CLI installed globally, you can still run it using npx.

### 2. Create a New Migration
To create a new migration, run the command:
```bash
npx supabase migration new migration_name
```

Replace `migration_name` with a short description of what the migration does (for example, add_accounts_table).
This command will create a new SQL migration file in the supabase/migrations folder in the project root.

### 3. Edit the Migration File
Open the newly created migration file (named something like 1677330627331_migration_name.sql) and add your SQL changes (e.g., create, alter, or drop tables).

### 4. Push (Apply) the Migration
Once you've edited your SQL file, apply it to the Supabase database by running:
```bash
npx supabase db push
```
This will run the SQL commands and update the database.

### 5. Sync New Tables with Powersync (If Applicable)
If your migration included creating new tables, you must also:

1. Add those new tables to the **publication** in Supabase.
2. Sync these tables to Powersync.
Please contact me directly whenever you add a new table, so we can ensure Powersync stays in sync and everything works correctly.

### Next Steps
Once the migration is successful and any necessary Powersync updates have been made, proceed to confirm that your changes are functioning as expected in your Supabase environment.

Have questions or issues? Feel free to raise an issue on this repository or contact me directly!

