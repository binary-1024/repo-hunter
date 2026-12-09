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
| github.com/trending (daily, weekly) | core | 2026-12-09 | 12-09: 3 picks (hindsight +1563/day, agent-beacon +604/wk, context-mode; only 13 daily entries, 3/13 daily + 13/18 weekly featured); 12-08: 3 picks (Decepticon, OpenCLI, icm-architect — all earlier candidates now corroborated; 5/21 daily + 12/15 weekly already featured); 12-07: 4 picks (magnitude, basalt, flectar/mail, archify; 12/23 already featured); 12-06: 2 picks (VoiceStudio, crossdesk; 16/26 already featured); 12-05: 4 picks (orca, Strata, omlx, infisical); 12-04: 5 picks (openworker, openui, Droidspaces, qm, formal-math) after 3 empty days; 12-03: 0 picks again (22/31 already featured); fetch with curl (httpFetch truncates at 512KB before the list); official deltas; 12-01 and 12-02 saturated with already-featured repos (12-02: 0 picks); parse via '## owner / repo' blocks |
| GitHub search created:>7d sorted by stars, per topic (llm, agent, mcp, ai-agents, claude-code, security, pentest, privacy, cli, devtools) | core | 2026-12-09 | 12-09: 18 queries at 7s pacing, 0 search 403s; picks mekiki (security), firebreak + sqlguardllm (llm-security), qwen4_fast (llm-inference), ohmyrust (devtools); but unauth core /repos was already at 0 remaining → connector getRepository returned full items for 29 repos; 12-08: 5/26 unauth queries 403'd, waited ~45s and retried at 9s pacing (4 recovered); connector search_repositories truncated to 1 item again (not a reliable fallback); picks openset-llm, megakernel-zoo, Clean_your_phone, nami, m01-b01-inner; 12-07: unauth API 403 after ~8 queries even at 7s pacing → connector searchRepositories worked for retries (items OK, not truncated); picks nanolize, Game-Anything, pawn, VulnDog, josjis, argus, go-anything, fujikit; 12-06: quantum-safe, mcp-bench, walle, codehawk, QuireAi, clifr (23 queries paced 7s, 0 rate-limit errors); 12-05: OutsideIn (security), PiBot, signet, Stalker-Search, unprompted, ForgeLabs; connector search_repositories output gets truncated (1 item) — use unauthenticated api.github.com/search with 7s spacing (10/min); 12-03: forma, basinkv, sthiti, declaude, verre, Starquix; 12-02: WebsiteBench, pocketrl, slipwing, cache-maxxing, redwitness, sealing-wax, tuomin, mergeon, joggernaut, vibe-breakpoint, huncrow |
| GitHub search topics malware-analysis / ai-security / supply-chain-security / threat-detection (created:>30d) | trial (demoted 12-09) | 2026-12-03 | 12-09: 0 new again (4th silent run; malware = scam exposé + candidate, ai-security = jailbreak kits) → demoted to trial; 12-08: 0 new (3rd silent run: malware/ai-security/supply-chain all featured or jailbreak kits; threat-detection rewritten) — demote to trial if 12-09..12-10 also silent; 12-06: 0 new again (2nd silent run; only featured/candidates + jailbreak kits); 12-05: 0 new (all already featured — saturated, consider widening to created:>45d or new topics); 12-03: binfera, MaldocTrace, ai-agent-attack-signatures, shadownet; promoted to watch 12-02 (3 consecutive productive runs); 12-02: VoidBox | 11-30: 4 picks; 12-01: lasik, NIKKE-Launcher-Check, lurensic, hangar |
| Hacker News front page / Show HN | core | 2026-12-09 | 12-09 google/anneal (493), cloudflare/cf 1.0 GA (221, repo via changelog page), minimail (46), yikes (9, repo via yikes.sh); 12-08 open-mt7601u-fw (240), MFlashKV (35), opsh (33), musql (12), PQ-TLS (10); security headlines without repos (Linux TCP port hijack 676, TeamViewer 564, HashiCorp CI breach 207) → trend note only; 12-07 PQSB (48), tinydvd (25); OpenSSH composite ML-DSA commit (424, old repo → trend note only); 12-06 mcpfs (131), minisign 2.0 (121), microtun-boot (89), Unlimited-SVG (99), qe (35), formal-papers (17); blog posts citing older repos (dolphinbench via hatchery 398 pts) → check repo age/stars before featuring; 12-05 openai/math (221), CleanYourTV (555, repo found via site link), Weavon (331), even-more-gestures; use Algolia API front_page + show_hn + url:github.com; 12-04 MiniMax-M4 (528), ArtexPot (125), nixorium (144), registreasy; 12-03 laravel/go (263), misa77 (119), HyScribe; 12-02 ty 1.0 (641 pts);  llm.asm, fast-anything, data brokers; 12-01 nvdriver (905 pts) |
| X searches for github.com links in focus areas | watch | 2026-11-29 | 12-03..12-09: skipped (8 runs, 0 calls); see recipe proposal P1; demote/drop if still unused by ~12-13; 12-02: skipped (0 calls, save shared quota); 12-01: 3 calls, url:github.com OR-batched, ~0 usable repo links (t.co not expanded); keep 3-call cap |
| GitHub search topic:forensics / topic:inference (trial, added 12-06) | trial | 2026-12-06 | 12-08: both 0 (forensics = Data Recovery lures again; inference = featured + qix); forensics: clifr (rest = 'Data Recovery 2026 Setup' lures); inference: 0 picks (flyx/basinkv featured, qix candidate) |
| GitHub search topic:llm-inference / moe / code-migration (trial, added 12-08) | trial | 2026-12-09 | 12-09: llm-inference gave qwen4_fast (qwengine, Scream-P100, HaloLab-Yee candidates) → promote to watch if productive 12-10; moe/code-migration not run; 12-08: llm-inference gave openset-llm + megakernel-zoo (extensa, inference-optimization-playbook candidates); moe = subset; code-migration only rust-anything (held) + featured go-anything |
| GitHub search topic:llm-security / firmware / agent-memory (trial, added 12-09) | trial | 2026-12-09 | 12-09: llm-security 2 picks (firebreak, sqlguardllm; rest '破甲' jailbreak kits); firmware 0 (camera/instrument hobby firmware, OpenOSC candidate) — drop after 2 more empty runs; agent-memory 0 picks (CosmicPhantom, onebrain-rooms candidates) |
| github.com/trending/<language> pages | trial | - | webFetch returns empty stub; use main daily/weekly pages instead |
| GitHub search topic:local-first / topic:developer-tools -language:HTML (created:>14d) | trial | 2026-12-08 | 12-08: developer-tools gave nami, local-first 0; added 12-01; developer-tools gave git-coworktree; 12-02 mergeon/huncrow/joggernaut |
| GitHub search topic:reverse-engineering / agent-skills (trial, added 12-02; terminal dropped 12-03) | trial | 2026-12-02 | 12-08: RE 0 (game recomp + vphone-windows suspect), agent-skills 0 → agent-skills DROPPED after 3 empty runs; 12-06: 0 picks both (game recomp/GTA RE noise; skills = design/marketing); 12-03 reverse-engineering: 0 picks (borland-reborn candidate); reverse-engineering gave runidbg (but game-recomp noise); agent-skills mostly skill marketing; terminal = 100% lure |

