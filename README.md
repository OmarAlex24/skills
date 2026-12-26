# skills

Agent skills by [Omar Espinosa](https://www.omaralex.dev/skills/). Each one is a folder under `skills/` with a `SKILL.md`, so any agent that reads skills (Claude Code, Codex, Cursor, opencode, ...) can use it.

| Skill | What it does |
| --- | --- |
| [anti-slop-repo-audit](skills/anti-slop-repo-audit) | Audits a repo so AI coding agents stop copying its bad patterns: turns repeated mistakes into type checks or lint rules, cleans up stale workarounds, and requires proof from the running app before merging. |
| [audit-agent-harness](skills/audit-agent-harness) | Audits extra frameworks, prompt layers, MCPs, skills, and subagent routing stacked on top of a coding agent using real latency/token tradeoffs and verified `gentle-ai` benchmarks. |
| [boat-ci](skills/boat-ci) | Moves CI jobs from hosted runners to boat.dev sandboxes (`runs-on: boat` or the CLI from any CI), with cost limits and a rollback path. |
| [boated-ci](skills/boated-ci) | Turns a GitHub Actions CI with one VM per job into one heavy job per PR run, for runner providers that bill or cap per machine start (Boat and similar). |
| [cdn-backend-audit](skills/cdn-backend-audit) | Audits static frontend assets, `Cache-Control` headers, and backend/DB bottlenecks so only public repeatable assets sit in the CDN, private routes stay shielded with `private, no-store`, and origin latency is attacked with region placement, DB indexes, and app-side caching. |
| [choose-ade](skills/choose-ade) | Chooses or streamlines an Agentic Development Environment (T3 Code, Orca, Herdr, Zeron, or Bare CLI) using verified ADEMark tradeoffs and a less-is-more workflow diagnostic. |
| [choose-deploy-platform](skills/choose-deploy-platform) | Audits a repo to choose honestly between managed PaaS (Cloudflare, Netlify, Railway, Render, Fly.io, Cloud Run) and self-hosted VPS panels (Dokploy, Coolify), plus a Day-2 ops checklist. |
| [choose-nextjs-or-vite](skills/choose-nextjs-or-vite) | Decides pragmatically between Next.js (SSR/RSC) and a lightweight React + Vite static SPA based on separate backends, login walls, SEO requirements, and production hosting costs. |
| [ci-sin-fila](skills/ci-sin-fila) | Finds out whether a slow GitHub Actions CI is doing long work or waiting in a queue, then fixes the right thing: skip what the change does not touch, cache installs, cancel stale runs, and merge small jobs. |
| [compare-ai-subscriptions](skills/compare-ai-subscriptions) | Compares AI coding subscriptions (Claude, Google AI, ChatGPT/Codex, Cursor, Devin, OpenCode Go vs. direct API) by real API-priced value per dollar using verified Priors subsidy data. |
| [context-cache-hygiene](skills/context-cache-hygiene) | Optimizes prompt-cache hits and `/compact` timing in coding agent sessions (warm cache vs stepping away), plus an instruction/MCP prefix audit. |
| [cuando-usar-astra](skills/cuando-usar-astra) | Chooses between GPT-6.2 Sol and GPT-6.3 Astra for a coding task, turns a sketch into a tested screen, and estimates the API cost. |
| [cuando-usar-helium](skills/cuando-usar-helium) | Decides when to use Gemini Helium (`gemini-helium`), picks the right thinking level (`minimal` to `xhigh`), compares verified API prices and Artificial Analysis `xhigh` results against Hydrogen and Neon, and splits work across parallel subagents. |
| [cuando-usar-opus](skills/cuando-usar-opus) | Decides when a task deserves Claude Opus 5.6 and at which effort level, how to brief an agent so it tests and fixes its own work, when to split it across subagents, and what it costs. |
| [cuando-usar-qwen-local](skills/cuando-usar-qwen-local) | Decides when a local model such as Qwen4-35B-A3B is enough, checks which quantization fits your memory, starts it with llama.cpp, and compares it with a frontier model on the same task. |
| [design-audio-streaming](skills/design-audio-streaming) | Designs a Spotify-style audio streaming delivery architecture across 4 levels: object storage buckets + metadata-only DB, cached API + presigned URLs, Multi-CDN + HTTP Range chunks + prefetch, and encrypted/DRM playback. |
| [design-music-recommendations](skills/design-music-recommendations) | Designs a Spotify-style music recommendation system across 4 levels: implicit behavioral events + 30 s play rule into an async queue, collaborative filtering + playlist-title NLP context, audio analysis for Cold Start, and catalog licensing reality. |
| [design-netflix-open-connect-cdn](skills/design-netflix-open-connect-cdn) | Explains how Netflix delivers video through its own CDN (Open Connect): AWS control plane, edge servers inside ISPs, steering, overnight pre-positioning, and what happens when a server fails. |
| [design-netflix-video-pipeline](skills/design-netflix-video-pipeline) | Explains how Netflix stores, encodes, adapts, and protects a video: object storage, chunked encoding, adaptive bitrate, separate audio and subtitle tracks, and hardware-backed DRM. |
| [elegir-esfuerzo](skills/elegir-esfuerzo) | Picks the effort level (low to max) for a Claude coding task and measures on your own repo whether a higher level changes the result, the time, and the cost. |
| [evaluar-servicios-en-postgres](skills/evaluar-servicios-en-postgres) | Reviews a shop’s PostgreSQL catalog, text and vector search, and job queue. Compares JSONB with typed tables and checks when a read replica would help. |
| [explain-p-vs-np](skills/explain-p-vs-np) | Explains P vs NP in plain language, why everyday encryption depends on it, and what did and did not happen in December 2026. |
| [hyperframes-shorts](skills/hyperframes-shorts) | Interviews you, then plans, builds and visually checks code-driven short videos (TikTok, Reels, Shorts) with HyperFrames: safe zones, word-synced captions, check and snapshot before rendering. |
| [llm-memory-sizing](skills/llm-memory-sizing) | Calculates LLM weights, KV Cache, and memory-bandwidth speed ceilings (`tok/s`) across DDR5, unified memory, GDDR7, and HBM before buying hardware or renting GPUs. |
| [post-quantum-crypto-what-to-do](skills/post-quantum-crypto-what-to-do) | Practical guide to post-quantum cryptography: what the big tech companies signed, why it matters before anything is broken, and what to do as a user or as a developer. |

## Install

```bash
npx skills add OmarAlex24/skills --skill anti-slop-repo-audit
npx skills add OmarAlex24/skills --skill audit-agent-harness
npx skills add OmarAlex24/skills --skill boat-ci
npx skills add OmarAlex24/skills --skill boated-ci
npx skills add OmarAlex24/skills --skill cdn-backend-audit
npx skills add OmarAlex24/skills --skill choose-ade
npx skills add OmarAlex24/skills --skill choose-deploy-platform
npx skills add OmarAlex24/skills --skill choose-nextjs-or-vite
npx skills add OmarAlex24/skills --skill ci-sin-fila
npx skills add OmarAlex24/skills --skill compare-ai-subscriptions
npx skills add OmarAlex24/skills --skill context-cache-hygiene
npx skills add OmarAlex24/skills --skill cuando-usar-astra
npx skills add OmarAlex24/skills --skill cuando-usar-helium
npx skills add OmarAlex24/skills --skill cuando-usar-opus
npx skills add OmarAlex24/skills --skill cuando-usar-qwen-local
npx skills add OmarAlex24/skills --skill design-audio-streaming
npx skills add OmarAlex24/skills --skill design-music-recommendations
npx skills add OmarAlex24/skills --skill design-netflix-open-connect-cdn
npx skills add OmarAlex24/skills --skill design-netflix-video-pipeline
npx skills add OmarAlex24/skills --skill elegir-esfuerzo
npx skills add OmarAlex24/skills --skill evaluar-servicios-en-postgres
npx skills add OmarAlex24/skills --skill explain-p-vs-np
npx skills add OmarAlex24/skills --skill hyperframes-shorts
npx skills add OmarAlex24/skills --skill llm-memory-sizing
npx skills add OmarAlex24/skills --skill post-quantum-crypto-what-to-do
```

Or copy the folder by hand, for example into `~/.claude/skills/`.

## License

MIT, see [LICENSE](LICENSE).
