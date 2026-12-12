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
| github.com/trending (daily, weekly) | core | 2026-12-12 | 12-12: 2 picks (CopilotKit/OpenBot +223/day; koala73/worldmonitor +608/day after 3 nights as candidate); 7/12 daily + 11/18 weekly already featured; 12-11: 4 picks (security-audit-skill, ponytail, xtool 2.0 beta, weave router); 12-10: 4 (gpui, LangBot, minimax-code, laravel/rust); 12-09: 3; 12-08: 3 (all earlier candidates); 12-01..12-03 saturated (0 picks). Fetch with curl (httpFetch truncates at 512KB); parse `<article class="Box-row">` blocks (h2 href, p.col-9, programmingLanguage, 'N stars today'); daily list can be only ~12 entries |
| GitHub search created:>7d sorted by stars, per topic (llm, agent, mcp, ai-agents, claude-code, security, pentest, privacy, cli, devtools) + broad sweep | core | 2026-12-12 | 12-12: 28 queries at 7s pacing, 0 search 403s; unauth core API had 60/60 (no connector needed, ~45 calls used); broad sweep 4 picks (theta, ACE-Music-V1-Flash, atlas, sleepytoken), privacy 1 (family-locator), mcp 1 (pcb-router); 12-11: broad 4 (zword, tear, vercel tui, covex-neuron) + mcp/ai-agents/security/llm-security 1 each, core API at 0 -> connector getRepository; 12-10: 7 picks; 12-09: 5; 12-08: 5 search 403s (4 recovered at 9s pacing), connector search truncates to 1 item (not a fallback); 12-07: unauth 403 after ~8 queries -> connector searchRepositories worked. Use unauth api.github.com/search paced 7s; READMEs via raw.githubusercontent.com |
| Hacker News front page / Show HN | core | 2026-12-12 | 12-12: 3 picks via release/site links (Crush v1.0 247, Cosmopolitan 5.0 338, Portable Markdown 465 -> portable-markdown/pmd-rs via site grep); Radius (300) = paid Pi inference, no repo; GPT-6.3 Astra (1550), cryptography researchers letter (474), search smuggling (306) -> trend only; held lean-us-law (25), pwb (45), ampup-memory (12); 12-11: underlay; 12-10: iDroid, universal-brain, gpui blog; 12-09: anneal, cf 1.0, minimail, yikes; 12-08: 5 picks. Use Algolia front_page + show_hn (numericFilters via --data-urlencode) + search_by_date url:github.com; grep product sites for github.com links; check release published_at <=48h for old repos |
| X searches for github.com links in focus areas | watch | 2026-11-29 | 12-12: skipped (11th run, 0 calls); P1 auto-applies 12-13 -> move this row to dropped history then; 12-01: 3 calls, ~0 usable links (t.co not expanded) |
| GitHub search topic:webassembly (trial 12-11, promoted 12-12) | watch | 2026-12-12 | 12-12: 2 picks (architectura, sidebyside; f-office/porthole held); 12-11: 1 (wasmdroid) |
| GitHub search topic:binary-analysis / decompiler / testing / property-based-testing (trial, added 12-12) | trial | 2026-12-12 | 12-12: binary-analysis 1 (TypePatchLLM; revscope = curated guide), decompiler 0 (1 HTML lure), testing 0 (wkframes/xcmutate held), property-based-testing 0 (1 skill repo) -> rerun 12-13..12-14, drop zero-yield ones after 3 runs |
| GitHub search topics malware-analysis / ai-security / supply-chain-security (created:>30d) | trial (demoted 12-09) | 2026-12-10 | 12-12: 0 (ai-security = jailbreak kits + 'responsible educational guide to <AI> jailbreaks' batch; supply-chain 0 results; malware = candidates); 12-11: 0; 12-10: airgap, vulncheck, SAFEAI; drop if silent through ~12-24 |
| GitHub search topic:llm-inference (trial 12-08; moe merged 12-10) | trial | 2026-12-09 | 12-12: 0 (single-model speed engines, recipe repos; extensa/qwengine held); 12-10: 0; 12-09: qwen4_fast; 12-08: openset-llm, megakernel-zoo |
| GitHub search topic:llm-security (trial 12-09) | trial | 2026-12-11 | 12-12: 0 ('破甲' kits; hardfence held, AIP held pending originality check); 12-11: Tempera; 12-09: firebreak, sqlguardllm |
| GitHub search topic:sandbox / topic:virtualization (trials 12-10 / 12-11) | trial | 2026-12-10 | 12-12: sandbox 0 (2nd empty; spore held), virtualization 0 (2nd empty; kido/nestvane held) -> drop either after one more empty run; 12-10: sandbox 3 picks (open-daytona, go-linux, tabc) |
| GitHub search topic:developer-tools -language:HTML (created:>16d) | trial | 2026-12-09 | 12-12: 0 (Xbox-layer lures, '社工库' leaked-data API, agent-switcher noise; harbor held); 12-09: ohmyrust; 12-08: nami |
| Dropped sources (history) | - | - | 12-12: prompt-injection (3 empty after 12-10), agent-memory (4 empty), forensics ('Data Recovery Setup' lures, 1 pick in 4 runs), reverse-engineering (game recomp/jailbreak noise, last pick 12-02), topic:inference (merged); 12-11: firmware, local-first, code-migration, detection; 12-10: cybersecurity/ebpf/secrets/honeypot one-off; 12-08: agent-skills, red-team, rag; github.com/trending/<language> (empty stub) |