## Queries
| query | last yield |
|---|---|
| topic:security created:>(now-14d) stars:>80 (GitHub search, sort stars) | 2026-12-09: mekiki (rest copied-README PQ, community forks, HTML lures); 2026-11-29: 3 featured; 2026-12-01: SlopSquatShield; 2026-12-05: OutsideIn; 2026-12-06: quantum-safe; 2026-12-08: 0 (featured + HTML/community-fork lures) |
| topic:privacy created:>(now-20d) stars:>60 | 2026-11-29: 1 (Jiumi); 2026-12-01: 1 (sessionly); 2026-12-05: Stalker-Search (rest ~50% lure: VPN Premium, community forks, Windows tweakers); 2026-12-06: 0; 2026-12-08: m01-b01-inner (needed 403 retry; voite/QuickCover candidates); 2026-12-09: 0 (community forks of LocalSend/Stirling-PDF, Windows tweakers) |
| ~~topic:pentest created:>(now-30d) stars:>40~~ REWRITTEN 2026-12-06 (0 yield 12-01/12-05/12-06) → `pentest in:name,description created:>(now-21d) stars:>40 -language:HTML` (run from 12-07) | 2026-12-08: 0 (featured + ARTEX 'guide' lure); 2026-12-07: 2 (argus, VulnDog) — rewrite works; 2026-11-29: 1 (Copperhound); 2026-12-01: 0; 2026-12-05: 0 (Kestrel candidate); 2026-12-06: 0 |
| topic:red-team — DROPPED 2026-12-08 | 3 empty runs (11-29, 12-06, 12-08): jailbreak/破甲 kits, community forks; Decepticon came via Trending instead |
| topic:llm / mcp / cli created:>(now-9d) | 2026-12-08: 0 picks (Blender-MCP clones, community forks, free-API lures, star-audit marketing; sculta 13.5k still off Trending); 2026-12-07: nanolize (llm), go-anything (mcp/cli), fujikit (cli); Blender-MCP clone batch (blender-ai-mcp-addon null-language, meshmuse) = lures; 2026-11-29: songe, shrink-anything; 2026-11-30: opengame, open-artifact; 2026-12-01: flyx (llm), tdl-next (cli); llm/cli now >70% lure repos; 2026-12-06: 0 (llm: 'MIT free AI API' + abliteration; mcp: WhatsApp CRM/design galleries; cli: ratchet already featured; mcp-bench found via cli) |
| topic:malware-analysis created:>(now-30d) stars:>25 | 2026-11-30: 2 (gguf-radar, unmask); 2026-12-01: 2 (lasik, NIKKE-check); 2026-12-06: 0; 2026-12-08: 0 (all featured) |
| topic:ai-security created:>(now-30d) stars:>30 | 2026-11-30: 2 (open-guardrail, onlyread); 2026-12-01: 2 (lurensic, hangar); 2026-12-06: 0 (jailbreak kits + candidates); 2026-12-08: 0 (same, needed 403 retry) |
| ~~topic:threat-detection created:>(now-30d) stars:>25~~ REWRITTEN 2026-12-08 (0 yield 12-01/12-06/12-08) → `detection in:name,description created:>(now-21d) stars:>25 -language:HTML` (run from 12-09) | 2026-11-30: 1 (turingpot); later runs only featured; 2026-12-09 (rewrite): 0 (face recognition SDKs, '<app> for Windows' Rust lures, UniFi AI key) — try `"threat detection" OR siem OR edr in:description` next if empty 12-10 |
| topic:ai-agents / claude-code created:>(now-10d) stars:>120 | 2026-11-30: agent-desktop-fleet, 100x, clipy; 2026-12-01: clara, rea-games, Persistent-Agent; 2026-12-05: unprompted (rest skill marketing / HTML lures); 2026-12-06: walle; 2026-12-08: Clean_your_phone (claude-code); 2026-12-09: 0 (skill marketing, sleepytoken held) |
| topic:developer-tools created:>(now-16d) stars:>60 -language:HTML | 2026-12-01: git-coworktree (+clove); rest game-mod lure batch; 2026-12-05: ForgeLabs (cli); 2026-12-06: 0 ('<app> for Windows 10/11' Rust lures); 2026-12-08: nami; 2026-12-09: ohmyrust |
| topic:local-first created:>(now-16d) stars:>80 | 2026-12-01: 0 new (pop-agent candidate); 2026-12-06: 0 (godbot, CV-Tailor noise); 2026-12-08: 0 (needed 403 retry) |
| topic:supply-chain-security created:>(now-30d) stars:>25 | 2026-12-01: 0 (only gguf-radar, signet); 2026-12-05: signet (old candidate); 2026-12-06: 0 (2 results, both featured); 2026-12-08: 0 (same 2) |
| topic:osint created:>(now-20d) | 2026-11-30: 0 (lure farm) |
| topic:reverse-engineering created:>(now-30d) stars:>40 | 2026-12-02: 1 (runidbg); heavy game recomp/decompile noise; 2026-12-06: 0; 2026-12-08: 0 |
| topic:agent-skills — DROPPED 2026-12-08 | 3 empty runs (design/marketing/video skills); skills now surface via claude-code topic and Trending |
| topic:rag — DROPPED 2026-12-08 | 2026-12-03: 1 (diderot); then 3 empty runs (12-05, 12-06, 12-08: HTML lures) |
| topic:detection-engineering — DROPPED 2026-12-07 | 3 runs, same single already-featured result |
| topic:codex / topic:agent created:>(now-10d) (trial 12-03) | 2026-12-03: 0 (skill marketing; topic:agent returned 0) |
| topic:vulnerability created:>(now-30d) stars:>30 (trial 12-06) | 2026-12-06: 0 (safe-anything featured; one RSC CVE PoC lab — skipped); 2026-12-08: 0 (cvedeck too small/new) |
| topic:forensics created:>(now-30d) stars:>20 (trial 12-06) | 2026-12-06: 1 (clifr); rest = 'Data Recovery Setup' lure batch; 2026-12-08: 0 (same lures) |
| topic:inference created:>(now-20d) stars:>60 (trial 12-06) | 2026-12-06: 0 (qix candidate); 2026-12-08: 0 new (overlaps llm-inference) |
| topic:productivity — DROPPED 2026-12-06 after 1 run | 2026-12-06: 30/30 results were '<commercial app> for Windows 10/11' Rust lures (~330 stars each) |
| topic:cryptography / topic:post-quantum created:>(now-30d) stars:>30 (trial 12-07) | 2026-12-07: 0 picks (copied-README PQ wrapper, PQ-blockchain lures; PQSB came via HN instead); 2026-12-08: 0 (PQ-bitcoin/PQ-Solana; PQ-TLS came via HN) |
| topic:incident-response created:>(now-30d) stars:>20 (trial 12-07) | 2026-12-07: 0 (SRE portfolios, Windows utilities); 2026-12-08: 0 (same) |
| topic:llm-inference created:>(now-30d) stars:>50 (trial 12-08) | 2026-12-08: 2 (openset-llm, megakernel-zoo; extensa + inference-optimization-playbook candidates) |
| topic:moe created:>(now-30d) stars:>50 (trial 12-08) | 2026-12-08: 0 (3 results, subset of llm-inference) — merge into llm-inference if empty again |
| topic:code-migration created:>(now-30d) stars:>30 (trial 12-08) | 2026-12-08: 0 picks (rust-anything 15k/22d held as candidate; go-anything featured) |
| topic:llm-security created:>(now-30d) stars:>20 (trial 12-09) | 2026-12-09: 2 (firebreak, sqlguardllm); skip '破甲'/jailbreak repos |
| topic:firmware created:>(now-30d) stars:>30 -language:HTML (trial 12-09) | 2026-12-09: 0 (hobby device firmware, not security) |
| topic:agent-memory created:>(now-30d) stars:>50 (trial 12-09) | 2026-12-09: 0 picks (CosmicPhantom, onebrain-rooms, eling candidates) |
| NEXT TRIAL (12-10): topic:prompt-injection created:>(now-30d) stars:>15; topic:sandbox created:>(now-21d) stars:>40 -language:HTML | - |
| topic:vulnerability-scanner — DROPPED 2026-12-05 | 12-04: 0 new; 12-05: 0 new (3 results, all featured/candidate); overlaps topic:security |

