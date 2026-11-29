# tunesync architecture

tunesync keeps a copy of any public playlist in your Spotify, updated once a day. The first use: Tomi's
girlfriend's Apple Music playlist, mirrored into Tomi's Spotify. Open source and self-hosted: each person
runs their own copy.

Visual map: https://claude.ai/artifact/K3isUfjoDWceV2EcPcKz8U

Status: design done, no code yet. Next: spikes (see the end).

## The pieces

| Piece | What it is | Job |
| --- | --- | --- |
| **Website** | Frontend on Vercel (framework not decided) | Add a mirror (dropdown: Apple Music / Spotify, paste a link). Show the "Couldn't match" list. |
| **Timer** | A Supabase scheduled job | Runs the sync function once a day. |
| **Sync function** | A Supabase server function | For each mirror: read the source, compare with the database, match songs, update the Spotify copy. |
| **Database** | Supabase (Postgres) | Mirrors, every song ever seen per mirror (added / unmatched / removed), and the Spotify refresh token. |
| **Scraper** | Code inside the sync function | Reads a public Apple Music playlist page. No login, no Apple developer account. |
| **Spotify** | Tomi's account, through the Web API | Search for matches, add and remove songs in the copy playlist. |

## Key words

- **Mirror:** one source playlist link + its copy playlist in your Spotify. You can have many.
- **Source:** the original playlist. Apple Music link in v1; Spotify link only if a spike shows it works.
- **Copy:** the playlist in your Spotify that tunesync keeps up to date.
- **Match:** finding the same song on Spotify. Scraped Apple songs have no ISRC (a global ID for a recording),
  so matching uses title + artist, with song length as the tiebreaker.

## How one song flows (she adds a song to her Apple Music playlist)

1. She adds "Crazy in Love (feat. JAŸ-Z)" in her Music app.
2. Once a day the Supabase timer runs the sync function. Nobody needs to be online.
3. The scraper downloads her public playlist page and reads the song list from the HTML (title, artist, length).
4. The database has no row for this song in this mirror, so it's new.
5. The function cleans the title ("feat.", special spellings), searches Spotify by title + artist, and uses
   the length to break ties.
6. It refreshes Tomi's Spotify login (saving the new refresh token if Spotify sends one), adds the song to
   the copy, and saves the row as `added`.

## When a song goes wrong

| Case | What happens |
| --- | --- |
| No match on Spotify | Row saved as `unmatched`. Shown on the website, retried every day, Tomi can pick the song by hand. |
| She removes the song | The next scrape doesn't see it, so it's removed from the copy (row: `removed`). |
| Tomi removes it from his copy | The row still says `added`, so tunesync treats it as handled and never re-adds it. |

## Ship and run

- **CI:** GitHub Actions runs type-check, lint and tests on every push.
- **CD:** push to `main` → Vercel rebuilds the website; GitHub Actions deploys the sync function to Supabase.
- **No Docker:** there is no server of our own to package. Docker only runs under Supabase local dev (`supabase start`).
- **Cost:** $0 (Supabase free tier, Vercel free tier, one daily run).

## Limits

- Spotify development mode: up to 5 Spotify users per app, and the app owner needs Premium. Only the person
  running tunesync logs into Spotify (1 slot). The source playlist's owner never logs in.
- Scraping is fragile: Apple can change its page at any time. The scraper must fail loudly if the song list is missing.

## Not proven yet (spikes)

- Can a Supabase server function scrape Apple's page from the cloud (not just from a PC)?
- Spotify's remove-items call.
- Can development mode read songs from someone else's public Spotify playlist?
