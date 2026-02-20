# ShareThatTune 🎵

A universal link service that bridges Spotify and Apple Music, allowing users to share music links that automatically redirect to their preferred streaming platform.

## The Core Idea

**The Problem:** When sharing music, you never know which streaming service your friend uses. Spotify links don't work for Apple Music users, and vice versa.

**The Solution:** ShareThatTune creates universal links that work for everyone.

### How It Works

1. **User pastes a link:**
   - A Spotify link (`https://open.spotify.com/track/...`)
   - Or an Apple Music link (`https://music.apple.com/.../song/...`)

2. **System processes it:**
   - Detects which platform the link is from
   - Extracts track metadata (artist, track name, album)
   - Searches the other platform's API for a matching track
   - Stores a pairing between both URLs

3. **Generates a universal link:**
   - `sharethattune.com/s/abc123`

4. **When someone visits:**
   - They see the track info and choose their preferred platform
   - They're redirected to Spotify or Apple Music accordingly
   - Clean, simple, shareable

### Market Validation

Services like Song.link, Linkfire, and Odesli already exist, which means:
- ✅ The problem is validated
- ✅ The market exists
- ✅ The bar is known
- ✅ You're building a well-scoped utility, not reinventing the wheel

## Technical Breakdown

### Step 1: Platform Identification

Parse incoming URLs to identify the platform:

- **Spotify:** `https://open.spotify.com/track/{id}`
- **Apple Music:** `https://music.apple.com/.../song/{id}`

Extract the track ID using regex parsing.

### Step 2: Metadata Extraction

