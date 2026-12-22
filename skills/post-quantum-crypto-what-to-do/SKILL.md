---
name: post-quantum-crypto-what-to-do
description: "Practical guide to the December 2026 push to post-quantum cryptography (PQC): what the big tech companies' joint statement says, what Cloudflare moved from 2029 to 2027 (Project Quantum Leap), why it matters today if nothing is broken (harvest now, decrypt later), and what to actually do — as a non-programmer and as a developer or operator (edge with hybrid PQ key agreement, the hop to your origin, crypto agility toward the NIST standards). Use when someone asks whether their data is at risk, what 'post-quantum' means for their site or app, how to check if a connection uses ML-KEM, or how to plan a PQC migration."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/post-quantum-crypto-what-to-do
  install: npx skills add OmarAlex24/skills --skill post-quantum-crypto-what-to-do
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "024-cifrado-post-cuantico"
  tags: post-quantum, cryptography, pqc, tls, ml-kem, ml-dsa, crypto-agility, cloudflare, nist
  date: "2026-12-04"
  description_es: "Guía práctica del empujón de diciembre de 2026 hacia la criptografía post-cuántica: qué dice el comunicado conjunto de las grandes tech, qué adelantó Cloudflare de 2029 a 2027, por qué importa hoy aunque nada se haya roto («guardar hoy, abrir mañana») y qué hacer, programes o no: actualizar, poner un borde con cifrado post-cuántico, blindar el tramo hasta tu servidor y diseñar tu código para cambiar de algoritmo sin romper todo."
  summary_es: "Qué firmaron, qué adelantó Cloudflare y qué hacer hoy con el cifrado post-cuántico."
---

# Post-quantum cryptography: what to do today

Written version of the video «Cifrado post-cuántico: qué firmaron, qué adelantó Cloudflare y qué
hacer hoy» (`omaralex.dev/es/videos`), second part of `explain-p-vs-np`. Facts collected on
2026-12-03 and 2026-12-04 (UTC). **This is a moving story: re-open the sources before repeating
anything dated, especially the list of signatories.**

> **Language rule:** answer in the language the user writes in. Keep algorithm names (`ML-KEM`,
> `ML-DSA`, `X25519MLKEM768`), `NIST`, `PQC`, `TLS` and source quotes as they are.

## The story, in order

1. **What was signed (2 Dec 2026).** A two-sentence joint statement: «We strongly support the
   guidance issued by the U.S. government urging organizations to move to the algorithms in the
   […] NIST Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as
   possible. We are working to support organizations and governments in implementing this change
   across the internet.» No deadline, no product, no named algorithm.
2. **Who signed.** On 2 Dec: Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and
   Oracle (eight). Since 3 Dec 2026 23:14 UTC, Anthropic's page lists nine: the same plus Meta.
   OpenAI's and Google's copies still listed eight on 4 Dec 2026 00:21 UTC. Check before quoting a
   number.
3. **Nothing is broken today.** The guidance they back (ONCD, NSA and CISA, 2 Dec 2026) says recent
   advances «do not present an immediate and widespread threat to that cryptography», while noting
   «discoveries that impact the security of some cryptography currently in use».
4. **Why hurry, then: harvest now, decrypt later.** Encrypted traffic can be recorded today and
   kept until someone can break the old algorithms. Cloudflare: «Someone can record encrypted
   traffic today and store it until they find a way to break it, so traffic that has to stay
   private for years needs post-quantum encryption now.» NSA: «Adversaries are already collecting
   encrypted information to decrypt once the capabilities become available.»
5. **What Cloudflare moved (3 Dec 2026, «Project Quantum Leap»).** «Earlier this year we announced
   we planned to be fully post-quantum by 2029. We are accelerating that plan to complete the work
   next year, 2027.» Their calendar: key internal components by end of 2026; ready to issue
   post-quantum (Merkle Tree) certificates in Q1 2027; post-quantum JWT, TLS and SSH on internal and
   customer-facing interfaces in Q2 2027; everything in 2027.
6. **Encryption is ahead, authentication is behind.** «Today, 73% of human connections to
   Cloudflare’s network use post-quantum encryption. But those connections still use classical
   certificates to prove who’s on the other end.» Encryption was upgraded first on purpose (it is
   what harvest-now-decrypt-later attacks); authentication cannot be attacked retroactively, but
   replacing it across the Internet takes years, so that is what is being rushed.

## What to do if you don't program

- **Update your phone and your browser.** The new key agreement ships with the system and the
  browser, on by default: iOS 26 / iPadOS 26 / macOS 26 (Apple), Chrome on desktop since March 2024
  and on Android since November 2024, Firefox on desktop since November 2024 (Cloudflare's
  timeline).
- That is where the new «locks» arrive. It is not a guarantee: the site on the other end has to
  support them too, and site certificates are still classical for now. No password change is needed
  because of this.

## What to do if you program or run systems

The order matters: **key agreement first** (protects against harvest now, decrypt later), **then
authentication** (certificates, tokens, signatures), **and crypto agility throughout**.

1. **Put an edge with hybrid post-quantum key agreement in front of your traffic.** With
   Cloudflare, visitor-to-edge connections use it by default since 2022, «before your own servers
   support it». Cloudflare is the example in the video, not the only option: its own survey sees
   support «rolling out on large service providers, such as Amazon, Fastly, Squarespace, Google,
   and Microsoft». If you terminate TLS yourself, enable the hybrid group `X25519MLKEM768`
   (TLS 1.3) in your TLS library or proxy.