## Selection rules
- New or fast-rising, real working code, clear use case; skip awesome-lists and stubs unless exceptional.
- Skip suspected star-farmed / lure repos: brand-new accounts, language HTML, ~200 stars within days, names like spoofer/bypass/cheat/"runtime"/"hardening tool" downloads. Skip AI jailbreak kits.
- Lure-farm pattern (2026-11-30): batches of "Free <Windows app>" / "<model> Standalone Windows CUDA FP8 portable" / "OSINT for Windows" repos from random-word accounts created the same day with 100-2000 stars; skip whole batch. Broad created:>7d stars:>500 search is now dominated by these.
- More lure batches (2026-12-01): "<crypto> Sniper/MEV/Arbitrage Bot CLI x64" (topic:cli), "<model/app> Fp8 / Windows / Portable" (topic:llm, created same day), "Free Windows <game> modding/tools" (topic:developer-tools). Skip on sight.
- More lure batches (2026-12-02): '<commercial app> Pro for Windows 10/11' in Rust (Fig/Kitty/Tabby terminal, VPN, NI instruments) from random accounts, ~300 stars each; '<Cisco/OpenAI launch …>' news-title repos with null language. Skip on sight.
- More lure batches (2026-12-04): 'Community fork of <hot repo>' / '<hot repo>-extended' / '-community' with null language, created same day, ~210 stars each (kiri, orca, t3code, LocalSend, FreeLLMAPI, Claude-BugHunter); skip on sight.
- More lure patterns (2026-12-06): repos whose README is a verbatim copy of another project's (badges/links point to a different owner, e.g. a 'post-quantum-cryptography-rs' copy of dark-bio/crypto-rs) with ~150 stars in 1 day; '<Recovery/Forensics tool> 2026 Setup for Windows' batches with null language; DeepSeek Harness '破甲' (jailbreak) kits under topic:red-team / ai-security. Skip on sight.
- More lure patterns (2026-12-08): 'GitHub star audit / trending velocity calculator' repos whose topics include 'how-to-get-github-stars' and link to star-selling sites (gh-star-audit, gh-trending-calc); '<OS> as a windowed app on Windows' PowerShell repos with ~1k stars in 2 days (vphone-windows). Skip on sight.
- Repos created >1 year ago qualify only with a verified Trending/daily delta (e.g. +700/day), or with a major release published within ~48h that is itself the news (e.g. minisign 2.0.0, labeled 重大版本).