## Queries
| query | last yield |
|---|---|
| created:>(now-7d) stars:>300 -language:HTML (broad, sort stars, per_page 50; core since 12-12) | 2026-12-12: 4 (theta, ACE-Music-V1-Flash, atlas, sleepytoken); 2026-12-11: 4 (zword, tear, vercel tui, covex-neuron); ~60% lure/awesome-list/Xbox-layer/'Enhanced fork' noise - verify each |
| topic:security created:>(now-14d) stars:>80 | 2026-12-12: 0 (featured + copied-README PQ, community forks); 2026-12-10: 0; 2026-12-09: mekiki; 2026-12-06: quantum-safe; 2026-12-05: OutsideIn |
| topic:privacy created:>(now-20d) stars:>60 | 2026-12-12: 1 (family-locator; rest LocalSend/Stirling forks, Windows tweakers, 'Enhanced fork' batch); 2026-12-10: 0; 2026-12-09: 0; 2026-12-08: m01-b01-inner |
| pentest in:name,description created:>(now-21d) stars:>40 -language:HTML (rewritten 12-06) | 2026-12-12: 0 (4 results: featured, ARTEX guide lure, ToolBook cheat sheet); 2026-12-10: 0; 2026-12-08: 0; 2026-12-07: argus, VulnDog -> rewrite after 12-14 if still empty |
| topic:llm / mcp / cli created:>(now-9d) stars:>50 | 2026-12-12: mcp 1 (pcb-router); llm/cli 0 ('<SDK> Toolkit' lures, jailbreak repos, Gemini-bridge clones); 2026-12-10: 0; 2026-12-08: 0; 2026-12-07: nanolize, go-anything, fujikit |
| topic:agent / topic:devtools created:>(now-7d) stars:>30-50 | 2026-12-12: 0 (agent: 1 news-title lure; devtools: simbox held) |
| topic:ai-agents / claude-code created:>(now-10d) stars:>120 | 2026-12-12: 0 (video/3D/design skill marketing; atlas came via broad); 2026-12-10: 0; 2026-12-09: 0; 2026-12-08: Clean_your_phone -> rewrite if empty 12-13 |
| topic:developer-tools created:>(now-16d) stars:>60 -language:HTML | 2026-12-12: 0; 2026-12-10: 0; 2026-12-09: ohmyrust; 2026-12-08: nami |
| topic:malware-analysis / ai-security / supply-chain-security created:>(now-30d) stars:>25/30/25 | 2026-12-12: 0; 2026-12-11: 0; 2026-12-10: 2 (airgap, vulncheck) + SAFEAI |
| topic:llm-inference created:>(now-30d) stars:>50 | 2026-12-12: 0; 2026-12-10: 0; 2026-12-09: qwen4_fast; 2026-12-08: openset-llm, megakernel-zoo |
| topic:llm-security created:>(now-30d) stars:>20 | 2026-12-12: 0; 2026-12-11: Tempera; 2026-12-10: 0; 2026-12-09: firebreak, sqlguardllm |
| topic:sandbox created:>(now-21d) stars:>40 -language:HTML | 2026-12-12: 0; 2026-12-11: 0; 2026-12-10: 3 (open-daytona, go-linux, tabc) |
| topic:webassembly created:>(now-21d) stars:>40 -language:HTML (watch since 12-12) | 2026-12-12: 2 (architectura, sidebyside); 2026-12-11: 1 (wasmdroid) |
| topic:virtualization created:>(now-30d) stars:>30 | 2026-12-12: 0 (2 results, candidates); 2026-12-11: 0 |
| topic:binary-analysis / topic:decompiler created:>(now-30d) stars:>30 (trial 12-12) | 2026-12-12: binary-analysis 1 (TypePatchLLM), decompiler 0 |
| topic:testing / property-based-testing created:>(now-21d) stars:>30 (trial 12-12) | 2026-12-12: 0 (wkframes, xcmutate held; GPS-injection noise) |
| NEXT TRIAL (12-13): topic:ghidra OR topic:symbolic-execution created:>(now-30d) stars:>20 (follow TypePatch / architectura); topic:self-hosted created:>(now-14d) stars:>80 -language:HTML (follow family-locator, OpenBot) | - |
| DROPPED (history) | 12-12: reverse-engineering, forensics, prompt-injection, agent-memory; 12-11: threat-detection/detection, local-first, code-migration, firmware; 12-10: moe (merged); 12-08: red-team, agent-skills, rag; 12-07: detection-engineering; 12-06: productivity; 12-05: vulnerability-scanner; one-off 0-yield trials: osint, codex/agent, vulnerability, inference, cryptography/post-quantum, incident-response, cybersecurity/ebpf/secrets/honeypot |

