# Supabase RLS review

An agent skill and a Cursor rule for reviewing Supabase Row Level Security before an app ships. They cover the mistakes I find most often when I audit apps built with Lovable, Bolt, Cursor and Claude Code: tables without RLS, policies that let anyone in or check the wrong column, security definer functions and views that skip RLS, and secret keys that reach the browser.

Free and MIT licensed. Nothing here connects to your database.

## What's in it

- **`supabase-rls-review` skill** ([SKILL.md](skills/supabase-rls-review/SKILL.md)). Ask your agent to "review my Supabase RLS" or "check this migration". It checks the migrations for missing RLS, open policies, unsafe functions and views and leaked keys, offers to cross-check with the free [thunkle-check](https://github.com/jacob-thunkle/thunkle-check) CLI (only if you say yes), then reads each policy for the mistakes static checks can't see: ownership on the wrong column, update policies without `with check`, team access that leaks across orgs, columns users shouldn't change, storage buckets and edge functions using the service role. It reports each finding with the line, who can exploit it and the fix as a new migration.
- **Cursor rule** ([supabase-migrations-rls.mdc](rules/supabase-migrations-rls.mdc)). Applies when you edit files in `supabase/migrations/`, so new tables get RLS and policies are written safely in the first place.

## Install

Any agent that supports skills (Claude Code, Cursor, Codex, Windsurf, GitHub Copilot and others):

```bash
npx skills add jacob-thunkle/supabase-rls-skill
```

Claude Code plugin:

```
/plugin marketplace add jacob-thunkle/supabase-rls-skill
/plugin install supabase-rls-review@thunkle
```

Cursor rule only: copy `rules/supabase-migrations-rls.mdc` into `.cursor/rules/` in your project.

## What it can't tell you

It reviews files. Policies made in the Supabase dashboard aren't in your migrations, so run `supabase db pull` first. A review can find a policy on the wrong column, but the only proof that access control works is signing in as two different users and trying to reach each other's data. The skill describes that test; it doesn't run it.

A clean review means none of these mistakes were found in your files, not that the app is secure.

## About

Made by Jacob Perks at [Thunkle](https://thunkle.ai/supabase-rls-checker). I do manual security audits of apps built on Supabase.