## Lessons
- Trending page parser can mis-attach weekly deltas when an entry's description is missing; only quote a delta when the block parses cleanly.
- If a digest for the date already exists (e.g. manual afternoon run), append an evening edition rather than overwrite.
- When Trending is saturated with already-featured repos (2026-12-01), topic searches + HN carry the run; check repo tree/contributors to separate real projects from lures.
- GitHub search hits a secondary rate limit after ~19 rapid queries: run highest-yield security queries first and batch at most ~6 in parallel.
- Unauthenticated api.github.com /readme hits 403 quickly; read READMEs with the GitHub connector getFileContents instead.
- Self-reported benchmarks (speedups, token savings, download counts) must be labeled as self-reported in the entry.
- GitHub connector search_repositories (write_to_file) returns truncated items; use unauthenticated api.github.com/search/repositories paced 7s apart (10/min), and raw.githubusercontent.com/<repo>/HEAD/README.md for READMEs (no rate limit hit).
- HN posts often link a product site, not GitHub (CleanYourTV): grep the site for a github.com link before discarding.
- Unauthenticated /stargazers with starred_at returns 401 (needs auth); for old repos rely on Trending deltas or release date + HN, not star velocity (2026-12-06).
- Small repos with a single commit (mcp-bench) can still be real; check the tree size and say so in the risk line.
- Security PoCs of protection-bypass research (OutsideIn): describe the defensive relevance only, never the bypass mechanics.

