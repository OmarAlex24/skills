---
name: design-netflix-open-connect-cdn
description: "Explain how Netflix delivers video through its own CDN, Open Connect: why video is not served from AWS (control plane in AWS: accounts, browsing, licensing; data plane in physical Open Connect Appliances), what an OCA is (2U FreeBSD storage servers given free to qualifying ISP partners or installed in internet exchange points), how OCAs report health, BGP routes and stored files to the control plane, how the steering service picks the best OCA and hands the client a URL, how content is pre-positioned proactively during off-peak fill windows (including OCA-to-OCA), and why an OCA failure only costs a cache copy because the origin lives in the cloud. Use when someone asks how Netflix streams so fast, what a CDN or an edge server is, how to design the delivery part of a Netflix-like system, or what Open Connect is."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.2.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/design-netflix-open-connect-cdn
  install: npx skills add OmarAlex24/skills --skill design-netflix-open-connect-cdn
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "026-netflix-desde-cero-2"
  tags: system-design, cdn, edge, open-connect, netflix, aws, bgp, caching
  date: "2026-12-04"
  description_es: "Explica cómo entrega Netflix el video con su propio CDN, Open Connect: el sistema se divide en dos partes, AWS (cuenta, menú, suscripciones y licencias; los originales en un bucket) y servidores físicos FreeBSD (OCAs) regalados a proveedores de internet que califican o puestos en IXPs; la telemetría de salud, rutas BGP y archivos; el steering que manda al servidor más cercano; la precarga de madrugada, incluso entre nodos; y por qué la caída de un servidor no pierde nada porque ahí solo hay copias de caché y el original vive en la nube."
  summary_es: "Hagamos Netflix desde cero, parte 2: Open Connect y el CDN, para alguien que empieza a programar."
---

# Design Netflix from scratch · Part 2: Open Connect and the CDN

Written version of the video «Hagamos Netflix desde cero · Parte 2: Open Connect y CDN»
(`omaralex.dev/es/videos`). Facts collected on 2026-12-04 from Netflix's own Open Connect pages;
re-check the sources before repeating anything dated. The video only names four concepts aloud (AWS,
bucket, CDN, cache); the rest of the vocabulary below is what an engineer would add.

> **Language rule:** answer in the language the user writes in. Keep `control plane`, `data plane`,
> `CDN`, `edge`, `origin`, `bucket`, `OCA`, `ISP`, `IXP`, `BGP`, `steering`, `URL`, `FreeBSD` and
> source quotes as they are.

## The explanation, in order (each step fixes the problem of the previous one)

1. **The problem: one origin, every play.** Serving every stream from a cloud region means crossing
   the internet backbone for each play: long paths and congested upstream links. Open Connect exists
   to bring «the content that people watch close to where they're watching it» and, in Netflix's
   words, reduces «the overall demand on upstream network capacity by several orders of magnitude».
2. **Two parts (two planes).** AWS runs the control plane: accounts, browsing the catalog,
   subscriptions, playback authorization and licensing (`www.netflix.com` «is only served from AWS in the US and
   Ireland»). The video bytes do not come from a bucket in the cloud: they come from Open Connect,
   Netflix's own CDN (Content Delivery Network: servers that keep copies of files close to users).
3. **The edge servers are Open Connect Appliances (OCAs).** Netflix designs them: storage
   appliances are «2U servers», operating system «FreeBSD -CURRENT». They are «provided free of
   charge for ISP partners who meet our basic requirements» (embedded inside the ISP's network) or
   installed by Netflix in internet exchange points (IXPs) in significant markets.
4. **OCAs report to the control plane.** Each OCA reports «health metrics, BGP routes they have
   learned […] and what files they have stored on disk» to the Open Connect control plane in AWS.
   Otherwise, an OCA only does one more thing: serve files over HTTP/HTTPS to client devices.
5. **Pressing play.** The playback services in AWS check authorization and licensing; the steering
   service uses what the OCAs reported to pick the OCAs the files should be served from,
   «generates URLs for these OCAs, and hands the URLs over» to the client. The client then
   streams from that nearby edge, not from AWS.
6. **Premieres: fill before the peak.** Netflix predicts «with high accuracy what our members will
   watch and what time of day they will watch it» and pushes most content to OCAs «during
   off-peak fill windows»; «OCAs can also download updates from each other», which avoids loading
   the backbone during updates (proactive, directed caching rather than demand-driven caching).
7. **Failures.** OCAs «temporarily store encoded video/image files»: they are caches. The masters
   live upstream in the cloud. Health and load «feedback is automatically incorporated into Netflix
   content routing decisions», so if an OCA goes down the client is steered to another one; a failed
   appliance is replaced. Nothing is lost because the origin was never on that box.

Part 3 covers personalization: dynamic artwork and how Netflix defines a household without GPS.

## What not to say

- Do not say every ISP has OCAs: only «qualifying ISP partners»; others reach Open Connect through
  peering at IXPs.
- Do not quote latency, traffic share, cost or capacity numbers from this skill: none were verified
  here.
- Do not say playback never stutters when an OCA fails: say the client is redirected to another
  OCA; a short rebuffer can still happen depending on the network.
- Do not say AWS streams the video «a little» or as a fallback for regular playback: in Netflix's
  description the content is served by OCAs; AWS hosts the control plane.
- Do not describe OCAs as a third-party CDN (Akamai, CloudFront…): Open Connect is Netflix's own.
- Do not present the cities in the video as real OCA locations: Netflix does not publish where each
  OCA sits; the map is illustrative (AWS in `us-east-1`, «your city» = Mexico City).

## Sources

| What | Where |
|---|---|
| Open Connect overview: ISP partners, embedded OCAs, BGP sessions | https://openconnect.netflix.com/en/ |
| OCA hardware and software: 2U storage servers, FreeBSD, free for qualifying ISPs, health feedback | https://openconnect.netflix.com/en/appliances/ |
| `www.netflix.com` only served from AWS (US and Ireland) | https://openconnect.netflix.com/en/peering/ |
| Open Connect Overview (PDF): control plane in AWS, reports, steering service, off-peak fill, OCA to OCA | https://openconnect.netflix.com/Open-Connect-Overview.pdf |
| Netflix on AWS (case study) | https://aws.amazon.com/solutions/case-studies/netflix-case-study/ |
