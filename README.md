# JPCD Market: Vercel + Turso

Languages: HTML, CSS, JavaScript (website, `public/index.html`), Node.js JavaScript (API, `api/index.js`), SQL (SQLite, Turso, `db/schema.sql`).

## 1. Install tools
Install Node.js 18+ and Git. Make free accounts on GitHub, Vercel and Turso.

## 2. Create the Turso database
    curl -sSfL https://get.tur.so/install.sh | bash     # Windows: use WSL
    turso auth login
    turso db create jpcd-market
    turso db show jpcd-market --url          # copy the libsql:// URL
    turso db tokens create jpcd-market       # copy the token
    turso db shell jpcd-market < db/schema.sql

## 3. Run locally
    npm install
    cp .env.example .env     # paste the URL, token, and a long random JWT_SECRET
    npm i -g vercel
    vercel dev               # open http://localhost:3000 and /api/items

## 4. Push to GitHub
    git init && git add . && git commit -m "JPCD Market"
    # create an empty repo on github.com, then:
    git remote add origin <your-repo-url> && git branch -M main && git push -u origin main

## 5. Deploy on Vercel
1. vercel.com > Add New > Project > import the GitHub repo. Framework Preset: Other. Leave build settings empty.
2. Settings > Environment Variables: add TURSO_DATABASE_URL, TURSO_AUTH_TOKEN, JWT_SECRET (generate with `openssl rand -hex 32`).
3. Deploy. Visit https://YOUR-PROJECT.vercel.app and https://YOUR-PROJECT.vercel.app/api/items (should show [] ).

## 6. Test the API
    curl -X POST https://YOUR-PROJECT.vercel.app/api/signup -H "Content-Type: application/json" -d '{"name":"Ana","password":"pass1234"}'

## 7. Next step
`public/index.html` is the working prototype and still saves data in the browser. To make buyers and sellers share data across phones, its data functions must call these API routes: POST /api/signup, /api/login; GET/POST/DELETE /api/items; GET/POST /api/reservations, POST /api/reservations/:id/done|cancel; GET/POST/DELETE /api/messages.
Put photos in Vercel Blob (or similar) and save only the photo URL in `items.photo_url`.
