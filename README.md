# Movie Log

A movie tracking app (like Letterboxd) where users log the movies they watch. Browse real movies from TMDB, open a movie's details, and soon keep a watchlist, rate and review films, and share a public profile.

**Live:** [movie-log-sigma.vercel.app](https://movie-log-sigma.vercel.app)

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea270beb-4974-44a3-bd45-50bc99b901ca" alt="Home page with popular movies" width="48%" />
  <img src="https://github.com/user-attachments/assets/9ae68c5d-b8a7-47b8-b2d2-ccca4929c6b3" alt="Movie detail page" width="48%" />
</p>

## Features

**Done**

- Popular movies on the home page, with infinite scroll
- Movie detail pages (`/movies/[id]`) with rating, runtime, genres, and more
- Cached TMDB responses, loading states, and custom 404 and error pages
- Sign up and sign in

**Planned**

- Sign out, and a protected dashboard
- Watchlist, and marking movies as watched
- Ratings and reviews
- Public profile page
- Movie search

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- [TMDB API](https://developer.themoviedb.org) for movie data
- Postgres on Neon + Drizzle ORM
- Custom email and password auth, written from scratch (no auth library), passwords hashed with bcrypt
- Deployed on Vercel, with preview deploys for every PR

## How I built it

I wrote the data fetching, caching, routing, API routes, and server logic myself. I used [Claude Code](https://claude.com/claude-code) as a pair programmer to handle most of the UI styling. Commits it helped with are marked as co-authored.

## Running locally

1. Get a free API read access token from [TMDB](https://www.themoviedb.org/settings/api).
2. Create a free Postgres database on [Neon](https://neon.tech) and copy its two connection strings: the direct one and the pooled one.
3. Create `.env.local` in the project root:

   ```bash
   TMDB_TOKEN=your_tmdb_read_access_token
   DATABASE_URL=your_neon_direct_connection_string
   DATABASE_URL_POOLED=your_neon_pooled_connection_string
   ```

4. Install, create the database tables, and run:

   ```bash
   npm install
   npx drizzle-kit migrate
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).
