# Music Studio — Engineering Walkthrough

A medium-level visual tour of **Music Studio** running live over **56,312 YouTube Music plays**, **143 playlists**, **8,562 locker uploads**, and **875 MusicBrainz artist DNA profiles**.

- **Stack**: Python 3.13 (`http.server`, stdlib `sqlite3`), `ytmusicapi` (0-quota reads & pre-flight playability remap), YouTube Data API v3 (`ytid`-only writes + daily quota tracker), vanilla ES frontend + HTML5 Canvas + lightweight inline SVGs.
- **3-Mode Shell**: **Atlas** *(read-only, also powers Spotify family mode)* · **DJ** *(Magic Mix, Rediscover, New Finds)* · **Library** *(Playlists + Health, Entries, Uploads, Dry-Run Diffs)*.
- **Interactive 16:9 Slide Deck**: [`index.html`](index.html) *(open locally in any browser or enable GitHub Pages on `/docs` for a live presenter URL; `Cmd+P` exports a 16:9 PDF)*

---

## 1. ATLAS · OVERVIEW — 3-Mode Shell + Artist Trajectories & SXSW Discovery Waves

Music Studio splits 14 former tabs into three focused modes (Atlas, DJ, Library). Overview opens on a single-screen lightweight report: 12-month ascendant/steady/faded sparklines, mood shifts, and automatic monthly discovery-wave detection that surfaces annual SXSW research bursts without reading a single playlist name.

![3-Mode Shell + Artist Trajectories & SXSW Discovery Waves](slides/01_overview_trends.png)

- **(1)** 3-Mode Switcher (Atlas · DJ · Library) — scopes chrome & hides YTM writes in Atlas
- **(2)** Fixed Overview sub-bar — zero-jump switching across Trends, Rhythm & Top Played
- **(3)** Last-12m vs prior baseline lift · sparklines mark peak year (clickable to Artist Dossier)
- **(4)** Auto-detected Discovery Waves — Apr '23 (579), Mar '24 (466), Mar–Apr '25 (573) SXSW spikes

---

## 2. ATLAS · OVERVIEW — Circadian Rhythm Heatmap, Loyalty Sparklines & MusicBrainz DNA

Computed over all 45,172 non-skipped plays (never restricted to playlist songs). Dot area encodes Day × Hour intensity, paired with Pareto concentration KPIs, top-30 artist sparklines, and cached MusicBrainz genre/country breakdowns (875 enriched artists).

![Circadian Rhythm Heatmap, Loyalty Sparklines & MusicBrainz DNA](slides/02_overview_insights.png)

- **(1)** Full-history Pareto KPIs — unified on discovery_history.db (28ms query via Python dict join)
- **(2)** 7×24 Lightweight Rhythm Heatmap — clear weekday 9a–3p deep-work peak vs lighter weekends
- **(3)** Top 30 loyalty sparklines — blue dot = peak year; click any artist for full Dossier

---

## 3. ATLAS · MOOD MAP — Circadian Mood Slices + Rolling Time-Window Scrubber

Groups listening into 6 behavioral moods (Morning, Workday Focus, Afternoon, Evening Wind-Down, Late Night, Weekend Sessions). Instead of arbitrary calendar years, a rolling window selector (3m–24m) and month scrubber let you watch taste & mood-share deltas evolve smoothly.

![Circadian Mood Slices + Rolling Time-Window Scrubber](slides/03_mood_map.png)

- **(1)** Rolling window widths (All · 3m–24m) + live month range scrubber
- **(2)** 6 circadian mood cards — trend pills recalculate dynamically for whichever time slice is active
- **(3)** Trend & Cadence classifier — separates One-Off Spins from true Sporadic Deep-Dives

---

## 4. ATLAS · ARTIST ORBIT — Hyperbolic Co-Listening Graph + MusicBrainz DNA Overlay

A Poincaré-disk canvas mapping artists played within ±15 minutes of each other. Clicking any node smoothly Möbius-transforms it to the origin. Toggling the MusicBrainz DNA Overlay colors nodes by genre family, flags cross-genre bridges (dashed amber), and surfaces predicted sonic twins.

![Hyperbolic Co-Listening Graph + MusicBrainz DNA Overlay](slides/04_artist_orbit.png)

- **(1)** Toggleable MusicBrainz DNA Overlay — redraws genre rings, bridges & sonic twins live
- **(2)** High-contrast genre legend & cross-genre bridge count (13 bridges around Jon Hopkins)
- **(3)** Poincaré disk (HTML5 Canvas) — click any node to glide to center; click edge for co-play log
- **(4)** 1-click export: Copy YTM URLs, Soundiiz CSV, or jump straight to Artist Dossier

---

## 5. ATLAS · DRILL-DOWN — Artist Dossier & Track-Lifecycle Rug Plot

Every artist link across Atlas, DJ, and Library drills into a single lightweight dossier: MusicBrainz origin/energy DNA, total span, co-listening neighbors, and a full track-lifecycle rug plot where amber ticks highlight 7-day binge bursts (drag-to-scrub filters co-listening neighbors by date).

