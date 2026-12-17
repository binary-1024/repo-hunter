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

## X budget (retired)
- Removed 2026-12-13 by P1 (X unused 11 runs, ~0 usable links); re-add only if Kevin asks.

## Sources
| source | tier | last useful | notes |
|---|---|---|---|
| github.com/trending (daily, weekly) | core | 2026-12-17 | 12-17: 2 picks (openai/plugins +1238 2nd night >600, claude-code-best-practice +1270); daily 5/11 featured, weekly 11/17; gemini-skills +242 / superpowers +576 / fiber +388 / trivy +366 -> below old-repo bar; 12-16: 2 picks (mattpocock/skills +1313, passenger +521); daily 3/12 featured; httpFetch truncates at 512KB -> curl to /tmp + python parse; 12-15: 2 picks (hermes-agent +671 2nd night >600, rusty-teams +616); daily 3/11 featured + 4 cand, rest off-focus (Kronos finance model, adult client, openai/plugins +62); weekly 13/17 featured; 12-14: 2; 12-13: 1; 12-12: 2. Fetch with curl; parse <article class="Box-row"> (h2 href, p.col-9, programmingLanguage, 'N stars today'); daily list ~11-13 entries |
| GitHub search created:>7d sorted by stars, per topic + broad sweep | core | 2026-12-17 | 12-17: 21 queries, 2 x 403 recovered after 55s; core /repos quota 0 at start -> connector get_repository; picks: ai-agent 2 (stardive, AI-IAM), static-analysis 1 (unslop-godot), broad -> opensky (cand, shared HN); 12-16: 19 queries, 6 x 403 all recovered after 50s; picks: computer-use 1 (DeskDive, shared HN), mcp/broad -> omega (cand), pentest -> ARTEX-CC (cand); 12-15: 24 queries at 7s pacing, 0 search 403s; picks: coding-agents 2 (SakanaCode, owlr-ai), robotics 1 (InSpatio-R2S2R), malware 1 (Malhound), supply-chain 1 (git-bouncer); broad 0 (Skydive-clone burst held); 12-14: 9; 12-13: 8. Use unauth api.github.com/search paced 7s; READMEs via raw.githubusercontent.com; connector get_repository when core /repos 403s (12-15 again after ~25 calls) |
| Hacker News front page / Show HN | core | 2026-12-17 | 12-17: 6 picks (opensky 557, DirtyWrap via oss-sec link 519, pgbouncer 1.26.2 244, Ladybird 2026.51.0 131, undertone Show 122, LoomNano 101); 12-16: 7 picks (hotd0g 2321, openpilot 1.0 963, zruby 283, amda Show 181, fibmalloc 178, kzoacn/math 162, DeskDive Show 30); 12-15: 7 picks (grad Show 206, keytremor 386, gpui-kit 1.0 241, rails-formal 61, tabretake Show 47, skill-validator Show 30, pqsniff 13); Skydive 1522 / Gemini Agent 580 / 'I got hacked' 356 / Kryptos-Predator 277 -> trend only; 12-14: 1; 12-13: 4. Use Algolia front_page + show_hn + search_by_date url:github.com; grep product sites for github.com links; check release published_at <=48h for old repos |
| GitHub search topic:webassembly (trial 12-11, watch 12-12, demoted 12-15) | trial | 2026-12-12 | 12-15: 0 (HarmoChrono, Vestra, foil again); 12-14: 0; 12-13: 0; drop if still 0 through ~12-22 |
| GitHub search topics malware-analysis / ai-security / supply-chain-security / llm-security (created:>30d; llm-security merged 12-15) | trial (demoted 12-09) | 2026-12-15 | 12-15: malware 1 (Malhound), supply-chain 1 (git-bouncer), ai-security/llm-security 0 (ZERO-X 破甲, jailbreak guides, ARTEX-CC cand); 12-14: ai-security 1; 12-13: ai-security 1; promote to watch if >=1 again by 12-18 |
| GitHub search topic:self-hosted (trial 12-13, watch 12-14) | watch | 2026-12-14 | 12-15: 0 (Brazil CRM apps, freellmapi fork lure, corpdock); 12-14: 2; 12-13: 3 |
| GitHub search topic:homelab / static-analysis / penetration-testing (trial 12-14; memory-safety dropped 12-16) | trial | 2026-12-16 | 12-16: penetration-testing -> ARTEX-CC (long-held cand), homelab/static-analysis 0; 12-15: all 0 (ForgeScope/envy-ast cand, crysl HTML lure, Mk-Lang only); 12-14: homelab 1, static-analysis 1, penetration-testing 1, memory-safety 0; drop memory-safety after 1 more empty run |
| GitHub search topic:robotics / embodied-ai / android (trial 12-15) | trial | 2026-12-15 | 12-15: robotics 1 (InSpatio-R2S2R), embodied-ai 0 (VLX-Decide cand, Luban), android 0 (LSPosed module, face-SDK, DPI-bypass forks); coregold news-title lures appear under robotics |
| GitHub search topic:computer-use (trial 12-16) | trial | 2026-12-16 | 12-16: 1 pick (DeskDive) + 3 cand; whole Skydive-clone cluster |
| Dropped sources (history) | - | - | 12-16: memory-safety (3 empty runs); 12-15: ghidra (3 empty runs; only 'Nsa Ghidra for Windows' lures), privacy-tools/encryption one-off trials (0); llm-security merged into ai-security row; 12-14: binary-analysis/decompiler/testing/pbt (3 empty runs; 1 pick total), llm-inference (single-model speed engines only; last pick 12-09), developer-tools (Gemini-bridge/account-switcher noise; last pick 12-09); 12-13: X searches (P1), sandbox, virtualization; 12-12: prompt-injection, agent-memory, forensics, reverse-engineering, topic:inference; 12-11: firmware, local-first, code-migration, detection; 12-10: cybersecurity/ebpf/secrets/honeypot; 12-08: agent-skills, red-team, rag; github.com/trending/<language> |

