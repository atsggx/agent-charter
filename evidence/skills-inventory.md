# Skills inventory

Generated from `~\.config\opencode\skills` on 2026-12-04T16:26:38.841Z.

Every number below is re-derivable:

```sh
node evidence/measure.mjs > evidence/skills-inventory.md
```

The script reads file sizes, line counts, frontmatter and modification
dates, and a secret scan that emits **counts only** (never matched text),
so regenerating the report cannot leak what it measures.

## Totals

| Measure | Value |
|---|---|
| Skills | 34 |
| Files | 527 |
| Bytes | 28495.3 KB |
| Oldest last-modified | 2026-06-22 |
| Newest last-modified | 2026-12-04 |
| Skills with a `SKILL.md` | 34 |
| Hand-written (no references/, scripts/, assets/) | 25 |
| Vendored or script-backed | 9 |

## Per skill

| Skill | Files | Size | SKILL.md lines | Description chars | Last modified | Layout |
|---|---|---|---|---|---|---|
| `agents-sdk` | 20 | 60.6 KB | 219 | 431 | 2026-06-22 | references |
| `character-cards` | 1 | 12.4 KB | 219 | 603 | 2026-11-30 | flat |
| `cloudflare` | 320 | 1378.2 KB | 240 | 368 | 2026-06-22 | references |
| `cloudflare-email-service` | 6 | 43.1 KB | 101 | 508 | 2026-06-22 | references |
| `cloudflare-one` | 1 | 21.8 KB | 174 | 323 | 2026-06-22 | flat |
| `cloudflare-one-migrations` | 1 | 12.1 KB | 108 | 187 | 2026-06-22 | flat |
| `code-review` | 1 | 4.1 KB | 69 | 336 | 2026-12-04 | flat |
| `discord-vencord` | 80 | 24950.6 KB | 97 | 354 | 2026-11-16 | scripts |
| `durable-objects` | 4 | 27.8 KB | 184 | 382 | 2026-06-22 | references |
| `fiction-dev` | 1 | 1.8 KB | 29 | 420 | 2026-12-04 | flat |
| `gitea` | 1 | 5.6 KB | 124 | - | 2026-12-04 | flat |
| `haos-access` | 1 | 6.4 KB | 109 | 347 | 2026-10-22 | flat |
| `herdr` | 1 | 15.2 KB | 216 | 328 | 2026-11-08 | flat |
| `hermes-voice` | 1 | 5.0 KB | 93 | 373 | 2026-12-04 | flat |
| `html-artifact` | 1 | 2.3 KB | 48 | 279 | 2026-12-04 | flat |
| `nvidia-broadcast` | 1 | 6.7 KB | 125 | 500 | 2026-11-20 | flat |
| `offsite-backup` | 1 | 6.8 KB | 144 | 293 | 2026-12-02 | flat |
| `ollama-decisions` | 20 | 1611.5 KB | 137 | 568 | 2026-12-04 | flat |
| `opencode-local` | 1 | 4.7 KB | 73 | 448 | 2026-12-04 | flat |
| `pc-power` | 1 | 6.6 KB | 141 | 390 | 2026-11-25 | flat |
| `pc-updates` | 1 | 7.2 KB | 127 | 351 | 2026-11-29 | flat |
| `risuai` | 9 | 45.8 KB | 239 | 959 | 2026-11-30 | scripts |
| `router` | 1 | 5.3 KB | 106 | 399 | 2026-10-23 | flat |
| `sandbox-sdk` | 3 | 10.3 KB | 175 | 343 | 2026-06-22 | references |
| `ssh-access` | 1 | 15.2 KB | 237 | 379 | 2026-12-04 | flat |
| `story-explanation` | 1 | 1.7 KB | 34 | 337 | 2026-11-28 | flat |
| `synthid` | 2 | 10.6 KB | 180 | 465 | 2026-10-23 | flat |
| `talks` | 1 | 2.0 KB | 31 | 342 | 2026-11-28 | flat |
| `trackmania-clips` | 6 | 33.2 KB | 122 | 410 | 2026-11-25 | flat |
| `truenas-apps` | 1 | 3.6 KB | 72 | - | 2026-12-04 | flat |
| `turnstile-spin` | 32 | 111.3 KB | 158 | 383 | 2026-06-22 | references + scripts |
| `windows-host` | 1 | 16.8 KB | 302 | 566 | 2026-11-30 | flat |
| `workers-best-practices` | 3 | 31.0 KB | 125 | 359 | 2026-06-22 | references |
| `wrangler` | 1 | 17.9 KB | 920 | 336 | 2026-06-22 | flat |

## Spec checks

- Description over the 1024-char limit: **0**
- Body over the 500-line soft limit: **1**
- Frontmatter name that breaks the spec pattern: **13**
- Longest bodies: `wrangler` (920), `windows-host` (302), `cloudflare` (240), `risuai` (239), `ssh-access` (237)

## Leak surface (aggregate only)

Counts of files and skills matching each class. No matches are reproduced.

| Class | Files | Skills |
|---|---|---|
| IPv4 address | 105 | 15 |
| absolute Windows user path | 10 | 10 |
| private key block | 0 | 0 |
| password assignment | 6 | 3 |
| token / API key assignment | 73 | 10 |
| email address | 39 | 13 |

This table is the argument for publishing the charter and not the directory:
the knowledge is only useful because it names real hosts, real accounts and
real paths, and that is exactly what cannot leave the machine.

### Hand-written skills only

The same scan restricted to skills with no `references/`, `scripts/` or
`assets/`: the ones written on this machine rather than vendored from
upstream docs. Match counts, not file counts, because these are few files.

| Class | Skills | Matches |
|---|---|---|
| IPv4 address | 11 | 68 |
| absolute Windows user path | 9 | 26 |
| private key block | 0 | 0 |
| password assignment | 2 | 2 |
| token / API key assignment | 3 | 3 |
| email address | 9 | 24 |