2. **Protect the hop to your origin too.** An edge that speaks post-quantum to visitors and
   classical to your server leaves that leg recordable. Cloudflare: «The connection from
   Cloudflare to origins already supports post-quantum encryption and post-quantum authentication
   with private CA»; for origins that are not ready, Cloudflare Tunnel «tunnels your connection
   over post-quantum encryption today». Without Cloudflare: upgrade the origin's TLS stack so it
   negotiates the hybrid group, and check internal service-to-service links the same way.
3. **Design for crypto agility.** NIST (CSWP 39): «the capabilities needed to replace and adapt
   cryptographic algorithms in protocols, applications, software, hardware, firmware, and
   infrastructures while preserving security and ongoing operations». In practice:
   - Inventory where public-key cryptography lives (NSA: «public-key algorithms, digital
     signatures, and firmware validation mechanisms»): TLS, SSH, JWT / JOSE signing, code and
     firmware signing, certificates you pin, anything with `RSA`, `ECDSA`, `ECDH`, `Ed25519`,
     `X25519` in a config or a constant.
   - Do not hard-code an algorithm or a key/signature size. Read the algorithm from configuration,
     keep an allow-list you can change without a deploy, and identify keys by ID (`kid`) so two
     algorithms can coexist while you rotate.
   - Size your fields and buffers for the new primitives: post-quantum keys and signatures are
     much larger than elliptic-curve ones (general knowledge, check your parameter set: an
     `ML-DSA-65` signature is about 3.3 KB against 64 bytes for ECDSA P-256). Database columns,
     HTTP header limits, cookies, QR codes and embedded protocols are where it breaks.
   - Prefer what cannot be changed later: firmware signatures and hardware roots of trust (NSA:
     «may be difficult or impossible to update after acquisition»).
   - Target the NIST standards (13 Aug 2024): **FIPS 203 `ML-KEM`** (key establishment), **FIPS 204
     `ML-DSA`** (signatures) and **FIPS 205 `SLH-DSA`** (hash-based signatures, the backup). Use
     them through a maintained library; do not implement them yourself.

## How to check a connection (run these, don't guess)

- **macOS 26 (Apple's documented check):** `nscurl --tls-diagnostics https://your.site` →
  `Negotiated TLS key exchange group (name): X25519MLKEM768` means the server supports it.
- **Cloudflare dashboard:** shows how much of a domain's traffic is post-quantum encrypted
  (Cloudflare, «Project Quantum Leap»).
- **General engineering knowledge, not from the dated sources below — verify against your
  version's documentation:** a recent OpenSSL (3.5 or later) can test a server with
  `openssl s_client -connect your.site:443 -groups X25519MLKEM768` and reports the negotiated
  group; Chrome's DevTools security panel shows the key exchange group of the current page;
  `ssh -Q kex` lists the key-exchange algorithms your OpenSSH supports (look for the hybrid
  `mlkem768x25519-sha256`).
- **Known gotcha (Apple):** post-quantum key shares make the `ClientHello` larger; clients on the
  26 releases «may fail to connect to some legacy servers due to an incorrect TLS implementation
  that fails to read large ClientHello messages». Test old load balancers, middleboxes and
  embedded servers.

## What not to say

- Do not say encryption was broken, that data is exposed today, or that users must change
  passwords. The U.S. assessment is no «immediate and widespread threat».
- Do not say the statement sets deadlines or names algorithms. 2027 is Cloudflare's own target;
  2029 is Google's (announced 25 Mar 2026).
- Do not say «73% of the Internet». It is 73% of human (browser-generated) connections to
  Cloudflare's network.
- Do not say Cloudflare moved its date because of harvest-now-decrypt-later: it already encrypts
  against that. It moved because «AI-accelerated research has given us a second reason, and a
  reason to move faster», and what it is rushing is authentication.
- Do not say updating is enough to be «protected». It is how the new key agreement arrives.
- Do not present Cloudflare as the required or only way: it is an example of an edge.
- Do not state a number of signatories without re-checking the page that day.

## Sources

| What | Where |
|---|---|
| Joint statement (2 Dec 2026; nine names since 3 Dec) | https://www.anthropic.com/news/joint-statement-post-quantum-cryptography |
| Same statement, OpenAI and Google (eight names on 4 Dec) | https://openai.com/index/joint-statement-post-quantum-cryptography/ · https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/ |
| U.S. guidance, ONCD / NSA / CISA (2 Dec 2026) | https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities |
| NSA press release: immediate transition, crypto agility (2 Dec 2026) | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ |
| Cloudflare, «Project Quantum Leap» (3 Dec 2026): 2029 → 2027, 73%, calendar, edge and origin | https://blog.cloudflare.com/project-quantum-leap/ |
| Cloudflare, state of the post-quantum Internet (28 Oct 2025): browser timeline, other providers | https://blog.cloudflare.com/pq-2025/ |
| Apple: `X25519MLKEM768` on by default in the 26 releases; `nscurl` check; legacy-server gotcha | https://support.apple.com/guide/security/tls-security-sec100a75d12/web · https://support.apple.com/en-us/122756 |
| Apple: «Harvest Now, Decrypt Later» defined (21 Feb 2024) | https://security.apple.com/blog/imessage-pq3/ |
| Google: its 2029 timeline; store-now-decrypt-later; Android 17 and ML-DSA (25 Mar 2026) | https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/ |
| Google: Chrome and ML-KEM (13 Sep 2024) | https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html |
| NIST: FIPS 203, 204, 205 (13 Aug 2024) | https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards |
| NIST: crypto agility, CSWP 39 (19 Dec 2025) | https://www.nist.gov/news-events/news/2025/12/nist-publishes-cswp-39-considerations-achieving-crypto-agility |

Why any of this rests on «easy to check, hard to find» problems, and what did and did not happen
with `P = NP`, is the previous video (`explain-p-vs-np`).