## Queries
| query | last yield |
|---|---|
| created:>(now-7d) stars:>300 -language:HTML (broad, sort stars, per_page 50; core since 12-12) | 2026-12-15: 0 (freefall Skydive clone held; 51bodila/'Enhanced fork' noise); 2026-12-14: 1; 2026-12-13: 2 |
| topic:security created:>(now-14d) stars:>80 | 2026-12-15: 0 (post-quantum copy, BugHunter fork, captcha bypass lures); 2026-12-14: 1; 2026-12-13: 1 |
| topic:privacy created:>(now-10d) stars:>15 -language:HTML -language:Rust (rewritten 12-17 after 0 on 12-16/12-17; Rust 'for Windows' lures + LSPosed noise) | 2026-12-17: 0 (all-uncensored-ai, Opusetta, Rust lures); 2026-12-16: 0 (Opusetta LSPosed, Enhanced-fork lures); 2026-12-15: 1 (keytremor, shared with HN; rest lures) -> keep; 2026-12-14: 0; 2026-12-13: 0; rewrite if 0 on 12-16 and 12-17 |
| topic:penetration-testing created:>(now-30d) stars:>30 -language:HTML (rewritten 12-14) | 2026-12-15: 0 (ZERO-X 破甲, ARTEX-CC cand); 2026-12-14: 1 (Ncode) |
| topic:llm / mcp / cli created:>(now-9d) stars:>50 | 2026-12-15: 0 (Skydive clones held, jailbreak kits, Antigravity quota tools); 2026-12-14: mcp 1; 2026-12-13: llm 1 |
| topic:ai-agent created:>(now-7d) stars:>40 -language:HTML (trial 12-14) | 2026-12-15: 0 picks, 2 cand (freefall, localdive); Live2D studio, fanqie novel CLI noise |
| topic:coding-agents created:>(now-14d) stars:>40 -language:HTML (rewritten 12-13) | 2026-12-15: 2 (SakanaCode, owlr-ai); 2026-12-14: 1 (git-mq); coregold lures |
| topic:malware-analysis / ai-security / supply-chain-security / llm-security created:>(now-30d) stars:>25/30/25/20 | 2026-12-15: malware 1 (Malhound), supply-chain 1 (git-bouncer); 2026-12-14: ai-security 1; 2026-12-13: ai-security 1 |
| topic:webassembly created:>(now-21d) stars:>40 -language:HTML (trial again 12-15) | 2026-12-15: 0; 2026-12-14: 0; 2026-12-13: 0; 2026-12-12: 2 |
| topic:self-hosted created:>(now-14d) stars:>80 -language:HTML (watch 12-14) | 2026-12-15: 0; 2026-12-14: 2; 2026-12-13: 3 |
| topic:homelab created:>(now-14d) stars:>60 -language:HTML (trial 12-14) | 2026-12-15: 0; 2026-12-14: 1 (lookout) |
| topic:static-analysis created:>(now-30d) stars:>30 (trial 12-14) | 2026-12-17: 1 (unslop-godot); 2026-12-15: 0 (ForgeScope, envy-ast cand); 2026-12-14: 1 (ael) |
| topic:robotics / topic:embodied-ai created:>(now-14d) stars:>40; topic:android created:>(now-14d) stars:>80 -language:HTML (trial 12-15) | 2026-12-15: robotics 1 (InSpatio-R2S2R), embodied 0, android 0 |
| topic:computer-use created:>(now-7d) stars:>40 -language:HTML (trial 12-16) | 2026-12-17: 0 new picks (8 more Skydive clones; stardive came via ai-agent); 2026-12-16: 1 (DeskDive) + cand icode-dive, NanoSkydive |
| topic:gpu created:>(now-14d) stars:>40 -language:HTML (trial 12-17) | 2026-12-17: 0 (only a Rust 'expansion library' lure); drop after 2 more empty runs |
| DROPPED (history) | 12-15: topic:ghidra, privacy-tools/encryption one-offs; llm-security merged into malware/ai-security row; 12-14: pentest in:name (rewritten), topic:agent/devtools (rewritten to ai-agent), developer-tools, llm-inference, binary-analysis/decompiler, testing/pbt, symbolic-execution (merged); 12-13: sandbox, virtualization, ai-agents/claude-code; 12-12: reverse-engineering, forensics, prompt-injection, agent-memory; 12-11: threat-detection, local-first, code-migration, firmware; 12-10: moe; 12-08: red-team, agent-skills, rag; 12-07: detection-engineering; 12-06: productivity; 12-05: vulnerability-scanner; one-off: osint, codex/agent, vulnerability, inference, cryptography/post-quantum, incident-response, cybersecurity/ebpf/secrets/honeypot |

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
- More lure patterns (2026-12-13): one account shipping several 1k-6k-star repos within days on 'uncensored AI' / quant-trading-math / 'awesome <AI> trading' themes (51bodila, RitOnchain); 'coregold-usdt-vcc-<news headline>-guide' null-language news-title repos under topic:agent / pentest. Skip on sight.
- More lure patterns (2026-12-15): '<famous commercial/government tool> is a ... suite from <vendor> for Windows' repos in Rust/NOASSERTION from random accounts, created 12-13/14 (nsa-ghidra, autodesk-robot-structural-analysis-2026) under topic:ghidra / malware-analysis. Skip on sight.
- Repos created >1 year ago qualify only with a verified Trending/daily delta (e.g. +700/day), or with a major release published within ~48h that is itself the news (e.g. minisign 2.0.0, labeled 重大版本).

