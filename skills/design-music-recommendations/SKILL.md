---
name: design-music-recommendations
description: "Design a scalable music or content recommendation system (Spotify-style) across 4 levels: implicit behavioral signals (30 s play rule, skips, likes) into an async event queue, collaborative filtering + playlist-title NLP context layers, audio-feature analysis to solve Cold Start on zero-play tracks, and catalog licensing/rights constraints. Use whenever the user is designing a recommendation engine, preparing a Spotify algorithm system design, solving item cold start, or planning event telemetry for personalization."
license: MIT
compatibility: "No external dependencies required. Works with Claude Code, Codex, Cursor, OpenCode, and Antigravity."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/design-music-recommendations
  install: npx skills add OmarAlex24/skills --skill design-music-recommendations
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: spotify, system-design, recommendations, collaborative-filtering, nlp, cold-start, event-queue, ml, backend
  date: "2026-12-02"
  video: "022-spotify-desde-cero-2"
  description_es: "Diseña paso a paso un sistema de recomendaciones musicales tipo Spotify en 4 niveles: señales reales (escuchar, saltar, me gusta + regla de 30 s) a una cola de eventos, capas de filtrado colaborativo y contexto por títulos de listas, análisis de sonido para resolver Cold Start en canciones nuevas y la restricción real de licencias."
  summary_es: "Arquitectura en 4 niveles para un motor de recomendaciones tipo Spotify: cola de eventos, filtrado colaborativo, contexto NLP, Cold Start por audio y licencias."
---

# Design a Music Recommendation System (4 Levels, Spotify-Style)

