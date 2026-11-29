# tunesync decisions

Each decision: what we chose, what we rejected, and why. Newest changes are noted with a date.

## Product

**Self-hostable open source, not a public multi-user site** (2026-11-28)

- Rejected: one public website where anyone logs in with Spotify.
- Why: Spotify development mode allows up to 5 Spotify users per app. Public access (extended quota) is only for
  organizations: a registered business, a launched service and at least 250k monthly active users (Spotify's
  quota-modes page, checked 2026-11-28). So each person clones the repo and makes their own Spotify developer
  app with their own 5 slots (they need Premium).
- Allowed: Spotify's Developer Policy (III.9) permits moving "the metadata of the user's playlists to another service".

**A separate project from sosu** (2026-11-28)

- Rejected: building this inside sosu.
- Why: sosu is a two-person car app. tunesync is a standing copy that updates by itself, simple enough to
  learn on hands-on. Code is written fresh, not copied from sosu.

**Many mirrors, any public link, in v1** (2026-11-28)

- Rejected: only her one playlist.
- Why: cheap to add. A mirrors list in the database, and the timer loops over it. Spotify links as a source only if a spike shows dev mode can read them.

**v1 is one way: source → your Spotify** (2026-11-28)

- Rejected: both ways in v1 (your Spotify → her Apple Music).
- Why: writing to Apple Music needs the paid Apple Developer Program and MusicKit sign-in. That is the first thing after v1.

## Reading the source

**Scrape the public Apple Music page** (2026-11-28)

- Rejected (for v1): the official Apple Music API.
- Why: it needs the paid Apple Developer Program. Scraping needs no login and no account. The playlist owner
  never logs in. Cost: no ISRC, and Apple can change the page.

## Sync

**Once a day** (2026-11-28)

- Rejected: every 15 minutes or every hour.
- Why: neither Apple nor Spotify announces new songs, so tunesync has to check on a timer. Daily is fresh enough
  and keeps the free tier easy.

**Supabase scheduled job + server function** (2026-11-28)

- Rejected: a GitHub Actions timer.
- Why: Spotify can return a new refresh token when you refresh, and it must be saved. That is easy in a database
  and awkward in GitHub secrets. Supabase is also the stack Tomi is learning for sosu.

## Songs that go wrong

**Unmatched → "Couldn't match" list** (2026-11-28)

- Why: don't guess a wrong song. Retry daily (Spotify adds songs later) and let Tomi pick by hand.

**Her removes mirror; his removes stay gone** (2026-11-28)

- Why: a mirror should match the original. But if Tomi deletes a song from his copy, tunesync must not fight him,
  so the database remembers every handled song and never re-adds it.

## Ship

**CI with GitHub Actions, CD with Vercel + Supabase deploy** (2026-11-28)

- Why: checks on every push; pushing to `main` puts the website and the function live with no manual steps.

**No Docker** (2026-11-28)

- Rejected: a Dockerfile for the site.
- Why: Vercel serves the built files and Supabase runs the function, so there's no server of our own to package.
  A self-host `docker compose` might come after v1.