## Lessons
- Trending page parser can mis-attach weekly deltas when an entry's description is missing; only quote a delta when the block parses cleanly.
- If a digest for the date already exists (e.g. manual afternoon run), append an evening edition rather than overwrite.
- When Trending is saturated with already-featured repos (2026-12-01), topic searches + HN carry the run; check repo tree/contributors to separate real projects from lures.
- GitHub search hits a rate limit even at 7s pacing some nights (12-13: 403 at query 15 of 27); keep the 50s wait-and-retry in the search script and run highest-yield queries first.
- Unauthenticated api.github.com /readme hits 403 quickly; read READMEs with the GitHub connector getFileContents instead.
- Self-reported benchmarks (speedups, token savings, download counts) must be labeled as self-reported in the entry.
- GitHub connector search_repositories (write_to_file) returns truncated items; use unauthenticated api.github.com/search/repositories paced 7s apart (10/min), and raw.githubusercontent.com/<repo>/HEAD/README.md for READMEs (no rate limit hit).
- HN posts often link a product site, not GitHub (CleanYourTV): grep the site for a github.com link before discarding.
- Unauthenticated /stargazers with starred_at returns 401 (needs auth); for old repos rely on Trending deltas or release date + HN, not star velocity (2026-12-06).
- Old repos reappearing on Trending with a big jump (shannon +78 on 12-13 -> +672 on 12-14) are worth re-checking each night; treat ~+600/day on a focus-area repo as qualifying and say it is an old repo (2026-12-14).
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
- A big product launch on HN (OpenAI Skydive 1522, 2026-12-15) spawns same-day 'open-source alternative to <product>' repos with 1-3k stars in hours (freefall 2.6k on day 0); even from an older real account, hold as candidate until day 2 / Trending corroborates, and mention the cluster in the trend section.
- 2026-12-15: unauth core /repos 403'd after ~25 calls (shared IP) while search stayed fine; connector get_repository (write_to_file) returned full objects - use it for the final star check.

- 2026-12-16: httpFetch caps bodies at 512KB, so the Trending page and per_page=50 search JSON come back truncated (0 rows / JSON parse error); fetch Trending with curl to /tmp and keep search per_page <=40 with maxBytes 524288.
- A big HN security headline repo (hotd0g iOS 0day, 2321) can be featured with impact/scope/defensive framing only; leave out the bug walkthrough the README contains.

