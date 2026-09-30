# BLOOM RUN, NYC Taxi Edition

A playable NEW YORKERS game by **MLow**. Drive the art taxi through all five boroughs
in twenty levels. Every New Yorker who sees the rooftop sign is an impression.
Collect the seven Blossoms, trigger Bloom Mode, take over Times Square.

Also playable at **https://n3wyorkers.com/bloomrun**.

## Version 6 (2026-09-30)

- Sound, made in the browser so the file still makes no requests: an engine that follows your
  speed, Blossoms that climb a scale as you chain them, and a sound for every close call, count,
  relic, fare, green wave, crash and clear. Mute with M or the SND button.
- The census New Yorkers are their paintings now: round portrait tokens with a gold bezel on the
  curb, the whole painting on the count card and in Your Census, wheatpasted prints on the walls.
- A drawn street: shaded cars with glass and lamps, hydrants, mailboxes, litter baskets, Citi
  Bikes, benches, zebra crosswalks, asphalt, curbs, building shade, pedestrians seen from above,
  and a vignette and sky grade per level.
- Hit stop on crashes, slow motion on close calls, a rolling score, and a new move: Thread the
  needle, a close call on one side then the other.

## Version 4 (2026-09-29)

- Eight lives and a calmer street; traffic lights with cross traffic and a brake; close calls and
  green waves; twenty levels (Wall Street, Lower East Side, Jackson Heights, Rockaway Beach added).
- Challenge a friend: every run is seeded and the link replays the same traffic with your score
  as the target. Missions, a driver rank, a bank of fares for upgrades, a daily streak.
- On a wide screen the game plays inside an arcade cabinet in a NEW YORKERS arcade.

## Version 3 (2026-09-29)

- Sixteen levels through all five boroughs, adding DUMBO, Williamsburg, Coney Island,
  Astoria, Flushing, the Bronx at 161st Street, Arthur Avenue and St. George, plus a
  secret level. Rain and snow, the 7 train's el, gulls, food trucks and a ferry clock.
- The 112 census New Yorkers (stickers in v3 to v5, their paintings from v6) stand on the curb of the block nearest where they
  live; pass close to count them into Your Census. One relic per level from the NEW
  YORKERS object expansion, low poly street props on the sidewalks, and the Open Eye
  Flower power up.
- Three stars per level (clear, score, a level challenge), a garage of seven wraps, a
  daily route everyone drives with the same traffic, a saveable share card, honk, and ten
  hidden sightings.

## Version 2 (2026-09-29)

- Eight levels on the route: SoHo, Canal Street, Flatiron, Midtown Rush, Times
  Square, Central Park South, Harlem 125th Street, Brooklyn Bridge. Each has its
  own street, light and hazards (delivery bikes, road work, manhole steam,
  stopping buses, carriages, potholes, jaywalkers, river wind). Stars per level,
  saved progress, level select, and an endless mode after level 4.
- The fLOWers are MLow's seven Blossom icons, drawn as vectors from the brand SVGs.
  Collect all seven in a level for a full garden bonus.
- NEW YORKERS branding: the N3W YORKERS lockups on the title and the Times Square
  billboards, the site's fonts embedded, and the Pigeon, NO. 0000.
- Faster: sprites drawn once, scrolling street tiles, capped particles, and a
  quality governor for slow devices. Pauses when hidden.

**Where the source lives.** `MLOW_Bloom_Run_NFT.html` is a build output. It is
edited as `_build/bloomrun/src/game.src.html` in the NEW YORKERS site repository
and compiled by `_build/build_bloomrun.py`, which inlines every image, font and
icon. Edit there and copy the built file here; hand edits to the file in this
repo will be overwritten by the next build.

## Files

| File | Role |
|------|------|
| `MLOW_Bloom_Run_NFT.html` | The game. **Fully self-contained**: all art and fonts are embedded as base64, zero external requests. This is the canonical NFT artifact (pin this exact file to IPFS). |
| `index.html` | The page you tweet. Holds the `twitter:player` card meta tags that make the game embed inside an X post. |
| `bloomrun_poster_16x9.png` | 1200×675 preview image used by the card (`twitter:image` / `og:image`). |
| `.nojekyll` | Tells static hosts to serve files verbatim. |

## Live URL

Card + game are served from **https://bloomrun.mlow.xyz/**

- Tweet `https://bloomrun.mlow.xyz/` (the bare folder = `index.html`).
- X scrapes the player meta tags and embeds the game in the timeline.

## Hosting: GitHub Pages on a custom subdomain

Served by GitHub Pages (`main` / root) on the custom domain in the `CNAME` file:

```
https://bloomrun.mlow.xyz/                        -> index.html (tweet this)
https://bloomrun.mlow.xyz/MLOW_Bloom_Run_NFT.html -> the game (embedded by X)
https://bloomrun.mlow.xyz/bloomrun_poster_16x9.png -> preview image
```

DNS (in Squarespace): a `CNAME` record `bloomrun` pointing at `0xmlow.github.io`.
GitHub auto-provisions the HTTPS cert once that record resolves.

### Short link: mlow.xyz/bloomrun
Squarespace, then Settings, Advanced, URL Mappings:
`/bloomrun -> https://bloomrun.mlow.xyz/ 301`. X follows the redirect and reads
the card from the subdomain.

### Twitter / X checklist
- **Serve over HTTPS** (X requires it for player cards).
- The host must **not** send `X-Frame-Options: DENY` or a restrictive
  `Content-Security-Policy: frame-ancestors` on these files, or the embed renders
  blank. (GitHub Pages / Netlify defaults are fine; check your own server.)
- **Validate before posting:** paste `https://bloomrun.mlow.xyz/` into a DM to
  yourself: the card preview renders there without posting publicly.
- **Cache busting:** if you tweeted a broken link earlier, X cached the failure.
  Append `?v=2` to force a fresh scrape.

## As an NFT

`MLOW_Bloom_Run_NFT.html` needs no server: it runs from a single file. For the
mint, pin **that exact file** to IPFS and use the IPFS URI as the token's
`animation_url`. Set `external_url` to `https://bloomrun.mlow.xyz/` so the
marketplace links back to the playable card.