- Unauthenticated api.github.com (search and /repos) 403s after ~8 calls some nights; fall back to connector searchRepositories / getRepository, which returned full items on 2026-12-07.
- 2026-12-08: connector search_repositories truncated to 1 item again (so it is not a dependable fallback); when unauth search 403s, wait ~45-60s and rerun only the failed queries at 9s pacing (4/5 recovered).
- Candidates often reach Trending 1-2 days after first sighting (Decepticon, OpenCLI, icm-architect on 12-08): re-check candidates.json against each night's Trending before searching for new repos.
- When unauth api.github.com core quota is already 0 at run start (shared IP), skip straight to connector getRepository for verification; it returns full repo objects (2026-12-09).
- Trending daily page can list only ~13 entries; don't treat a short list as a parse failure (2026-12-09).
- A repo with an extreme star burst (sculta: 12k in 5 days) that is absent from Trending is suspicious; hold it as a candidate until Trending or HN corroborates (2026-12-07).

## Recipe proposals
| id | date | proposed change | evidence | status |
|---|---|---|---|---|
| P1 | 2026-12-06 | Remove X from the daily recipe (step 2 'X budget'); keep the X source row as dropped history, re-add only if Kevin asks | 12-01: 3 calls ~0 usable links (t.co unexpanded); 12-02..12-06 skipped 5 runs while HN + topic search filled every area | proposed (auto-apply 12-13 if still unused) |

