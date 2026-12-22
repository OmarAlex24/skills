---
name: design-netflix-video-pipeline
description: "Explain how Netflix stores, encodes, adapts, assembles and protects a video before it reaches a screen: files in object storage rather than a database, chunked encoding in several qualities with per-title and per-shot optimization, automatic quality per chunk (adaptive bitrate) instead of a resolution picker in the player, separate video / audio / subtitle tracks synchronized on the device, and hardware-backed DRM that blanks screen recordings on many devices. Use when someone asks how video streaming works, how to design a Netflix-like system (the video part), why Netflix has no resolution selector, why it lowers quality instead of pausing, or why a screen recording of Netflix comes out black."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/design-netflix-video-pipeline
  install: npx skills add OmarAlex24/skills --skill design-netflix-video-pipeline
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "025-netflix-desde-cero-1"
  tags: system-design, streaming, video-encoding, adaptive-bitrate, drm, netflix
  date: "2026-12-04"
  description_es: "Explica cómo Netflix guarda, comprime, adapta, arma y protege un video antes de que llegue a tu pantalla: archivos fuera de la base de datos, pedacitos procesados en varias calidades según la escena, calidad automática en cada pedacito en vez de un selector en el reproductor, pistas separadas de video, audio y subtítulos, y por qué en muchos dispositivos sale pantalla negra al grabar."
  summary_es: "Hagamos Netflix desde cero, parte 1: el video, para alguien curioso que no programa."
---

# Design Netflix from scratch · Part 1: the video

Written version of the video «Hagamos Netflix desde cero · Parte 1: el video»
(`omaralex.dev/es/videos`). Facts collected on 2026-12-04; re-check the sources before repeating
anything dated.

> **Language rule:** answer in the language the user writes in. Keep `per-title`, `per-shot`,
> `ABR`, `DRM`, `Widevine`, `FairPlay`, `PlayReady`, `HDCP` and source quotes as they are.

## The explanation, in order

1. **The movie is not a row in a database.** Heavy media lives as files in storage (object
   storage, «buckets»); the database only keeps what describes it. A 2014 paper co-written by
   Netflix engineers: «Each video is encoded at a number of different rates […] and stored on
   servers as separate files.»
2. **It is cut into short chunks and each one is encoded in several qualities.** The player later
   requests chunk after chunk. Encoding the chunks in parallel is how a large catalog gets
   processed.
3. **Not everything is compressed the same way** (`per-title`, later `per-shot` / dynamic
   optimization). Netflix: «Imagine having very involved action scenes that need more bits to
   encapsulate the information versus unchanging landscape scenes or animation that need less.»
   A flat cartoon needs fewer bits than an action scene for the same perceived quality.
4. **The player has no resolution picker because quality is chosen per chunk, automatically**
   (adaptive bitrate, `ABR`). The client watches the network, what the device and screen support
   and how much video is already buffered. Netflix Help Center: «Netflix adapts to the speed of
   your internet connection to make sure you can keep watching. It may stream at a lower quality
   on slow or unstable internet connections.» The two goals being balanced, in the paper's words:
   pick the highest rate the network supports and «minimize rebuffering events which cause the
   video to halt».
5. **Video, audio and subtitles are separate tracks.** There is not one full copy of the movie per
   language: one video track, several audio tracks and several subtitle tracks, and the device
   plays the selected ones in sync. That is why you can switch audio or subtitles mid-playback.
6. **Why a screen recording comes out black.** The stream is encrypted (`DRM`). On many phones and
   TVs the app never handles the decrypted video: keys, decryption and decoding happen inside a
   hardware-backed trusted execution environment, and the protected output is excluded from
   screenshots and recordings. Netflix requires Widevine L1 for HD on Android and HDCP for devices
   connected to a TV.

Part 2 covers delivery: the physical servers (Open Connect Appliances) that Netflix provides
free of charge to qualifying ISP partners.

## What not to say

- Do not say Netflix «never pauses». ABR lowers quality to avoid stalling; if the connection drops
  or cannot sustain even the lowest quality, playback buffers.
- Do not say you cannot influence quality at all. Each profile has a data usage setting
  (`Auto`, `Low`, `Medium`, `High`) under Account → Profiles → Playback settings. What does not
  exist is a manual resolution selector inside the player.
- Do not say every device decrypts in a secure chip. Devices with software-only DRM (Widevine L3,
  PlayReady SL2000) exist and are limited to lower resolutions. Say «on many phones and TVs».
- Do not say recording is impossible, and do not present this as a way around the protection.
- Do not give a fixed chunk length as current fact: the 2014 paper describes four-second chunks in
  that system; shot-based encoding came later.
- Do not say Netflix gives servers to every ISP: «for ISP partners who meet our basic
  requirements».
- Do not quote storage sizes, bitrates or cost figures from this skill: none were verified here.

## Sources

| What | Where |
|---|---|
| Per-title encoding, action vs. animation (Netflix Research) | https://research.netflix.com/research-area/video-encoding-and-quality |
| Shot-based / dynamically optimized encodes (Netflix Research) | https://research.netflix.com/publication/optimized-shot-based-encodes-for-4k-now-streaming |
| Chunks, separate files per rate, ABR and buffer (Stanford + Netflix, SIGCOMM 2014) | https://yuba.stanford.edu/~nickm/papers/sigcomm2014-video.pdf |
| Data usage settings per profile, no in-player selector (Netflix Help Center) | https://help.netflix.com/en/node/87 |
| «adapts to the speed of your internet connection» (Netflix Help Center) | https://help.netflix.com/en/node/13444 |
| Changing audio and subtitles during playback (Netflix Help Center) | https://help.netflix.com/en/node/372 |
| Widevine L1 for HD on Android, L3 only SD (Netflix Help Center) | https://help.netflix.com/en/node/23939 |
| HDCP required (Netflix Help Center) | https://help.netflix.com/en/node/6662 |
| Encrypted Media Extensions, `output-restricted` (W3C, co-edited by Netflix) | https://w3c.github.io/encrypted-media/ |
| Hardware-backed security level (Android, vendor documentation) | https://developer.android.com/reference/android/media/MediaDrm |
| `FLAG_SECURE`: excluded from screenshots (Android, vendor documentation) | https://developer.android.com/reference/android/view/WindowManager.LayoutParams |
| PlayReady SL3000 vs SL2000 (Microsoft, vendor documentation) | https://learn.microsoft.com/en-us/playready/overview/security-level |
| Open Connect Appliances, «free of charge for ISP partners» | https://openconnect.netflix.com/en/appliances/ |

The Netflix TechBlog posts on per-title encoding and the Dynamic Optimizer could not be opened
when this was written (Medium answered 403 to automated requests); the quotes above come from
Netflix Research, the Help Center and the paper.