![Artist Dossier & Track-Lifecycle Rug Plot](slides/05_artist_dossier.png)

- **(1)** Context-preserving Back breadcrumb — returns cleanly to previous workspace via history.back()
- **(2)** Cross-view pivots: open on YTM, re-center Artist Orbit, or filter Play Log / All Tracks
- **(3)** Track-Lifecycle Rug Plot — 67 plays of 'Says' across 2021–2026; amber ticks = 7-day binge bursts

---

## 6. ATLAS · PLAY LOG — Full Play Log with Chronological Date Filters & Smart Search

Direct SQL-backed query stream over 44,869 non-skipped music plays. Supports smart search syntax (artist:, album:, -exclude, /regex/), preset + custom date pickers, ±15-play session Context drill-down, and global Exact vs Days Ago date toggling.

![Full Play Log with Chronological Date Filters & Smart Search](slides/06_play_log.png)

- **(1)** Context-aware filter box ( / ) — only appears on filterable views; preserves per-view queries
- **(2)** Global Dates toggle — flips YYYY-MM-DD ↔ Days Ago live across every table in the app
- **(3)** Chronological presets (7d/30d/90d/Year) + theme-aware calendar pickers filter SQL before LIMIT
- **(4)** Exact SQL COUNT(*) status readout: '2,000 rows (of 44,869)' — never stale across views

---

## 7. ATLAS · PLAY LOG — Listening Sessions: Album Spins, Deep-Dives & Obsessions

Inside Play Log's mode dropdown (no extra sidebar clutter), Music Studio collapses raw timestamps into 1,324 consecutive artist runs (≥5 tracks in a row, ≤20m gap) and 48 short-term Obsessions (25+ plays in ≤21d), plus your peak binge season (Fall) and hour (Mon 12p).

![Listening Sessions: Album Spins, Deep-Dives & Obsessions](slides/07_spins_deepdives.png)

- **(1)** Mode switcher (Chronological · Spins & Deep-Dives · Obsessions) + run-type filter pills
- **(2)** Detected binge rhythm summary: 1,324 runs · 48 obsessions · Peak: Fall (Aug–Oct), Mon 12p
- **(3)** Behavioral taxonomy distinguishes single-sitting Album Spins from multi-day Recurring Deep-Dives

---

## 8. DJ · MAGIC MIX — Continuity-Aware Personal Radio + 1-Click YTM Publish

Generates Pandora-paced playlists (Core + Rediscover + New Find) anchored to a 1-hop co-listening sonic pocket, tuned with MusicBrainz energy/genre similarity, a 30-day recency guard, max-2 tracks per artist, and a 4-track cooldown. Pre-flight checks playability at 0 quota and auto-remaps rotated Art Track IDs.

![Continuity-Aware Personal Radio + 1-Click YTM Publish](slides/08_magic_mix.png)

- **(1)** Auto-detected circadian mood + target length (+15% skip slack) + Comfort/Balanced/Adventurous
- **(2)** Inline Dry-Run toggle right beside Publish — zero-quota ytmusicapi pre-flight remaps stale ytids
- **(3)** Pandora bucket pacing (Core · Rediscover · New Find) + manual '×' track removal before publishing

---

## 9. DJ · DISCOVERY — New Finds — Unlisted Favorites Ranked by Behavioral Signal

Surfaces artists, albums, and tracks you finish repeatedly in YouTube Music radio/autoplay but never saved into any playlist. Ranked by Finished × Completion % + Track Breadth + Co-Listening Adjacency, with Dormant recency filters and 1-click Like.

![New Finds — Unlisted Favorites Ranked by Behavioral Signal](slides/09_new_finds.png)

- **(1)** Slice by Artist / Album / Track, New vs Known Artists, Dormancy (90d–1y+), and finish floor
- **(2)** High-completion unlisted staples surfaced automatically (e.g., Ólafur Arnalds 96% fin, 120 tracks)

---

## 10. LIBRARY · CRATE & WRITES — Playlists with Folded-In Health, Scoped Sync & Safe Dry-Run Diffs

All write-capable YTM playlist tooling lives cleanly inside Library: Playlist Health (Active / Warm / Dormant / Never Played) is folded directly into the grid, Sync Playlist List & Append Lists sit directly over the collection, and every mutation previews diffs and daily quota cost (10k units/day) before touching YouTube.

![Playlists with Folded-In Health, Scoped Sync & Safe Dry-Run Diffs](slides/10_library_playlists.png)

- **(1)** Playlist Health folded into Playlists (44 Active · 24 Warm · 47 Dormant · 28 Never) — sortable & filterable
- **(2)** Scoped collection actions — clearly separated from single-playlist 'Sync Tracks' & 'Edit Metadata…'
- **(3)** Library-scoped Dry-Run toggle + live Diff preview drawer + YouTube Data API v3 daily quota tracker

---
