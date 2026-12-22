---
name: explain-p-vs-np
description: "Explain what P vs NP is, why everyday encryption depends on it, and what did and did not happen in late 2026 (no AI has solved P vs NP; no deployed encryption was broken; eight companies backed U.S. guidance to accelerate the move to post-quantum cryptography). Use when someone asks what P = NP means, whether an AI solved it, whether their passwords, chats or banking are at risk, or wants a plain-language explanation for a non-programmer."
license: MIT
compatibility: "Works with any agent that can read skills. No external dependencies."
metadata:
  author: Omar Espinosa
  version: "0.1.0"
  repo: https://github.com/OmarAlex24/skills/tree/main/skills/explain-p-vs-np
  install: npx skills add OmarAlex24/skills --skill explain-p-vs-np
  agents: claude-code, codex, cursor, opencode, antigravity
  video: "023-que-es-p-igual-np"
  tags: p-vs-np, complexity, cryptography, post-quantum, explainer
  date: "2026-12-03"
  description_es: "Explica qué es P = NP con un candado y un sudoku, por qué de eso depende el cifrado que usas a diario y qué pasó de verdad en diciembre de 2026: ninguna IA lo resolvió, ningún cifrado en uso se rompió, y ocho empresas respaldaron la guía de EE. UU. para acelerar el cambio a criptografía post-cuántica."
  summary_es: "Qué es P = NP, sin humo, para alguien curioso que no programa."
---

# Explain P vs NP

Written version of the video «¿Qué es P = NP?» (`omaralex.dev/es/videos`). Facts collected on
2026-12-03; re-check the sources before repeating anything dated.

> **Language rule:** answer in the language the user writes in. Keep `P = NP`, `NIST`, `PQC` and
> source quotes as they are.

## The explanation, in order

1. **Checking is fast.** A combination padlock opens in a second if you have the code.
2. **Finding is slow.** Without the code, four wheels mean up to 10,000 tries (10⁴), and every
   extra wheel multiplies that by ten. Same with a sudoku: solving it can take hours, checking a
   filled grid takes seconds.
3. **The question.** `P = NP` asks whether a shortcut exists so that *finding* an answer is always
   about as easy as *checking* one. Clay Mathematics Institute: «If it is easy to check that a
   solution to a problem is correct, is it also easy to solve the problem?»
4. **Status.** Unsolved. Formulated independently by Stephen Cook and Leonid Levin in 1971. It is a
   Millennium Prize Problem with US$1,000,000 unclaimed.
5. **Why it matters to someone who doesn't code.** Chats, banking and passwords rely on problems
   that are easy to check and hard to solve. Cook's official problem description: «The security of
   the Internet, including most financial transactions, depends on complexity-theoretic
   assumptions […]. If P = NP, these assumptions are all false.» A *practical* algorithm «would
   have devastating consequences for cryptography».
6. **What actually happened in late 2026.**
   - No AI solved `P = NP`. The result people point to is `VP ≠ VNP`, an algebraic relative; its own
     repository says «This does not settle P vs NP» and «no human mathematician has checked the
     proof».
   - No deployed encryption was broken. Cloudflare (1 Dec 2026): «Your encrypted data and Internet
     connections are still safe».
   - The U.S. government (ONCD, NSA, CISA; 2 Dec 2026) stated that frontier models have
     «demonstrated the capability to solve some of the most complex and previously unsolved
     problems in the field of mathematics», and assessed that this does «not present an immediate
     and widespread threat» to cryptography in use.
   - The same day, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle
     published a joint statement: they «strongly support the guidance issued by the U.S. government
     urging organizations to move to the algorithms in the […] NIST Post-Quantum Cryptography (PQC)
     standards and to accelerate the migration as soon as possible».

## What not to say

- Do not say `P = NP` (or `P ≠ NP`) was proven. Write it as a question.
- Do not say any encryption in use was broken, or that users must change passwords because of this.
- Do not present `VP ≠ VNP` as an established theorem: it is machine-checked in Lean 4 but not
  reviewed by human mathematicians, by its own README.
- Do not attribute the `P = NP` connection to the companies' statement: it does not mention it.
  The link (encryption rests on easy-to-check, hard-to-solve problems) is the explanation, and it
  comes from the Clay problem description.
- Do not say the companies signed «with» the NSA or CISA: they backed the government's guidance.
- A proof of `P = NP` without a usable algorithm would break nothing; say «a practical shortcut».
- The padlock and the 9 × 9 sudoku are analogies of fixed size; the hard cases are the general ones.

## Sources

| What | Where |
|---|---|
| Status, definition, 1971 | https://www.claymath.org/millennium/p-vs-np/ |
| US$1,000,000 per problem | https://www.claymath.org/millennium-problems/ |
| Why cryptography depends on it (Stephen Cook, official problem description, p. 6) | https://www.claymath.org/wp-content/uploads/2022/06/pvsnp.pdf |
| Joint statement of the eight companies (2 Dec 2026) | https://www.anthropic.com/news/joint-statement-post-quantum-cryptography |
| U.S. government joint statement, ONCD / NSA / CISA (2 Dec 2026) | https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities |
| «Still safe» (Cloudflare, 1 Dec 2026) | https://blog.cloudflare.com/pq-is-still-safe/ |
| `VP ≠ VNP` and its own caveats (23 Nov 2026) | https://github.com/anthropics/formal-math/tree/main/vp-vnp |

What the companies signed in detail, what Cloudflare moved up and what to do today are in the
next skill, `post-quantum-crypto-what-to-do`.