**[Spotify Web API](https://developer.spotify.com/documentation/web-api):**
- Requires OAuth 2.0 (client credentials flow for read-only access)
- Endpoint: `GET /v1/tracks/{id}`
- Returns: track name, artist, album, cover art, etc.

**[Apple Music API](https://developer.apple.com/documentation/applemusicapi):**
- Requires a developer token (JWT-based)
- More complex authentication setup
- Endpoint: `GET /v1/catalog/{storefront}/songs/{id}`
- Returns: similar metadata structure

### Step 3: Cross-Platform Search

You can't directly convert IDs between platforms. Instead:

1. Extract track name + artist from source platform
2. Search the target platform's API with that query
3. Match the best result (fuzzy matching for edge cases)

**Edge Cases to Handle:**
- Remix vs. original versions
- Clean vs. explicit versions
- Live vs. studio recordings
- Regional availability differences
- Multiple artists/features

### Step 4: Data Storage

Store the pairing in a database:

```sql
CREATE TABLE track_pairs (
  id VARCHAR PRIMARY KEY,
  spotify_url VARCHAR,
  apple_url VARCHAR,
  track_name VARCHAR,
  artist VARCHAR,
  album VARCHAR,
  cover_image VARCHAR,
  created_at TIMESTAMP,
  visit_count INTEGER DEFAULT 0
);
```

**Benefits:**
- Cache results to avoid repeated API calls
- Track popularity/analytics
- Improve matching over time

### Step 5: Redirect Page

When someone visits `/s/abc123`:

1. Fetch the track pair from database
2. Display track art and metadata
3. Show platform options:
   - "Open in Spotify"
   - "Open in Apple Music"
4. Optional: Detect user agent and auto-suggest based on device (iOS → Apple Music, Android → Spotify)

## Stack Options

### Option 1: PHP/Laravel + Docker

**Stack:**
- **Framework:** [Laravel](https://laravel.com) 11+
- **Database:** [PostgreSQL](https://www.postgresql.org) with [Eloquent](https://laravel.com/docs/eloquent) ORM
- **Caching:** [Redis](https://redis.io)
- **HTTP Client:** [Guzzle](https://docs.guzzlephp.org)
- **OAuth:** [Laravel Socialite](https://laravel.com/docs/socialite) (Spotify) + custom Apple Music
- **Queue:** Laravel Queues with Redis

**Frontend:**
- [Laravel Blade](https://laravel.com/docs/blade) or [Inertia.js](https://inertiajs.com)
- [Tailwind CSS](https://tailwindcss.com)

**Deployment:**
- [Docker](https://www.docker.com) Compose for local dev
- Production: [Laravel Forge](https://forge.laravel.com), [DigitalOcean](https://www.digitalocean.com), or [AWS](https://aws.amazon.com)

**Why:**
- Mature ecosystem, great docs
- Built-in queue system for API rate limiting
- Docker for consistent environments

### Option 2: Python + FastAPI

**Backend:**
- **Framework:** [FastAPI](https://fastapi.tiangolo.com) (async, fast, auto-generated OpenAPI docs)
- **Database:** [PostgreSQL](https://www.postgresql.org) with [SQLAlchemy](https://www.sqlalchemy.org) 2.0 ORM (async)
- **Caching:** [Redis](https://redis.io) with [`aioredis`](https://aioredis.readthedocs.io) (async Redis client)
- **HTTP Client:** [`httpx`](https://www.python-httpx.org) (async HTTP library, perfect for concurrent API calls)
- **OAuth:** [`authlib`](https://authlib.org) (for Spotify OAuth)
- **JWT:** [`PyJWT`](https://pyjwt.readthedocs.io) (for Apple Music tokens)
- **Task Queue:** [Celery](https://docs.celeryq.dev) with Redis broker (for background jobs)

**Frontend:**
- **Framework:** [React](https://react.dev) with [Vite](https://vitejs.dev)
- **Styling:** [Tailwind CSS](https://tailwindcss.com)
- **Deployment:** 
  - **Hosting Suggestion:** [Fly.io](https://fly.io) or [Railway](https://railway.app) (both excellent for Python apps)
  - Fly.io offers global edge deployment, great for low latency
  - Railway provides simple git-based deployments with auto-scaling

**Why This Stack:**
- FastAPI's async support is perfect for I/O-heavy API integrations
- Strong typing with Pydantic models catches errors early
- Auto-generated API docs (Swagger/OpenAPI) are a huge win
- Python's ecosystem for music/audio APIs is solid
- Fly.io's edge deployment means fast redirects globally
- Railway's simplicity means less DevOps overhead

### Option 3: TypeScript Full-Stack

**Stack:**
- **Framework:** [Hono](https://hono.dev) or [Express.js](https://expressjs.com)
- **Database:** [PostgreSQL](https://www.postgresql.org) with [Prisma](https://www.prisma.io) ORM
- **Caching:** [Redis](https://redis.io) ([Upstash](https://upstash.com) for serverless)
- **HTTP Client:** Native `fetch` or [`undici`](https://undici.nodejs.org)
- **OAuth:** Custom or [`@spotify/web-api-node`](https://github.com/thelinmichael/spotify-web-api-node)
- **JWT:** [`jose`](https://github.com/panva/jose) or [`jsonwebtoken`](https://github.com/auth0/node-jsonwebtoken)
- **Validation:** [Zod](https://zod.dev)

**Frontend:**
- [React](https://react.dev) with [Vite](https://vitejs.dev)
- [Tailwind CSS](https://tailwindcss.com)

**Deployment:**
- [Railway](https://railway.app), [Fly.io](https://fly.io), or [Cloudflare Workers](https://workers.cloudflare.com)
- React can deploy to any static host or Node.js host

**Why:**
- Single language (TypeScript) across stack
- Prisma provides excellent type safety
- Shared types between frontend and backend

### Option 4: Bleeding Edge & Slightly Unhinged Stack 🔥

**Backend:**
- **Runtime:** [Bun](https://bun.sh) (JavaScript runtime written in Zig, faster than Node.js)
- **Framework:** [Elysia](https://elysiajs.com) (TypeScript framework built for Bun, inspired by FastAPI)
- **Database:** [Turso](https://turso.tech) (SQLite-compatible, globally distributed, edge-ready)
- **Caching:** [Cloudflare KV](https://developers.cloudflare.com/kv) or [Durable Objects](https://developers.cloudflare.com/durable-objects) (edge-native caching)
- **HTTP Client:** Native Bun `fetch` (it's fast, trust us)
- **OAuth:** Custom implementation (because why not)
- **JWT:** [`jose`](https://github.com/panva/jose) (works great with Bun)
- **TypeScript:** Full type safety with Bun's native TS support

**Frontend:**
- **Framework:** [Astro](https://astro.build) (islands architecture, minimal JS, perfect for redirect pages)
- **Styling:** [Tailwind CSS](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com) components
- **Deployment:** 
  - Backend: [Cloudflare Workers](https://workers.cloudflare.com) (edge functions, global distribution)
  - Frontend: [Cloudflare Pages](https://pages.cloudflare.com) (edge-hosted static site)

**Why This Stack (or Why Not):**
- Bun is ridiculously fast (written in Zig, uses JavaScriptCore)
- Elysia has FastAPI-like decorators but runs on the edge
- Turso gives you SQLite simplicity with global distribution
- Cloudflare Workers means your API runs at the edge (low latency worldwide)
- Astro's islands mean your redirect page loads instantly (minimal JS)
- This stack is **experimental** - you'll learn cutting-edge tech but might hit rough edges
- Perfect if you want to be on the bleeding edge and don't mind debugging new tools

**Trade-offs:**
- ⚠️ Bun is still relatively new (but production-ready)
- ⚠️ Elysia has a smaller community than Express/FastAPI
- ⚠️ Turso is great but different from traditional PostgreSQL
- ✅ But you'll learn the future of web development
- ✅ Edge computing means your app is fast everywhere
- ✅ You'll be ahead of the curve

## Getting Started

### Prerequisites

- [Spotify Developer Account](https://developer.spotify.com)
- [Apple Developer Account](https://developer.apple.com)
- [PostgreSQL](https://www.postgresql.org) database
- [Redis](https://redis.io) (for caching)

## Roadmap

- [ ] Basic URL parsing and platform detection
- [ ] Spotify API integration
- [ ] Apple Music API integration
- [ ] Cross-platform search and matching
- [ ] Database schema and storage
- [ ] Universal link generation
- [ ] Redirect page with platform selection
- [ ] User agent detection for smart suggestions
- [ ] Analytics and visit tracking
- [ ] Rate limiting and caching
- [ ] Error handling and edge cases
- [ ] Deployment and domain setup

## Contributing

This is a collaborative project. Feel free to:
- Open issues for bugs or feature requests
- Submit pull requests
- Suggest improvements to the architecture

## License

MIT License - feel free to use this for learning or building your own version!

---

**Built with ❤️ for music lovers who want to share without platform barriers.**
