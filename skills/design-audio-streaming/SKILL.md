---
name: design-audio-streaming
description: "Design a scalable audio/music streaming delivery architecture (Spotify-style) step by step across 4 levels: object storage buckets (S3/R2/GCS) + metadata-only DB, cached API + private time-limited presigned URLs, Multi-CDN + HTTP Range chunked streaming + next-track prefetch, and encrypted/DRM delivery for streaming and offline playback. Use whenever the user is designing a music, podcast, or audio streaming backend, preparing a Spotify system design interview, or refactoring media storage out of a database."
license: MIT
compatibility: "No external dependencies required. Works with Claude Code, Codex, Cursor, OpenCode, and Antigravity."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/design-audio-streaming
  install: npx skills add OmarAlex24/skills --skill design-audio-streaming
  agents: claude-code, codex, cursor, opencode, antigravity
  tags: spotify, system-design, audio-streaming, object-storage, s3, r2, cdn, http-range, drm, backend
  date: "2026-12-01"
  video: "021-spotify-desde-cero-1"
  description_es: "Diseña paso a paso una arquitectura de entrega de audio tipo Spotify en 4 niveles: archivos pesados en buckets (S3/R2/GCS) y solo enlaces en la BD, API con caché + URLs temporales prefirmadas, Multi-CDN con entrega por rangos HTTP y precarga, y cifrado/DRM para reproducción y descargas offline."
  summary_es: "Arquitectura en 4 niveles para entregar audio a escala tipo Spotify: buckets, API + URLs temporales, Multi-CDN con HTTP Range y cifrado."
---

# Design an Audio Streaming System (4 Levels, Spotify-Style)

Help developers design or audit an audio/music streaming delivery architecture from scratch — moving systematically through four production levels: **Object Storage**, **API + Cache + Temporary URLs**, **Global Multi-CDN + Range Delivery**, and **Encrypted Playback & Offline Protection**.

> **Language rule (mandatory):** Always match the language the user is speaking in (for example, reply, interview, and write diagrams/checklists in Spanish if the user writes in Spanish). Keep technical terms (`S3`, `R2`, `GCS`, `presigned URL`, `Multi-CDN`, `HTTP Range`, `DRM`, `Widevine`, `kbit/s`, `FLAC`) accurate.

> **Honesty rule (mandatory):** Clearly separate **standard architecture decisions** (e.g., choosing Amazon S3 or Cloudflare R2, presigned URLs, API + cache layout, exact key management) from **publicly documented Spotify facts** (noted explicitly below). Never claim Spotify uses S3/R2 today, never invent latency/scale numbers, and never claim DRM makes copying "impossible".

---

## Step 1: Scope the System (4 Quick Questions)

Inspect the repository first (or ask only what is missing):

1. **Content & catalog shape:** Music, podcasts, audiobooks, or user-generated audio? Single bitrate or multiple quality tiers (e.g. mobile low/normal/high + lossless)?
2. **Geographic footprint:** Single region/country or global listeners across multiple continents?
3. **Access model:** Public audio, authenticated streaming behind a subscription, or offline downloads inside a mobile/desktop app?
4. **Budget & egress sensitivity:** Does the team expect heavy audio egress where zero-egress object storage (e.g., Cloudflare R2) + CDN caching materially lowers the monthly bill compared to classic cloud egress?

---

## Step 2: Build the Architecture Across 4 Levels

Walk the user (or their codebase) through each level and verify every boundary before moving up.

### Level 1 — Keep Heavy Media Out of the Database (Object Storage + Metadata DB)

- **Never store audio files or cover art as BLOBs in your relational database.** Heavy binary objects bloat backups, saturate DB I/O, and ruin cache locality.
- **Put audio files and cover images in Object Storage buckets** — for example, **Amazon S3**, **Cloudflare R2** (useful when egress cost dominates), or **Google Cloud Storage**.
- **Store only metadata and the object reference/key in the database** (e.g., `tracks(id, title, artist_id, duration_ms, object_key, ...)`).
- **Pre-encode 1 file per quality tier** rather than transcoding on every play. As a real-world reference, Spotify Support documents app tiers at `≈ 24`, `≈ 96`, `≈ 160`, `≈ 320 kbit/s` and `Lossless` (up to `24-bit/44.1kHz FLAC`), plus `AAC 128 / 256 kbit/s` for its web player.
- *Public vs. design note:* Storing each encoded track as a file is publicly documented by Spotify Engineering (2018); secondary reporting (2016) notes Spotify migrated ~1.5B files (~3 PB of music, cover images, and metadata) from S3 to Google Cloud Storage. Naming `S3` or `R2` is an implementation choice for *your* system.

### Level 2 — Private Buckets + Cached API + Time-Limited Presigned URLs

