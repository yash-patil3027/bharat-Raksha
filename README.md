# Bharat Raksha

Indian Defence Forces encyclopedia built with Express, SQLite and a static HTML/CSS/JavaScript frontend.

## Run locally

```bash
npm install
npm start
``

Open http://localhost:3000. Do not open the HTML files directly; the API requires the Express server.

## Repository structure

```text
bharak/
├── public/
│   ├── index.html
│   ├── entries.html
│   ├── entry.html
│   ├── pages/          # Army, Navy, Air Force, Special Forces, etc.
│   ├── css/            # base.css, components.css
│   └── js/             # site.js, category.js, entries.js, entry.js
├── db/
│   ├── database.js
│   ├── init.js
│   ├── schema.sql
│   ├── entries.seed.json
│   └── bharat-raksha.sqlite
├── scripts/
│   └── extract_entries.py
├── server.js
├── package.json
└── package-lock.json
```

## Database

The app creates/updates the SQLite schema and seeds the database on startup. Set `DB_PATH` to a writable persistent-disk path in production if you want data to survive redeploys.

Initialize manually with:

```bash
npm run db:init
``

Reset the database (this deletes submissions and visit counts):

```bash
npm run db:reset
``

## Render deployment

- Build command: `npm install`
- Start command: `npm start`
- Environment: `NODE_ENV=production`
- If using a persistent disk, set `DB_PATH` to a file path on its mount (for example `/var/data/bharat-raksha.sqlite`).
- The app listens on Render's `PORT` environment variable.
