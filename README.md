# CineHive Ad Blocklist

Filter list for [cinehive.watch](https://cinehive.watch) that blocks:

- The invisible full-page **popunder layer** that hijacks your first click
- **In-player overlay ads** — fake robot checks, bonus modals, phone-cleaner dialogs, and the **QR-code ad gate**
- **Ad redirect chains** (casino, adult-cam, fake-news and forex landing pages)

Built from live scans of the site on 2026-12-10. The rules target the ad system's fingerprints (not just today's domains), so they keep working as ad domains rotate.

## Subscribe (recommended)

**uBlock Origin:** Dashboard → Filter lists → Import → paste this URL:

```
https://raw.githubusercontent.com/new-meta-monkey/cinehive-adblock/main/cinehive-adblock-filters.txt
```

**AdGuard:** Settings → Filters → Custom filters → Add custom filter → paste the same URL.

**Brave:** Settings → Shields → Content filtering → Add custom filter list → paste the same URL.

## Other formats

| File | Use |
|---|---|
| `cinehive-adblock-filters.txt` | uBlock Origin / AdGuard / Brave filter rules (network + cosmetic) |
| `cinehive-adblock-domains.txt` | Plain domain list for DNS blockers and apps |
| `cinehive-adblock-hosts.txt` | Hosts-file format |

## Tips

- On cinehive.watch, **Server 2 (vidy.st)** is the cleanest player — no ads observed.
- If an overlay ever slips through, the small **×** at the top-right closes it. Never scan a QR code shown by the player.
- Ad domains rotate. If ads return, open an issue or check back for an updated list.

## Full scan report

[`cinehive-final-report.md`](cinehive-final-report.md) — the complete URL map, blocker analysis, player-server health, and ad-domain evidence from two live scans on 2026-12-10.

## License

MIT — share freely.