## Run log
- 2026-11-29: first manual digest, 15 repos; "skills economy" trend.
- 2026-11-29: published to repo-hunter @ 7ffd86c
- 2026-11-29 evening: scheduled run, 15 new repos appended as 晚间版; new topic searches gave 4 security picks; trend: agent peripherals (CLI/browser/video/UI protocol).
- 2026-11-30: scheduled run, 14 new repos (5 AI / 5 security / 4 devtools); new security topic queries yielded 4; HN gave 0; trend: agent guardrails (evidence gates, read-only browser, hook rules) + anti-AI-agent defense.
- 2026-11-30: published to repo-hunter @ f741b8e
- 2026-12-01: scheduled run, 14 new repos (4 AI / 5 security / 5 devtools); Trending saturated with repeats, topic searches + HN (nvdriver) carried it; X 3 calls ~0 yield; trend: agent workspace infra (CoW worktrees, repo-native boards, VM sandboxes, session ledgers) + defending against AI attackers.
- 2026-12-01: published to repo-hunter @ 158f0fb
- 2026-12-02: scheduled run, 14 new repos (4 AI / 5 security / 5 devtools); Trending 0 picks (saturated), topic searches + HN (ty 1.0) carried it; X skipped; trend: measurable agents (benchmarks, CI/load measurement, cache cost) + local-first privacy tools.
- 2026-12-02: published to repo-hunter @ 1f1f052
- 2026-12-03: scheduled run, 14 new repos (4 AI / 5 security / 5 devtools); Trending 0 picks for 3rd day, topic searches + HN (laravel/go, misa77, HyScribe) carried it; new trial rag gave diderot; terminal dropped; X skipped; trend: agent-native infra rewrites (Forma, BasinKV) + auditing AI itself (declaude, agent attack signatures).
- 2026-12-03: published to repo-hunter @ e218aa9
- 2026-12-04: scheduled run, 14 new repos (4 AI / 5 security / 5 devtools); Trending back with 5 picks, HN 4; vulnerability-scanner trial 0; new 'Community fork' lure pattern added; X skipped; trend: team/governed agents (OpenWorker, QM, Lumo) + attacking the AI attacker (ArtexPot vs audited ARTEX).
- 2026-12-04: published to repo-hunter @ 189478d
- 2026-12-05: scheduled run, 14 new repos (5 AI / 5 security / 4 devtools); Trending 4, HN 4, topic searches 6; vulnerability-scanner trial dropped after 2 empty runs; detection-engineering trial added (0); search moved to paced unauthenticated API; X skipped; trend: mass-market agent orchestration (Orca +14k/week) + local MoE offload to RAM/SSD (Strata, oMLX) + models doing math (openai/math).
- 2026-12-05: published to repo-hunter @ 87021ab
- 2026-12-06: scheduled run, 14 new repos (5 AI / 4 security / 5 devtools); Trending 2 (16/26 already featured), HN 6, topic searches 6; new trials forensics (clifr) / vulnerability / inference, productivity dropped after 1 all-lure run, pentest rewritten after 3 empty runs; copied-README lure pattern added; X skipped (proposal P1); trend: post-quantum migration across the stack (minisign 2.0, PQ secure boot, PQ migration skill) + 'models doing math' from all three labs (formal-papers).
- 2026-12-06: published to repo-hunter @ 485e847
- 2026-12-07: scheduled run, 14 new repos (5 AI / 4 security / 5 devtools); Trending 4, HN 2, topic searches 8; rewritten pentest query yielded 2; detection-engineering dropped; cryptography/post-quantum/incident-response trials 0; unauth GitHub API 403 → connector fallback; X skipped (P1); trend: tiered MoE local inference (Magnitude, Basalt) + verified agent rewrites/migrations (nanolize, go-anything).
- 2026-12-07: published to repo-hunter @ 88a609c
- 2026-12-08: scheduled run, 13 new repos (4 AI / 4 security / 5 devtools); Trending 3 (all earlier candidates), HN 5, topic searches 5; new llm-inference trial yielded 2, moe/code-migration 0 (rust-anything held); red-team, agent-skills, rag dropped, threat-detection rewritten; 5 unauth search 403s (4 recovered on retry), connector truncated; X skipped (P1); trend: cheaper memory tiers for LLM serving (MFlashKV SSD KV, CPU-only 27B, agent-written megakernels) + 'what is my device reporting' privacy (ONT plugin analysis).
- 2026-12-08: published to repo-hunter @ 9c58b27
- 2026-12-09: scheduled run, 13 new repos (4 AI / 5 security / 4 devtools); Trending 3, HN 4, topic searches 6; llm-security trial yielded 2, firmware/agent-memory 0, rewritten detection 0; malware/ai-security watch row demoted to trial; unauth core API at 0 → connector getRepository; X skipped (P1); trend: agent memory that learns (Hindsight, Beacon) + deterministic gates between agents and the world (mekiki, Firebreak, sqlguardllm, Yikes).
