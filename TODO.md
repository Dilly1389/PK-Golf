# PK Golf — TODO

## Scoring & setup

- **"Everyone scores their own round" mode — shipped, not a TODO item**, kept here only as a note that the description below is stale. The mode toggle on New Round ("One device scores everyone" vs "Everyone scores their own") exists (`scoringMode`), with its own `markOthersEnabled` option. Still open from the original idea: no QR code for the scoring link yet.

- **Solo (1-player) round.** Flagged 2026-12-03 — every round today needs at least 3-4 player slots (`MODE_PLAYER_COUNT`/`playerCountForMode`), even stroke/stableford for someone playing completely alone. Deferred on purpose for now. Would need its own minimum-player-count path (or a dedicated "Solo" mode) rather than forcing 3 placeholder "Player 2/3/4" slots nobody uses.

- **Handicap system.** Golfer profiles (`golfers/{uid}`) have a `handicap` field, but it's just a manually-typed number on the Account page right now — no real handicap calculation/tracking. Design this properly later (how it's computed/updated, whether it pulls from round scores). Deferred on purpose (2026-10-26) to keep sign-up simple for now.

- **Scoring format needs correcting for tournaments.** Flagged 2026-11-23 — something about how the Scoring format panel (the 8 game modes) interacts with tournaments/multiple fourballs isn't right. Not detailed yet; needs Ruan to spell out the actual problem before this is actionable.

- **Player stats (driving distance, putts, etc.).** Flagged 2026-11-24 — solo scoring's Mark shot/Track putt already captures distance/club/lie per shot (`shots` array on each score doc), but nothing reads it back except the current hole's little chip row. Deliberately deferred: (1) fix first — tapping a score chip and shot-tracking both write the same `grossStrokes` field and can silently overwrite each other, so stats built on that data could be wrong; (2) no signal yet that people actually use shot-tracking enough to make stats worth showing. Revisit once usage shows up and the score-conflict is fixed, not before.

## Friends & notifications

- **Friends list — shipped, not a TODO item.** Email search, request/accept flow and the Friends screen (off Account) all exist. New Round's player fields got their "pick from friends" option on 2026-12-03, which links that player doc to the friend's real account (`golferUid`) instead of just a text string — and is what the scoring link's Player-mode-vs-Marker-mode split (same date) is built on: a `golferUid`-linked player auto-switches to their own scorecard on open, a plain-text guest stays on the marker flow with no self-claim option.

- **Push notifications** (e.g. "you were added to a fourball"). Depends on the friends list existing first.
  - One-time setup: generate a VAPID key pair.
  - Client: request notification permission, subscribe via the service worker (`sw.js` already exists), store the subscription in Firestore per user.
  - **New backend piece required** — a browser can't push to another device directly; sending needs a server holding the VAPID private key. A small Cloudflare Worker endpoint, same pattern as PK Vote/PK Chess already use.
  - `sw.js` needs a `push` event handler added to actually display the notification when it arrives.

## Courses & GPS

- **GPS distance/map feature.** Tee/green yardage like other golf apps. OSM has ~56 SA courses with full 18-hole GPS mapping; plan was OSM where mapped, plus players dropping their own tee/green pins stored in Firestore where it isn't. **Firestore rules need tightening first** — currently open to anyone with the app key (confirmed 2026-10-16) — before storing any player-added location data there.
- **Meters-converted yardage on the scoring screen.** GolfCore gives yardage in yards per hole per tee; SA uses metric. Nothing converts/displays this yet — cached in Firestore but not shown anywhere in the UI.
- **National course import.** Only Gauteng's 67 courses were bulk-imported from GolfCore so far (2026-11-03); other provinces deferred to avoid burning the free-tier monthly quota in one run. Re-run the same paced-import approach for more provinces when it's worth the quota.
- **Time-sensitive: GolfCore API key.** The GolfCore course-search API moves off its free keyless tier on **2026-12-04** — needs a developer account + API key at golfcore.org before then, or course search in New Round breaks. The account creation itself is on Ruan, not something Claude can do.

## Desktop

- Desktop sidebar dashboard (Home, History, New Round, Account, Competition/Standings) shipped 2026-11-07 — done, not a TODO item, kept here only as a note that the earlier "scope still open" framing is stale.