## Selection rules
- New or fast-rising, real working code, clear use case; skip awesome-lists and stubs unless exceptional.
- Skip suspected star-farmed / lure repos: brand-new accounts, language HTML, ~200 stars within days, names like spoofer/bypass/cheat/"runtime"/"hardening tool" downloads. Skip AI jailbreak kits.
- Lure-farm pattern (2026-11-30): batches of "Free <Windows app>" / "<model> Standalone Windows CUDA FP8 portable" / "OSINT for Windows" repos from random-word accounts created the same day with 100-2000 stars; skip whole batch. Broad created:>7d stars:>500 search is now dominated by these.
- More lure batches (2026-12-01): "<crypto> Sniper/MEV/Arbitrage Bot CLI x64" (topic:cli), "<model/app> Fp8 / Windows / Portable" (topic:llm, created same day), "Free Windows <game> modding/tools" (topic:developer-tools). Skip on sight.
- More lure batches (2026-12-02): '<commercial app> Pro for Windows 10/11' in Rust (Fig/Kitty/Tabby terminal, VPN, NI instruments) from random accounts, ~300 stars each; '<Cisco/OpenAI launch …>' news-title repos with null language. Skip on sight.
- More lure batches (2026-12-04): 'Community fork of <hot repo>' / '<hot repo>-extended' / '-community' with null language, created same day, ~210 stars each (kiri, orca, t3code, LocalSend, FreeLLMAPI, Claude-BugHunter); 2026-12-12 variant: 'Unofficial enhanced fork of <Windows app> X.Y' / '<app>-Enhanced' (ExplorerPatcher, QuickLook, Sparrow Wallet, btcrecover...) with null language, ~470 stars each, created 12-10. Skip on sight.
- More lure patterns (2026-12-06): repos whose README is a verbatim copy of another project's (badges/links point to a different owner, e.g. a 'post-quantum-cryptography-rs' copy of dark-bio/crypto-rs) with ~150 stars in 1 day; '<Recovery/Forensics tool> 2026 Setup for Windows' batches with null language; DeepSeek Harness '破甲' (jailbreak) kits under topic:red-team / ai-security, and (12-12) 'A responsible educational guide to <Claude/Gemini/ChatGPT> jailbreaks' null-language batches. Skip on sight.
- More lure patterns (2026-12-08): 'GitHub star audit / trending velocity calculator' repos whose topics include 'how-to-get-github-stars' and link to star-selling sites (gh-star-audit, gh-trending-calc); '<OS> as a windowed app on Windows' PowerShell repos with ~1k stars in 2 days (vphone-windows). Skip on sight.
- More lure patterns (2026-12-10): '<popular SDK/tool> Toolkit / SDK / Knowledge / Lab / Workshop' repos (AI SDK, TanStack AI, GPT Crawler, 'AI Engineering Lab') with null language, created the same day by random-word accounts, ~116 stars each; '<VPN/password manager> Unlimited/<random word>' under cybersecurity/secrets topics; leaked-data lookup APIs ('社工库'). Skip on sight.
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
- A repo split out of a monorepo keeps an old created_at (gpui: 2022, split 12-09): treat the split + Trending delta as the major-release news, and say so in the header (2026-12-10).
- New topic trials surface whole clusters Trending misses (topic:sandbox → go-linux, tabc, kido on 12-10); when a cluster appears, add the adjacent topic as next night's trial.
- A repo with an extreme star burst (sculta: 12k in 5 days) that is absent from Trending is suspicious; hold it as a candidate until Trending or HN corroborates (2026-12-07).
- Announce-only stubs (README + LICENSE, 'source drops next week', curl|sh installers) stay candidates even from reputable orgs (anomalyco/blood, 2026-12-12); feature once code lands.
- A broad created:>7d stars:>300 sweep (sorted by stars, -language:HTML) catches org-backed launches that topic queries miss (zword, tear, vercel tui on 12-11) - run it every night but verify each hit; most of the list is lure/awesome-list noise.