Help developers design or audit a recommendation engine ("the Brain" that pairs with `design-audio-streaming`'s "Engine") step by step across four production levels: **Behavioral Event Capture**, **Collaborative + Contextual Layers**, **Content-Based Cold Start**, and **Catalog Licensing Reality**.

> **Language rule (mandatory):** Always match the language the user is speaking in (for example, reply, interview, and write diagrams/checklists in Spanish if the user writes in Spanish). Keep technical terms (`Collaborative Filtering`, `NLP`, `Cold Start`, `Pub/Sub`, `Kafka`, `embeddings`, `EndSong`) accurate.

> **Honesty rule (mandatory):** Separate **standard design choices** from **publicly documented Spotify facts** (and mark what is confirmed in production vs. published only as research). Never invent latency numbers, similarity percentages, or undocumented "skip penalty points".

---

## Step 1: Scope the Recommendation Problem (4 Quick Questions)

Inspect the repository first (or ask only what is missing):

1. **Item & catalog type:** Songs, podcasts, videos, articles, or products — and how fast do brand-new items arrive with zero usage history?
2. **Interaction signals available:** What implicit actions can the client observe (play duration, early skips, likes/saves, searches, playlist additions)?
3. **Freshness vs. batch budget:** Do recommendations need near-real-time session adaptation, hourly/daily batch re-ranking, or both?
4. **Content availability / rights:** Is the catalog user-generated, owned outright, or licensed from third-party rights holders?

---

## Step 2: Build the Architecture Across 4 Levels

Walk the user (or their codebase) through each level and verify every boundary before moving up.

### Level 1 — Capture Implicit Signals Into an Async Event Queue

- **Optimize around real in-app behavior, not just signup questionnaires.** Actions like **listening, skipping, saving/liking (`Liked Songs` / `Your Library`), and searching** are the richest taste signals (Spotify's *Understanding Recommendations* describes these in-app actions as *"the most important input"*).
- **Define a clean completion / stream threshold:** Set an explicit minimum play threshold so accidental taps or immediate skips do not pollute stream counts. *(Published fact: Spotify for Artists counts a stream once a listener plays a track for **at least 30 seconds**. Note honestly: Spotify documents that skips inform taste and `< 30 s` does not count as a stream, without publishing a fixed "minus points" penalty formula.)*
- **Buffer telemetry asynchronously in an event queue:** Never block audio playback on analytics or ML writes. Emit structured playback events (e.g., `play_started`, `track_skipped`, `track_liked`, `track_completed`) in the background into a durable queue/bus (e.g., Kafka, Cloud Pub/Sub, Kinesis). *(Reference: Spotify Engineering 2019 described `EndSong` events delivered via Cloud Pub/Sub and partitioned hourly.)*

### Level 2 — Combine Collaborative Filtering + Contextual / NLP Signals

- **Layer 1 — Collaborative Filtering (playlist & listening co-occurrence):** Compare playlists and listening histories across users to learn track embeddings from behavioral proximity. If two listeners share several tracks across playlists, surface the tracks one hasn't heard yet. *(Confirmed in production: Spotify Research, RecSys 2025, describes a collaborative encoder trained on playlist co-occurrence deployed in production.)*
- **Layer 2 — Contextual / NLP Signals (playlist titles & metadata):** Extract mood and situational context (`sad`, `chill`, `happy`, `workout`, `focus`) from user-created playlist titles and descriptions where a track frequently co-occurs. This tells the ranker *when* a track fits a mood, not just *who* played it. *(Honest attribution: Spotify Research published ICWSM 2022 research deriving mood relationships from playlist titles and descriptions — treat it as a strong design pattern backed by research, not as a confirmed standalone production service.)*

### Level 3 — Solve Cold Start Directly From Audio Features

- **Why collaborative filtering alone fails on new releases:** When a track has **`0 plays` and empty history**, co-occurrence matrices have no signal — new and niche tracks never get recommended (**the Cold Start problem**).
- **Layer 3 — Audio-Content Encoder:** Extract acoustic embeddings directly from the raw audio waveform/spectrogram (tempo, timbre, spectral patterns, instrumentation) to place a brand-new track near acoustically similar songs and match it to listeners who enjoy that sound — before a single historical play exists. *(References: Sander Dieleman 2014 on solving music cold start with raw-audio deep learning; Spotify Research 2025 confirms an audio encoder learning embeddings directly from audio features is deployed in production alongside collaborative representations.)*
- **Note on new-user cold start:** Pair audio embeddings with lightweight onboarding/editorial seeds or real-time session signals so brand-new users also get useful recommendations on their first session.

### Level 4 — The Non-Engineering Bottleneck (Licensing & Catalog Reality)

- **Architecture alone is not a music business.** Even with a complete **Engine** (`design-audio-streaming`: object storage buckets, cached API, presigned URLs, Multi-CDN, encrypted playback) and **Brain** (event queue + 3 recommendation layers), a streaming app cannot compete without **third-party licenses from record labels and rights holders**.
- **Design for rights & territory constraints from day one:**
  - Model catalog availability per **territory/country**, **license window**, and **entitlement tier** in your metadata DB so the ranker never recommends an unlicensed or geo-restricted track.
  - Keep accurate, auditable play-event logs (`≥ 30 s` stream accounting) because rights holders are paid based on verified playback reporting. *(Published context: Spotify's Form 20-F flags reliance on third-party licenses from major rights holders for the majority of streamed music as a core business risk, and Spotify Loud & Clear notes payouts go to rights holders rather than directly to artists.)*

---

## Step 3: Anti-Patterns to Flag Immediately

| Anti-pattern | Why it breaks | Fix |
| --- | --- | --- |
| Synchronous DB writes on every play/skip event | Adds playback latency and crushes the primary DB at scale | Emit events asynchronously from the client to an event queue (Kafka / Pub/Sub) |
| Counting 2-second skips as full plays | Corrupts taste profiles and stream accounting | Enforce a clear play threshold (e.g., `≥ 30 s` for counted streams) and track skip timing separately |
| Relying purely on collaborative filtering | Brand-new tracks (`0 plays`) suffer permanent Cold Start starvation | Add a content-based encoder (audio features / metadata embeddings) to bootstrap unplayed items |
| Training recommendations without territory/license filtering | Recommends unplayable or geo-blocked tracks | Filter candidate generation / re-ranking against active license & territory rules |
| Building heavy ML pipelines before clean event schemas | Garbage-in, garbage-out; impossible to debug offline vs. online drift | Lock down clean event schemas (`user_id`, `track_id`, `ms_played`, `reason_end`, `context`) first |

---

## Step 4: Deliverable

Produce a concise **Recommendation System Architecture Plan** in the user's language containing:

1. **Event schema & ingestion flow** (`Client actions → Async Event Queue → Partitioned Event Store + Real-Time Feature Stream`), including explicit stream/skip threshold rules.
2. **Candidate generation & ranking layers:** How collaborative filtering, metadata/NLP context, and content-based audio embeddings combine (plus how `0-play` Cold Start items enter candidate pools).
3. **Eligibility & rights filter:** Where license status, territory availability, and explicit-content/user-block rules filter candidates before serving.
4. **Pragmatic rollout order:** Start with clean event capture + popularity/co-occurrence baselines, add content embeddings when Cold Start hurts discovery, and layer contextual re-ranking once event volume justifies it.
