# Shree Digital — CSC Management System (Django)

A Python/Django port of the original PHP/MySQL Shree Digital CSC Management
System, with a redesigned dashboard.

## Why the old deploy broke on Vercel

Vercel's serverless functions run on a **read-only filesystem** (only `/tmp`
is writable, and it's wiped between invocations). The project was using
SQLite, a file-based database — every login, session save, or record insert
tries to write to `db.sqlite3`, which is why you saw:

```
sqlite3.OperationalError: attempt to write a readonly database
```

This isn't something you can patch around with a setting — SQLite fundamentally
needs a writable file, and Vercel fundamentally won't give it one. The fix is
to use a real network database (Postgres) in production, while keeping SQLite
for easy local development. That's what this project now does.

## Local development

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_admin
python manage.py runserver
```

Open http://127.0.0.1:8000/ and log in with the admin user created by
`seed_admin`. Locally, no extra setup is needed — it just uses `db.sqlite3`.

## Deploying to Vercel

### 1. Create a free Postgres database
Use any of these (all have a free tier and give you a connection string):
- [Neon](https://neon.tech) — recommended, made for serverless
- [Supabase](https://supabase.com)
- Vercel's own Postgres/Storage marketplace add-ons

Copy the connection string — it looks like:
`postgres://user:password@host/dbname?sslmode=require`

### 2. Set environment variables in your Vercel project
Project Settings → Environment Variables:

| Key | Value |
|---|---|
| `DATABASE_URL` | your Postgres connection string from step 1 |
| `DJANGO_SECRET_KEY` | any long random string |
| `DJANGO_DEBUG` | `False` |

### 3. Run migrations against the production database
Vercel's build step doesn't run `manage.py` commands for you, so do this
once from your machine (and again any time you add new migrations),
pointing at the **same** `DATABASE_URL` you set in Vercel:

```bash
export DATABASE_URL="postgres://user:password@host/dbname?sslmode=require"
python manage.py migrate
python manage.py seed_admin
```

### 4. Deploy
```bash
vercel --prod
```
`vercel.json` and `api/index.py` are already set up to route all traffic
into the Django app.

### About file uploads (customer photos) on Vercel
Vercel's filesystem is read-only outside `/tmp`, and `/tmp` doesn't persist
between requests. Uploads will work within a single request but **won't
survive** to the next one. If you need customer-photo uploads to actually
persist in production, add a cloud storage backend (Cloudinary or S3 via
`django-storages`) — ask if you'd like this wired up.

## Deploying elsewhere (Render, a VPS, etc.)
Any host with a persistent disk still works with `build.sh` as before —
just don't set `DATABASE_URL` and it'll keep using SQLite on that disk (or
set `DATABASE_URL` there too, for a shared database across environments).

## Dashboard
Today's Work strip, quick-action buttons, collection cards (Cash / UPI /
Total / Month), Application Status cards, a Cash Flow chart (Sales vs
Expenses), a Service Distribution donut, and a Most Used Services list.

## Features
- Login / Logout (session based)
- **Customers**: list, add (auto ID `SD/26-27/000001`), view, edit, delete,
  photo upload, duplicate-mobile check
- **Services**: list with live search, add (auto code `SRV/00001`, live
  total fee), view, edit, delete, duplicate-name check
- **Sale** and **Bill** (multi-service bills + history + print)
- **Categories** and **Expenses**
- **Tools**: image compress, image resize, PDF compress

## Note
Passwords are stored in plaintext to match the original project. For real
production use, switch to Django's hashed password auth.
"# SHREE_DIGITAL" 
"# shree" 
