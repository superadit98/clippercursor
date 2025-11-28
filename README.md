# MyClipper

Private YouTube → short-form clipper for teams, built with Next.js 15, Prisma + SQLite, Groq, Shotstack, TikTok Content Posting API, and YouTube Data API v3.

## Quickstart

1. Install deps:

   ```bash
   npm install
   ```

2. Copy env:

   ```bash
   cp .env.example .env
   ```

   Fill at least:

   - `DATABASE_URL`
   - `JWT_SECRET`
   - `NEXT_PUBLIC_APP_URL`
   - `GROQ_API_KEY`
   - `SHOTSTACK_API_KEY`
   - `SHOTSTACK_TEMPLATE_ID`
   - `BLOB_READ_WRITE_TOKEN`

3. Migrate database:

   ```bash
   npx prisma migrate dev --name init
   ```

4. Run dev server:

   ```bash
   npm run dev
   ```

5. Open `http://localhost:3000` and login:

   - Username: `admin`
   - Password: `admin`

   You'll be forced to change the password on first login.

## OAuth with ngrok

1. Start tunnel:

   ```bash
   ngrok http 3000
   ```

2. Update `.env`:

   ```bash
   NEXT_PUBLIC_APP_URL="https://YOUR-ID.ngrok.io"
   TIKTOK_REDIRECT_URI="https://YOUR-ID.ngrok.io/api/oauth/tiktok/callback"
   YOUTUBE_REDIRECT_URI="https://YOUR-ID.ngrok.io/api/oauth/youtube/callback"
   ```

3. Update redirect URIs in TikTok & Google Cloud consoles to match.

## Auth & roles

- Users stored in SQLite via Prisma.
- Passwords hashed with bcrypt.
- Sessions via HTTP-only cookies (JWT).
- Default admin (`admin/admin`) is created automatically on first login attempt.
- Admins can create new users and see the users list.
- All users can change their own password.