- 2026-12-17: HN security headlines that link a mailing list (oss-sec) often carry the GitHub PoC link inside the post; grep the post for github.com before discarding, and feature only with patched-version / mitigation framing.
- 2026-12-17: unauth core quota was 0 at run start again (shared IP, reset hours away); go straight to connector get_repository / listReleases / getReleaseByTag for verification and release notes.

## Recipe proposals
| id | date | proposed change | evidence | status |
|---|---|---|---|---|
| P1 | 2026-12-06 | Remove X from the daily recipe (step 2 'X budget'); keep the X source row as dropped history, re-add only if Kevin asks | 12-01: 3 calls ~0 usable links (t.co unexpanded); 12-02..12-12 skipped 11 runs while HN + topic search filled every area | applied 2026-12-13 (auto) |

## Run log
- 2026-11-29..11-30 (summary): first manual digest + evening edition (30 repos, skills-economy / agent-peripherals trends), 11-30 run 14 repos (agent guardrails); published @ 7ffd86c, f741b8e.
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
- 2026-12-12: published to repo-hunter @ 702a5b4
- 2026-12-13: scheduled run, 13 new repos (4 AI / 5 security / 4 devtools); Trending 1 (llmfit), HN 4 (safe-c, rscode, egron, pwb), topic searches 8 (new self-hosted trial 3, broad 2, llm/ai-security/security 1 each); P1 applied (X row -> dropped); sandbox/virtualization dropped, ai-agents/claude-code rewritten to coding-agents; ghidra/symbolic-execution trials 0; 51bodila/coregold lure batches added; 1 search 403 (recovered); trend: AI rewrites with published cost (RSCode ~$10k) vs. retrofitting safety (Safe C) + agent infra moving onto the GPU (GCPU) + no-vendor-cloud self-hosting (keystone, egron, VoxAuth, tailremote).
- 2026-12-13: published to repo-hunter @ 8f0107b
- 2026-12-14: scheduled run, 13 new repos (4 AI / 5 security / 4 devtools); Trending 2 (hyperframes, shannon), HN 1 (pirateface_cli), topic searches 9 + 1 candidate (ontology-anything); self-hosted -> watch; new trials static-analysis/penetration-testing/homelab 1 each, memory-safety 0; binary-analysis/decompiler/testing/pbt, llm-inference, developer-tools dropped; agent/devtools rewritten to ai-agent; 2 search 403s (recovered); trend: agents getting hands (phone, Blender, video) + constraints that can fail a build (git-mq, AEL) + evidence-first AI pentesting (Shannon, Baiz, Ncode).
- 2026-12-14: published to repo-hunter @ 4b58adf
- 2026-12-15: scheduled run, 14 new repos (5 AI / 4 security / 5 devtools; gpui-kit 1.0 as major release, hermes-agent as old repo on 2nd >600/day night); Trending 2 (hermes-agent, rusty-teams), HN 7 (grad, keytremor, gpui-kit, rails-formal, tabretake, skill-validator, pqsniff), topic searches 5 (coding-agents 2, robotics trial 1, malware 1, supply-chain 1); webassembly -> trial, llm-security merged into ai-security row, ghidra + privacy-tools/encryption dropped; ai-agent trial 0 picks (2 cand); Skydive-clone burst (freefall) held; 0 search 403s, core /repos 403 -> connector; trend: same-day open-source clones of voice computer-use agents + visible/lintable agent work (owlr, skill-validator, SakanaCode modules) + developer endpoint as attack surface (git-bouncer, keytremor, pqsniff).
- 2026-12-15: published to repo-hunter @ 24acd90
- 2026-12-16: scheduled run, 11 new repos (4 AI / 3 security / 4 devtools; openpilot v1.0 as major release, mattpocock/skills as old repo +1313); Trending 2, HN 7, candidates promoted 2 (omega, ARTEX-CC); computer-use trial 1 pick + 3 cand; memory-safety dropped; 6 search 403s all recovered; freefall 14.2k but off Trending -> held; trend: Skydive-clone wave day 2 + long-running agents (openpilot 1.0, Omega) + unverified security headlines (iOS 0day, AI-generated ECDLP preprint).
- 2026-12-16: published to repo-hunter @ 61bb294
- 2026-12-17: scheduled run, 11 new repos (4 AI / 4 security / 3 devtools; pgbouncer 1.26.2 + Ladybird 2026.51.0 as releases, openai/plugins + claude-code-best-practice as old repos >600/day); HN 6, Trending 2, search 3; opensky promoted from cand after HN 557; freefall 23.5k still off Trending -> held; topic:privacy rewritten, gpu trial 0; core API quota 0 -> connector; trend: Skydive clones reach phones (stardive) + agent packaging formats (Codex plugins / Gemini skills / .claude) + patch week (Dirty Wrap kTLS LPE, PgBouncer 10 CVEs).
