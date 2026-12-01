# repo-hunter playbook

## Mission (pinned by Kevin)
- Daily GitHub rising-repo digest for Kevin (binary-1024), Simplified Chinese, delivered ~22:00 China Standard Time (UTC+8).
- Focus areas: (1) AI / LLM / agents, (2) security (PoCs, offensive & defensive tools, detection, privacy; never exploit details), (3) developer tools & productivity.
- Every repo entry explains: what it is, what it's used for, strengths / unique value vs. alternatives. About 3-5 repos per area.
- Star counts verified via GitHub API/Trending, with check time in UTC+8.
- Nightly only; no daytime scouting runs.
- Publish each night to github.com/binary-1024/repo-hunter: reports/daily/YYYY-MM-DD.md, playbook.md, featured.json, README.md (latest digest link). Never touch LICENSE.

## Quality rubric
- Every repo verified to exist; numbers from API/Trending only.
- Explanations specific (from README/docs), not marketing copy; risks flagged (very new, no license, single maintainer, unverified claims).
- No repeats from featured.json unless a major release (marked as update).
- Areas balanced; no five near-identical projects.

## X budget
- X quota (30/min, 1000/day) is shared with 漏洞情报 bot and 投毒情报 bot. Use at most ~40 calls per run; batch with OR queries and start_time.

## Sources
| source | tier | last useful | notes |
|---|---|---|---|
| github.com/trending (daily, weekly) | core | 2026-12-01 | official deltas; 12-01 mostly already-featured repos (gave Ghost-Downloader-3 delta) |
| GitHub search created:>7d sorted by stars, per topic (llm, agent, mcp, ai-agents, claude-code, security, pentest, privacy, cli, devtools) | core | 2026-12-01 | 12-01: clara, rea-games, flyx, Persistent-Agent, SlopSquatShield, tdl-next |
| GitHub search topics malware-analysis / ai-security / supply-chain-security / threat-detection (created:>30d) | trial | 2026-12-01 | 11-30: 4 picks; 12-01: lasik, NIKKE-Launcher-Check, lurensic, hangar |
| Hacker News front page / Show HN | core | 2026-12-01 | llm.asm, fast-anything, data brokers; 12-01 nvdriver (905 pts) |
| X searches for github.com links in focus areas | watch | 2026-11-29 | 12-01: 3 calls, url:github.com OR-batched, ~0 usable repo links (t.co not expanded); keep 3-call cap |
| github.com/trending/<language> pages | trial | - | webFetch returns empty stub; use main daily/weekly pages instead |
| GitHub search topic:local-first / topic:developer-tools -language:HTML (created:>14d) | trial | 2026-12-01 | added 12-01; developer-tools gave git-coworktree, sessionly seen via privacy |

## Queries
| query | last yield |
|---|---|
| topic:security created:>(now-14d) stars:>80 (GitHub search, sort stars) | 2026-11-29: 3 featured; 2026-12-01: SlopSquatShield |
| topic:privacy created:>(now-20d) stars:>60 | 2026-11-29: 1 (Jiumi); 2026-12-01: 1 (sessionly) |
| topic:pentest created:>(now-30d) stars:>40 | 2026-11-29: 1 (Copperhound); 2026-12-01: 0 |
| topic:red-team created:>(now-30d) stars:>50 | 2026-11-29: 0 (mostly jailbreak/C2, skipped) |
| topic:llm / mcp / cli created:>(now-9d) | 2026-11-29: songe, shrink-anything; 2026-11-30: opengame, open-artifact; 2026-12-01: flyx (llm), tdl-next (cli); llm/cli now >70% lure repos |
| topic:malware-analysis created:>(now-30d) stars:>25 | 2026-11-30: 2 (gguf-radar, unmask); 2026-12-01: 2 (lasik, NIKKE-check) |
| topic:ai-security created:>(now-30d) stars:>30 | 2026-11-30: 2 (open-guardrail, onlyread); 2026-12-01: 2 (lurensic, hangar) |
| topic:threat-detection created:>(now-30d) stars:>25 | 2026-11-30: 1 (turingpot); 2026-12-01: 0 (only already-featured) |
| topic:ai-agents / claude-code created:>(now-10d) stars:>120 | 2026-11-30: agent-desktop-fleet, 100x, clipy; 2026-12-01: clara, rea-games, Persistent-Agent |
| topic:developer-tools created:>(now-16d) stars:>60 -language:HTML | 2026-12-01: git-coworktree (+clove); rest game-mod lure batch |
| topic:local-first created:>(now-16d) stars:>80 | 2026-12-01: 0 new (pop-agent candidate) |
| topic:supply-chain-security created:>(now-30d) stars:>25 | 2026-12-01: 0 (only gguf-radar, signet) |
| topic:osint created:>(now-20d) | 2026-11-30: 0 (lure farm) |

## Selection rules
- New or fast-rising, real working code, clear use case; skip awesome-lists and stubs unless exceptional.
- Skip suspected star-farmed / lure repos: brand-new accounts, language HTML, ~200 stars within days, names like spoofer/bypass/cheat/"runtime"/"hardening tool" downloads. Skip AI jailbreak kits.
- Lure-farm pattern (2026-11-30): batches of "Free <Windows app>" / "<model> Standalone Windows CUDA FP8 portable" / "OSINT for Windows" repos from random-word accounts created the same day with 100-2000 stars; skip whole batch. Broad created:>7d stars:>500 search is now dominated by these.
- More lure batches (2026-12-01): "<crypto> Sniper/MEV/Arbitrage Bot CLI x64" (topic:cli), "<model/app> Fp8 / Windows / Portable" (topic:llm, created same day), "Free Windows <game> modding/tools" (topic:developer-tools). Skip on sight.
- Repos created >1 year ago qualify only with a verified Trending/daily delta (e.g. +700/day).

## Lessons
- Trending page parser can mis-attach weekly deltas when an entry's description is missing; only quote a delta when the block parses cleanly.
- If a digest for the date already exists (e.g. manual afternoon run), append an evening edition rather than overwrite.
- When Trending is saturated with already-featured repos (2026-12-01), topic searches + HN carry the run; check repo tree/contributors to separate real projects from lures.
- Self-reported benchmarks (speedups, token savings, download counts) must be labeled as self-reported in the entry.

## Recipe proposals
| id | date | proposed change | evidence | status |
|---|---|---|---|---|

## Run log
- 2026-11-29: first manual digest, 15 repos; "skills economy" trend.
- 2026-11-29: published to repo-hunter @ 7ffd86c
- 2026-11-29 evening: scheduled run, 15 new repos appended as 晚间版; new topic searches gave 4 security picks; trend: agent peripherals (CLI/browser/video/UI protocol).
- 2026-11-30: scheduled run, 14 new repos (5 AI / 5 security / 4 devtools); new security topic queries yielded 4; HN gave 0; trend: agent guardrails (evidence gates, read-only browser, hook rules) + anti-AI-agent defense.
- 2026-11-30: published to repo-hunter @ f741b8e
- 2026-12-01: scheduled run, 14 new repos (4 AI / 5 security / 5 devtools); Trending saturated with repeats, topic searches + HN (nvdriver) carried it; X 3 calls ~0 yield; trend: agent workspace infra (CoW worktrees, repo-native boards, VM sandboxes, session ledgers) + defending against AI attackers.