## Recipe proposals
| id | date | proposed change | evidence | status |
|---|---|---|---|---|
| P1 | 2026-12-06 | Remove X from the daily recipe (step 2 'X budget'); keep the X source row as dropped history, re-add only if Kevin asks | 12-01: 3 calls ~0 usable links (t.co unexpanded); 12-02..12-06 skipped 5 runs while HN + topic search filled every area | proposed (auto-applies 2026-12-13; unused 11 runs through 12-12) |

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
- 2026-12-09: published to repo-hunter @ 6fa1062
- 2026-12-10: scheduled run, 13 new repos (4 AI / 4 security / 5 devtools); Trending 4, HN 3, topic searches 7; new sandbox trial yielded 3 + prompt-injection 2, supply-chain revived (2); moe merged into llm-inference, threat-detection fallback 0, firmware 2nd empty; '<SDK> Toolkit' lure batch added; unauth API fine (0 403s); X skipped (P1); trend: whole OSes in unusual hosts (iDroid iOS-on-Android, go-linux, tabc) + isolated/auditable agent execution (airgap, open-daytona, skillaudit).
- 2026-12-10: published to repo-hunter @ 8c51483
- 2026-12-11: scheduled run, 14 new repos (5 AI / 4 security / 5 devtools); Trending 4, HN 1 (underlay), topic searches 9 (new broad created:>7d sweep 4, webassembly trial 1); firmware/local-first/code-migration/detection dropped; virtualization trial 0; unauth core API at 0 -> connector getRepository; X skipped (P1); trend: agents auditing code and being audited (Cloudflare audit skill, Aperture, Tempera) + agent-native low-level tools (zword, tear, Open Factory Spec).
- 2026-12-11: published to repo-hunter @ b0a430e
- 2026-12-12: scheduled run, 14 new repos (5 AI / 4 security / 5 devtools; Crush v1.0 + Cosmopolitan 5.0 as major releases); Trending 2, HN 3, topic searches 9 (broad 4, webassembly 2, binary-analysis 1, privacy 1, mcp 1); broad sweep -> core, webassembly -> watch; prompt-injection/agent-memory/forensics/reverse-engineering dropped; testing/pbt/decompiler trials 0; 'Enhanced fork' + jailbreak-guide lure batches added; unauth API fine (0 403s); X skipped (P1 applies 12-13); trend: coding agents going 1.0/enterprise (Crush, OpenBot, sleepytoken) + local-model/formal RE (TypePatch, Architectura) + Linux VMs in the browser (sidebyside).
