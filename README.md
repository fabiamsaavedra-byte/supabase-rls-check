# supabase-rls-check

Open-source CLI (in development) to test Supabase Row Level Security by acting as two different users.

## Status
Early development. Not ready for production use.

## What it will do
- Sign in as two test users using only the project's anon key, never the service_role key.
- Check that user A cannot read, update or delete user B's rows.
- Report which tables and policies let data leak between users.

## Safety
Run it only against a local Supabase instance or a staging project you own.

## Roadmap
1. Two-user read checks
2. Insert, update and delete checks
3. A readable report for each table

## License
MIT
