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
| github.com/trending (daily, weekly) | core | 2026-11-30 | official deltas |
| GitHub search created:>7d sorted by stars, per topic (llm, agent, mcp, ai-agents, claude-code, security, pentest, privacy, cli, devtools) | core | 2026-11-30 | |
| GitHub search topics malware-analysis / ai-security / supply-chain-security / threat-detection (created:>30d) | trial | 2026-11-30 | 4 security picks on first try |
| Hacker News front page / Show HN | core | 2026-11-29 (0 on 11-30) | llm.asm, fast-anything, data brokers |
| X searches for github.com links in focus areas | watch | 2026-11-29 | not used in 2026-11-29 evening run |
| github.com/trending/<language> pages | trial | - | webFetch returns empty stub; use main daily/weekly pages instead |

## Queries
| query | last yield |
|---|---|
| topic:security created:>(now-14d) stars:>100 (GitHub search, sort stars) | 2026-11-29: 3 featured |
| topic:privacy created:>(now-20d) stars:>80 | 2026-11-29: 1 featured (Jiumi) |
| topic:pentest created:>(now-30d) stars:>50 | 2026-11-29: 1 featured (Copperhound) |
| topic:red-team created:>(now-30d) stars:>50 | 2026-11-29: 0 (mostly jailbreak/C2, skipped) |
| topic:llm / mcp / cli created:>(now-11d) | 2026-11-29: songe, shrink-anything; 2026-11-30: opengame, open-artifact (llm topic now mostly lure repos) |
| topic:malware-analysis created:>(now-30d) stars:>30 | 2026-11-30: 2 featured (gguf-radar, unmask) |
| topic:ai-security created:>(now-30d) stars:>40 | 2026-11-30: 2 featured (open-guardrail, onlyread) |
| topic:threat-detection created:>(now-30d) stars:>30 | 2026-11-30: 1 featured (turingpot) |
| topic:ai-agents / claude-code created:>(now-10d) stars:>150 | 2026-11-30: agent-desktop-fleet, 100x, clipy |
| topic:osint created:>(now-20d) | 2026-11-30: 0 (lure farm) |

## Selection rules
- New or fast-rising, real working code, clear use case; skip awesome-lists and stubs unless exceptional.
- Skip suspected star-farmed / lure repos: brand-new accounts, language HTML, ~200 stars within days, names like spoofer/bypass/cheat/"runtime"/"hardening tool" downloads. Skip AI jailbreak kits.
- Lure-farm pattern (2026-11-30): batches of "Free <Windows app>" / "<model> Standalone Windows CUDA FP8 portable" / "OSINT for Windows" repos from random-word accounts created the same day with 100-2000 stars; skip whole batch. Broad created:>7d stars:>500 search is now dominated by these.

## Lessons
- Trending page parser can mis-attach weekly deltas when an entry's description is missing; only quote a delta when the block parses cleanly.
- If a digest for the date already exists (e.g. manual afternoon run), append an evening edition rather than overwrite.

## Recipe proposals
| id | date | proposed change | evidence | status |
|---|---|---|---|---|

## Run log
- 2026-11-29: first manual digest, 15 repos; "skills economy" trend.
- 2026-11-29: published to repo-hunter @ 7ffd86c
- 2026-11-29 evening: scheduled run, 15 new repos appended as 晚间版; new topic searches gave 4 security picks; trend: agent peripherals (CLI/browser/video/UI protocol).
- 2026-11-30: scheduled run, 14 new repos (5 AI / 5 security / 4 devtools); new security topic queries yielded 4; HN gave 0; trend: agent guardrails (evidence gates, read-only browser, hook rules) + anti-AI-agent defense.
