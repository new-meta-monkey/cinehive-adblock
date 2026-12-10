# cinehive.watch — FINAL REPORT (two scans, 2026-12-10)

Scan 1: 14:03–14:15 IST. Scan 2 (verification): 14:37–14:43 IST. No account created, nothing downloaded, no QR code scanned, no ad content clicked.

## Possible URLs (verified in both scans, unchanged)

| URL | What it is |
|---|---|
| https://cinehive.watch/ | Homepage: search, Trending, Recently Added Movies/TV, filter grid |
| https://cinehive.watch/#discover | Filter-grid anchor (footer Movies/Series both land here) |
| https://cinehive.watch/movie/<TMDB-id>/ | Movie page + player (Servers 1–5) |
| https://cinehive.watch/serie/<TMDB-id>-<season>-<episode>/ | Series episode page |
| https://cinehive.watch/serie/<TMDB-id>/ | Series overview variant |
| https://cinehive.watch/search/?userinput=<query> | Search results |
| https://cinehive.watch/search/ | Bare search page (no search box — dead end) |
| https://cinehive.watch/donation/ | Donation landing |
| https://cinehive.watch/donation/crypto/ | Crypto tip page (XMR/BTC/DOGE/LTC) |
| https://cinehive.watch/sitemap.xml | 4,001 URLs (2,000 movies + 2,000 series) |
| https://cinehive.watch/robots.txt | Allow all + sitemap pointer |
| Login / Sign Up | In-page modal only — no /login URL exists |

### Player servers (health across both scans)

| Server | Embed | Movie | TV | Ads |
|---|---|---|---|---|
| 1 | play.xpass.top | Plays (after popunder + overlay dismissal) | 404 in scan 2 | Popunder layer + cycling overlays |
| 2 | vidy.st | **Plays clean** | **Plays clean** | **None observed — recommended** |
| 3 | vidsrc.mov → vidsrc.sh → stellarconductornexus.com | Fails (play button stays covered) | — | Popunder layer + overlays |
| 4 | www.2embed.cc → vidsrc.buzz | Fails (hangs at "Connecting to VidSrc Stream") | — | Popunder layer (new domain in scan 2) |
| 5 | moviesapi.club / NontonGo.win → vidnest.fun | Dead (DNS gone) | Plays, slow | None observed on TV chain |

## Blockers (unchanged in scan 2)

- **Popunder layer**: invisible full-area ad link covers player + Server buttons; first click opens an ad tab; layer re-injects after use.
- **In-player overlays** (Servers 1, 3, 4): fake robot check, bonus countdown, phone-cleaner, gift box, dafabet push, APK banner — and the QR gate on some devices/regions. Small × closes every one; waiting never does. New overlays return every ~30–60s and pause playback.
- **Dead/hung providers**: Server 5 movie (DNS-dead), Server 3 (never starts), Server 4 (hangs), TV Server 1 (404).
- **Login walls**: Favorites and Comments need an account; browsing/playback do not.
- **Weak search**: people mixed into TV results; bare /search/ has no search box.
- **Slow first paint**: skeletons / "No results found" for several seconds.
- No site-level CAPTCHA, geo block, or cookie banner.

## Ad domains — final combined list

| Domain | Role | Seen |
|---|---|---|
| interlinecustomroofingllc.com | Popunder layer (in-player) | Both scans |
| unfortunatelyejectinflected.com | Popunder layer (Server 4) | Scan 2 (new) |
| zoologyfibre.com | Popunder layer (homepage) | Scan 1 only |
| workdeadlinededicate.com | Popunder layer (movie page) | Scan 1 only |
| abadit5rckd.com | Redirect chain | Scan 1 only |
| cardiaccrystaleternity.com | Redirect chain (fingerprinting) | Scan 1 only |
| omg10.com | Redirect chain | Scan 1 only |
| livesex.com / crt.livesex.com | Popunder destination (adult cam) | Scan 2 (new) |
| one-vv5745.com | Popunder destination (casino) | Scan 2 (new) |
| digital-network-hub.com | Popunder destination (fake news) | Scan 2 (new) |
| adplox.com | Ad link in 2embed UI | Scan 2 (new) |
| moviesapi.club | Dead Server 5 provider | Both scans |

Fingerprints (stable across scans — the filter rules target these, so domain rotation is covered):
- Popunder anchors: id `lk` + random chars, URL contains `sub3=invoke_layer`.
- Overlay slot: iframe id/class `container-<40-hex>`, no src — the QR gate renders here. Rule: `##iframe[id^="container-"]`.

## Config files

- `cinehive-adblock-filters.txt` — uBlock/AdGuard rules (network + cosmetic). Best option.
- `cinehive-adblock-domains.txt` — plain domain list for app blocklists.
- `cinehive-adblock-hosts.txt` — hosts format.