- **Keep buckets private by default.** Clients never browse the bucket directly and never embed bucket credentials.
- **Control plane (`API + Cache`):** When the user taps play, the app calls your API (e.g. `GET /tracks/:id/playback`). The API:
  1. Verifies the user's session and entitlement (e.g., free vs. paid quality tier).
  2. Reads track metadata + object key from a **fast cache** (e.g., Redis / Valkey), falling back to the primary DB only on cache miss.
  3. Generates and returns a **time-limited presigned URL** (supported natively by S3, R2, and GCS — configurable from seconds to days without exposing API/storage credentials).
- **Data plane:** The client downloads audio bytes using that short-lived signed URL — separating small, high-QPS metadata reads from large binary transfers.

### Level 3 — Global Edge Delivery (Multi-CDN + HTTP Range Chunks + Prefetch)

- **Replicate files close to listeners (CDN / Multi-CDN):** Serve encoded audio from edge HTTP servers near each region rather than pulling across oceans from one origin bucket. At large scale, using **multiple CDN partners** improves regional latency and provides failover (Spotify Engineering, 2018: *"copied on HTTP servers across the world... we use a few different CDN partners for audio delivery"*).
- **Chunk at delivery time with `HTTP GET` Range requests:** Keep storage simple (one encoded file per track/quality) and let the client request byte ranges (`Range: bytes=0-524287`, etc.). Playback begins as soon as the first chunks fill the audio buffer — no need to wait for the full file. *(Reference: Spotify Engineering 2018 cites a typical chunk size of `~512 kB` and notes stutter mostly comes from buffer underruns under low bandwidth.)*
- **Prefetch the start of the next track:** Before the active track finishes, start fetching the opening chunks of the upcoming queue item so transitions feel seamless. *(Historical reference: a 2010 KTH/Spotify paper documented starting next-track prefetch when `≤ 30 s` remained; tune the threshold for modern mobile networks and data-saver modes.)*

### Level 4 — Encrypted Delivery & Offline Storage (No Loose Audio Files)

- **Never hand out raw, unprotected `.mp3`/audio files** during streaming or offline downloads if licensing/copyright requires protecting the catalog.
- **Encrypt in transit and at rest inside the app:** Deliver encrypted audio payloads (or DRM-protected streams) that only your authorized client can decrypt while the user holds a valid session/license key.
  - On the **web**, standard browser DRM (EME + **Widevine** / FairPlay / PlayReady) is the normal path (Spotify's web player explicitly requires Widevine / "Enable DRM").
  - For **offline downloads**, keep encrypted blobs inside app-private storage tied to the account/device and require periodic online check-ins to renew entitlements and sync play counts (e.g., Spotify Premium requires going online at least once every 30 days to keep downloads and report plays for artist compensation; reinstalling the app requires re-downloading).
- **Mandatory security caveat:** Encryption and DRM prevent trivial file extraction and casual redistribution — they **do not** make copying 100% impossible (anyone can still capture analog/system audio output). State this honestly in architecture docs.

---

## Step 3: Anti-Patterns to Flag Immediately

| Anti-pattern | Why it breaks | Fix |
| --- | --- | --- |
| Storing `.mp3`/`.flac` bytes in Postgres/MySQL | Bloats DB storage, slows backups/replicas, kills buffer pool | Move files to S3/R2/GCS; store only `object_key` + metadata in DB |
| Publicly readable audio bucket | Anyone scrapes or hotlinks your catalog and runs up egress bills | Keep bucket private; issue short-lived presigned URLs or signed CDN cookies |
| Single origin server streaming bytes to global users | High playback startup latency and origin bottleneck | Put CDN (or Multi-CDN) in front of object storage with high cache hit ratio |
| Downloading the entire song before starting playback | Slow time-to-first-sound and wasted bandwidth on skips | Fetch byte chunks via `HTTP Range` requests + prefetch start of next track |
| Saving raw `.mp3` files to public device storage for offline mode | Trivial extraction and redistribution | Store encrypted chunks in app-private storage decrypted only with an active session/key |

---

## Step 4: Deliverable

Produce a concise **Audio Streaming Architecture Plan** in the user's language containing:

1. **End-to-end request flow** (`Client → API + Cache → Presigned/Signed CDN URL → Edge CDN (HTTP Range chunks) → Encrypted Playback + Next-Track Prefetch`).
2. **Storage & DB schema sketch:** Minimal `tracks` / `track_assets` tables (metadata + `object_key` per bitrate, zero BLOBs) and object storage bucket layout.
3. **Delivery & caching settings:** Presigned URL TTL, CDN cache headers (`Cache-Control: immutable` on versioned object keys), `Range` support (`Accept-Ranges: bytes`), and chunk/prefetch policy.
4. **Protection & honest caveats:** What encryption/DRM + offline check-in protects against, and what remains outside its threat model (analog capture).
5. **Pragmatic rollout order:** Start with Level 1 + 2 + a single CDN (with `HTTP Range`), and add Multi-CDN and full DRM licensing only when regional scale or rights holders require it.
