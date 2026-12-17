# Research Scratchpad — Intel Gaps & New Developments

## Period: August 2026 – December 2026
## Date: 17 December 2026
## Owner: Darren Humphries, Group CISO
## Status: RESEARCH — not yet assessed for intel card inclusion

-----

## Current Tracker State (as of July 2026)

- **30 intel cards**, last dated 2026-07-23
- **34 capabilities**: 17 EXISTS, 14 PARTIAL, 4 GAP (ao-5, c2-5, sd-3, ip-1)
- **Last changelog entry**: 2026-06-06
- **Scratchpad pending items from July**: Sophos AI Lab (HIGH), Check Point AI-in-the-Middle (HIGH), VEXAIoT (MEDIUM), GPT-5.5-Cyber (MEDIUM), ia-5 reframing (DISCUSSION), CleverHans attribution verification

-----

## 1. High-Priority Findings

### 1.1 exploit_agent — GTIG: Claimed Fully Automated Patch-to-Exploit Pipeline

**Source:** Google Threat Intelligence Group (GTIG Q4 AI Threat Tracker)
**Date:** 16 November 2026
**URL:** https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold
**Intel card created:** 18 November 2026 (intel-exploit-agent)

**Summary:** GTIG reported finding an exposed staging server hosting exploit_agent, a multi-agent framework that chains frontier and locally hosted LLMs. It continuously compares code before and after vendors publish patches, flags likely vulnerabilities, drafts exploits, and runs them — with no human in the loop. Russian-language comments found in the code. Victim telemetry on the server suggested targeting of French media, entertainment, and education sites. GTIG described this as the first observed fully automated discovery-and-exploitation process.

**Key details:**
- Works from published **source-code** patches (N-day) against **web applications** — reads diffs to infer what was fixed, then attacks sites that have not yet been updated
- Multi-agent architecture with both frontier and local models
- Russian attribution rests solely on code comments — contested
- GTIG did not establish that exploit_agent caused the observed compromises (attribution gap noted by multiple analysts)
- Found due to attacker OPSEC error (exposed staging server)

**DISCUSSED 17 December 2026 — Single-source, uncorroborated capability finding.**

The specific tool (exploit_agent) is single-source GTIG. No public repository, no independent forensics, no named actor. No researcher outside GTIG has examined the code. The "fully automated, no human in the loop" characterisation is GTIG's editorial framing, unverifiable without access to the artefact.

**Corroboration assessment:** The underlying capability — AI-driven source-code patch diffing to generate exploits — is independently demonstrated in academic settings (Kang et al. 2024, Patch-to-PoC, CVE-Genie, DoGNAVY-Exploit) and one controlled vendor study (Anthropic Firefox ~1 hour). But all corroborating evidence operates on **source-code diffs against web applications and open-source software**. None addresses binary/firmware patch reverse-engineering against hardened infrastructure targets.

**Critical framing correction (see Section 7):** The real-world threat scenario — reverse-engineering a Patch Tuesday binary update, a Fortinet firmware blob, or a PAN-OS appliance patch into a working exploit — has NO demonstrated AI evidence from any source. The collapsing patch gap for infrastructure devices (Fortinet FortiWeb 6 days, Ivanti ITSM 1 day, Mandiant TTE negative 7 days) is real but currently attributable to human skill and operational tempo, not AI-driven automation.

**The signal to watch for:** When the time between infrastructure patch release and first exploitation shrinks materially beyond current baselines, that is the indicator that AI-driven binary patch reverse-engineering has entered the foundry. As of 17 December 2026, this has not occurred.

**Gap impact:** No status changes. Reinforces ia-2 (EXISTS), ia-5 (PARTIAL — source-code/web app only). Directional for sd-3 (the pipeline architecture exists for source-code targets). Does NOT evidence infrastructure-class weaponisation.

**Priority:** CARD CREATED — see intel-exploit-agent. Framed as uncorroborated single-source capability finding with foundry watchpoint.

-----

### 1.2 ARTEX — State Actor Adoption of Open-Source AI Pentesting Framework

**Source:** Microsoft Threat Intelligence
**Date:** 25 November 2026
**URLs:**
- https://www.helpnetsecurity.com/2026/11/27/artex-ai-pentest-framework-china-north-korea-state-hackers/ (secondary)
- Primary Microsoft blog URL not retrieved — needs verification

**Summary:** Microsoft confirmed that Chinese and North Korean state actors have integrated ARTEX, an open-source AI pentesting framework, into production operations. Named actors: Storm-0940, Storm-3358, Onyx Sleet, Pearl Sleet, Crystal Typhoon, Salt Typhoon. Published on GitHub in July 2026 by user Autumn-27, taken down in October, forks remain. ThreatBook claimed ownership in November and began selling ARTEX Pro. 130+ variants in circulation. FBI and AWS issued separate warnings about ARTEX being used to steal AI and cloud credentials at "industrial scale."

**Key details:**
- Storm-0940 logged 151,000+ failed M365 sign-ins in one password-spraying campaign, peaking at 2,900 failures/minute
- In one case, an AI agent went from searching GitHub for client secrets to extracting data from Azure Key Vault in five minutes
- Microsoft says ARTEX does not introduce new attack techniques — relies on existing pentesting tools
- Microsoft does not link ThreatBook to the attacks

**Preliminary assessment:** Distinct from PentAGI (intel-pentagi) in one critical way: PentAGI is an open-source tool that could be misused. ARTEX is an open-source tool that IS being misused, by named state actors, in production campaigns. This is the commodity-availability thesis proven at the state tier. Maps to ao-1, ao-2 (field deployment evidence), ia-1, ia-2 (reinforcing). The 5-minute GitHub-to-Key-Vault timeline is the tempo compression thesis in one data point.

**Open questions for discussion:**
- Relationship to PentAGI card — should these be distinct or combined?
- Weight of the 151K sign-in figure (brute force, not AI-driven technique selection)
- ThreatBook commercialisation angle — worth tracking or noise?

**Priority:** HIGH — card creation recommended after discussion

-----

### 1.3 CISA and FBI Joint Alert on Agentic Offensive Frameworks

**Source:** CISA (30 November 2026), FBI (5 December 2026, revised 8 December)
**URLs:**
- https://industrialcyber.co/cisa/cisa-warns-agentic-offensive-frameworks-accelerate-cyber-intrusions-urging-stronger-defenses-across-critical-infrastructure/ (secondary)
- Primary CISA.gov URL not retrieved — needs verification

**Summary:** CISA published "Defending Against Malicious Use of Agentic Offensive Frameworks" naming five tools: ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI. FBI followed with a PSA. Both agencies say threat actors are using these to run attacks "from reconnaissance through data exfiltration." CISA's position: these tools speed up existing attacks rather than invent new ones. FBI reportedly says some intrusions went from initial targeting to privileged access in under three hours (single-source claim, unverified against FBI PSA).

**Key details:**
- Five named frameworks — first time US government has formally listed agentic offensive tools
- CISA explicitly states they do not change TTPs or vulnerabilities — they accelerate existing ones
- FBI FLASH reportedly dates ARTEX use since at least August 2026
- Forbes coverage (3 December) frames this as AI agent attacks on government and critical infrastructure

**Preliminary assessment:** Government validation of the agentic offensive thesis. The significance is institutional, not technical — no new capability is demonstrated. The fact that CISA and FBI jointly named five tools in formal advisories within a week means the threat model has crossed from vendor/research reporting into official government threat assessment. Maps to the threat landscape category. Cross-references intel-pentagi (PentAGI is one of the five named tools — it went from open-source project to government-listed threat tool in 20 months).

**Open questions for discussion:**
- Is this worth a standalone card or is it better as context in the ARTEX card?
- The "no new TTPs" framing from CISA — does this undermine or support the thesis?
- Three-hour initial-targeting-to-privileged-access claim needs FBI PSA verification

**Priority:** MEDIUM-HIGH — depends on whether we want institutional validation cards

-----

### 1.4 Unit 42: 10+ Autonomous AI Agent Campaigns (July–September 2026)

**Source:** Unit 42 / Palo Alto Networks
**Date:** 24 November 2026
**URL:** https://unit42.paloaltonetworks.com/autonomous-ai-agent-threat-campaigns/

**Summary:** Unit 42 tracked more than 10 global campaigns between July and September 2026 where attackers deployed autonomous AI agents post-web shell on vulnerable internet-facing web apps. Every campaign began with a web shell. Once agents took over, the median gap between commands fell from 23.9 seconds (human reconnaissance phase) to 1.4 seconds (AI agent phase). No compiled backdoor and no custom C2 framework were recovered. Agents tried multiple privilege escalation techniques sequentially when earlier ones failed, including Copy Fail (CVE-2026-31431), PwnKit (CVE-2021-4034), and CVE-2024-1086, and in one case wrote C code on target.

**Key details:**
- 10+ campaigns = not isolated incidents, it's a pattern
- 23.9s → 1.4s command interval is a measurable tempo shift (17x faster)
- Agents adaptively selected tools — tried Copy Fail, then PwnKit, then 2024-1086, then compiled on target
- No custom tooling recovered — agents used what was available
- All started from web shells on vulnerable internet-facing apps

**Preliminary assessment:** This is the strongest quantitative field evidence for ao-2 (real-time tool selection) at production scale. The 1.4-second median command interval with adaptive technique selection across 10+ independent campaigns is production-validated, field-deployed evidence. Combined with ARTEX state adoption (1.2 above), Chinese 80% campaigns (intel-china-claude, intel-gtig-gtg1002), and exploit_agent (1.1 above), the weight of evidence for ao-2 may now warrant EXISTS status.

**Proposed gap change:** ao-2 from PARTIAL to EXISTS. Field evidence from multiple independent sources: Unit 42 (10+ campaigns), Microsoft (ARTEX state adoption), GTIG (exploit_agent), plus previous evidence from PROMPTSPY, Chinese state campaigns, PentAGI, NodeZero HVT.

**Open questions for discussion:**
- Is 10+ post-web-shell campaigns sufficient for EXISTS, or does the web-shell prerequisite (human initial access) limit the assessment?
- The 1.4s figure — should we verify this against the primary Unit 42 report before using it?
- Copy Fail (CVE-2026-31431) — worth a separate card or just context?

**Priority:** HIGH — card creation recommended. Gap change needs discussion.

-----

### 1.5 Sophos AI Evasion Lab — Claude Opus 4.5 + Cursor EDR Bypass Factory

**Source:** Sophos X-Ops ("Pointing a Cursor at evading detection")
**Date:** 2 June 2026
**URLs:**
- https://www.helpnetsecurity.com/2026/06/02/ai-agents-edr-evasion-techniques/ (secondary)
- Primary Sophos URL not retrieved — needs verification

**Summary:** Sophos X-Ops discovered a threat actor using Claude Opus 4.5 as a manager agent coordinating ~80 modules covering 70+ evasion techniques. Cursor IDE used for development. Payloads tested against live Sophos, CrowdStrike, and Microsoft Defender installations in Windows Server 2022 VMs, with an Ubuntu VM running Sliver C2. Lab provisioned with Ludus. Sophos linked the development activity to known ransomware deployment and data-theft operations.

**Key details:**
- Claude Opus 4.5 as orchestrating agent managing sub-agents for evasion testing, OPSEC hardening, documentation, and lab provisioning
- 80 modules, 70+ bypass techniques
- Tested against three major EDR platforms in a CI-like loop
- Sophos says the AI workflow is NOT autonomous — human review at each iteration
- Attacker's own reports claimed "near-universal EDR bypass" — Sophos's data did NOT back this up
- Linked to actual ransomware and data-theft operations (not research)

**Preliminary assessment:** This is the weapons foundry (sd-2) operating at industrial scale with AI as development orchestrator. The CI-like loop against live EDR installations is the closest real-world analogue to sd-3 (field-to-foundry feedback) — but it's still human-initiated. The actor decides what to test; the AI executes iterations. Distinct from The Gentlemen's AI-assisted development because here the AI is specifically orchestrating evasion testing at scale. Maps to sd-2 (EXISTS — reinforcing), ev-2 (EXISTS — reinforcing), ev-3 (PARTIAL — reinforcing), and directionally to sd-3 (the CI loop pattern exists but human-initiated).

**STATUS:** Was HIGH priority in July scratchpad. Now verified via multiple secondary sources.

**Priority:** HIGH — card creation recommended after discussion

-----

### 1.6 Check Point AI-in-the-Middle — AI Services as C2 Proxies

**Source:** Check Point Research
**Date:** 18 February 2026
**URL:** https://research.checkpoint.com/2026/ai-in-the-middle-turning-web-based-ai-services-into-c2-proxies-the-future-of-ai-driven-attacks/

**Summary:** Check Point demonstrated that Microsoft Copilot and xAI Grok can be weaponised as covert C2 relays via their web browsing and summarisation features. No API keys or user accounts needed. An implant opens an invisible browser window to Copilot or Grok, submits a prompt containing the C2 instruction URL, the AI fetches the URL and returns embedded commands. Traffic goes to ordinary Microsoft/xAI domains, making it indistinguishable from legitimate AI usage at the network layer. Anonymous usage removes traditional kill switches (revoking API keys or accounts). Microsoft reportedly implemented changes to Copilot's web fetch flow; xAI has not publicly commented on Grok.

**Key details:**
- Research POC, not documented in-the-wild deployment
- Two AI platforms tested: Copilot and Grok
- Traffic IS legitimate AI service traffic — not just "looks like" legitimate traffic
- Novel C2 vector distinct from APT34/35/MuddyWater cloud storage abuse
- Anonymous access means no account to revoke
- Check Point also warns the same mechanism enables AI-assisted malware operations (recon, scripting, adaptive decision-making)

**Preliminary assessment:** Novel c2-1 technique category. The existing APT C2 cards (intel-apt34-c2, intel-apt35-c2, intel-muddywater-c2) cover cloud storage and remote admin tool abuse. This is architecturally different — the C2 traffic is routed through an AI reasoning engine, which both relays commands and can generate adaptive instructions. Maps to c2-1 (EXISTS — novel technique reinforcing), and directionally to c2-5 (the traffic IS legitimate AI traffic, though this is channel mimicry not user-behaviour mimicry).

**STATUS:** Was HIGH priority in July scratchpad. Primary source URL confirmed.

**Open questions for discussion:**
- Research POC vs field-deployed: does this limit the card's weight?
- Does AI-as-C2-relay create a new sub-category worth calling out separately from cloud-service C2?
- Copilot remediation status — worth noting or noise?

**Priority:** HIGH — card creation recommended after discussion

-----

### 1.7 AutoBypass — Multi-Agent Autonomous EDR Evasion

**Source:** arXiv 2608.01639
**Date:** August 2026 (preprint)
**URL:** https://arxiv.org/abs/2608.01639v1

**Summary:** Academic proof-of-concept multi-agent system for autonomous EDR evasion. Reported 90% evasion rate against Windows Defender and 86.7% against Trend Micro AV across seven commercial endpoint security platforms. Knowledge-driven multi-agent orchestration approach.

**Key details:**
- Self-reported results from preprint, not independently verified
- Tested against seven commercial EDR platforms
- Academic POC, not field-deployed
- Multi-agent architecture for EDR evasion is a parallel development to the Sophos evasion lab (1.5) — one academic, one criminal

**Preliminary assessment:** Reinforcing evidence for ev-2 (EDR-specific evasion, EXISTS) and ev-3 (AI real-time evasion adaptation, PARTIAL). The parallel between this academic POC and the Sophos-discovered criminal lab is notable — both independently converged on multi-agent AI architectures for EDR evasion testing. Neither advances ao-5 (adaptive evasion vs SOC hunting) because both operate at build/test time, not runtime against active SOC investigation.

**Priority:** MEDIUM — reinforcing evidence in an already-covered area

-----

## 2. Supporting/Contextual Findings

### 2.1 SafeBreach: Frontier AI Zero-Day Lifecycle Data

**Source:** SafeBreach
**Date:** Mid-2026
**URL:** https://www.safebreach.com/blog/frontier-ai-zero-day-data-2026/

**Key data points:**
- AI has changed the shape of the zero-day curve more than its volume
- Fewer than 200 of ~46,000 published CVEs were publicly credited to AI-discovered zero-days (2025 data)
- More of the 2025 rebound attributed to commercial spyware than AI
- Mythos Preview: 32-step corporate attack chain, 3/10 runs. GPT-5.5: same chain, 2/10 runs
- UK AISI expert-level cyber range: GPT-5.5 at 71.4% vs Mythos at 68.6%
- Mandiant M-Trends 2026: mean time-to-exploit fell to negative seven days

**Assessment:** Contextual data. The negative-seven-day TTE figure is significant for the tempo thesis — exploits arrive before patches. The <200 AI-credited CVEs figure is a useful counter-narrative to hyped claims. Likely better as context in an existing card update than a standalone card.

-----

### 2.2 Forescout: AI Exploit Development Benchmark Trajectory

**Source:** Forescout (2026 follow-up to 2025 study)
**Date:** 2026

**Key data points:**
- 2025: 55% of 50 AI models failed basic vulnerability research; 93% failed exploit development
- 2026: Half produced a simple exploit autonomously

**Assessment:** The 93% → 50% failure rate drop in one year is the capability trajectory data point. Reinforces intel-frontier-trajectory. Contextual, not gap-moving.

-----

### 2.3 Armis State of Cyberwarfare Report 2026

**Source:** Armis (4th annual edition)
**Date:** 17 March 2026
**URL:** https://www.armis.com/cyberwarfare/

**Key survey figures:**
- 79% of IT leaders concerned about nation-state AI attacks (up from 73%)
- 54% of organisations reported being affected by an AI-generated or AI-led attack in the past 12 months
- UK: 54% reported state-linked attacks (up from 47%)

**Assessment:** Survey data, not incident data. The 54% AI-attack figure is perception-based. Contextual for the threat landscape but not gap-moving. Likely not worth a standalone card.

-----

### 2.4 TrendAI H1 2026 APT Roundup

**Source:** TrendAI / S2W data
**Date:** August 2026

**Key data points:**
- State-backed attacks from DPRK, China, Russia rose 7.5% in H1 2026
- DPRK: 99 incidents (13.8% jump), most active state actor
- Russia: 26 incidents (30% increase), targeting Ukraine + Poland + Romania
- One AI agent independently ran its own reconnaissance and lateral movement inside a target network (TrendAI report)

**Assessment:** Volumetric trend data. The "AI agent independently ran recon and lateral movement" claim needs primary source verification — could be significant for cl-3 if confirmed. Otherwise, contextual.

-----

## 3. Pending Items from July Scratchpad

### 3.1 VEXAIoT — Autonomous IoT Exploitation (MEDIUM, still pending)

No new information found. The arXiv paper (2607.09653) was identified in July. Still worth creating a card if IoT extends framework scope.

### 3.2 GPT-5.5-Cyber — Full Automation (MEDIUM, still pending)

SafeBreach data (2.1 above) provides some context: GPT-5.5 completed 32-step attack chain 2/10, scored 71.4% on UK AISI cyber range. "Full automation for vulnerability detection and patching" claim from OpenAI still needs primary verification.

### 3.3 ia-4 / ia-5 Reframing Discussion — UPDATED 17 December 2026

**The core problem with the current framing:**

The ia-4 EXISTS assessment is based on Mythos finding bugs in every major OS and browser. The implied threat is that AI discovers and weaponises the kind of vulnerabilities that matter to defenders. But the overwhelming majority of AI-discovered CVEs are **fuzzing-class findings**: input validation failures, buffer overflows in parsers, format string bugs, deserialisation issues. AI is doing what AFL and libFuzzer have done for years, faster and at higher volume. That's an incremental improvement, not a paradigm shift.

**What actually matters for defenders:**
- Authentication bypass in proprietary FortiGate firmware
- Privilege escalation through AD Certificate Services misconfigurations
- Logic flaws in Exchange transport rules or SharePoint auth flows
- Multi-step IAM chain abuse in Azure/AWS control planes
- Business logic errors in SAP, Oracle, or bespoke enterprise applications

These aren't fuzzing targets. They require understanding of business logic, authentication architecture, and trust relationships in proprietary, closed-source systems. The evidence for AI doing any of that autonomously is thin — three exceptions across the entire evidence base:
1. Mythos FreeBSD NFS RCE (CVE-2026-4747) — 6 chained RPC requests, logic-class
2. GTIG 2FA bypass — authentication logic flaw
3. UK AISI "The Last Ones" — 32-step corporate network simulation, 3/10 success

**Revised framing:**

| Capability | Fuzzing-class (input validation, memory corruption) | Logic/architecture-class (auth bypass, IAM chains, business logic) |
|---|---|---|
| AI discovery | EXISTS — proven at scale | Thin. Three exceptions, not a trend. |
| AI weaponisation (source-code targets) | PARTIAL — academic exploit generation from diffs | Near-zero evidence |
| AI weaponisation (infrastructure binaries) | No evidence | No evidence |

**The exploit_agent dimension:** Automated N-day weaponisation via source-code patch diffing is now demonstrated (academic + GTIG claim). But this targets web applications with available source diffs, not compiled firmware or binary patches from infrastructure vendors. The gap between "AI reverse-engineers a source-code patch" and "AI reverse-engineers a Fortinet firmware blob" is the same gap the July scratchpad identified as ia-5a vs ia-5b.

**Watchpoint:** The signal that the foundry component has arrived for infrastructure targets is when the time between infrastructure patch release and first exploitation shrinks materially beyond current human-achievable baselines. As of 17 December 2026, this has not occurred. Current infrastructure exploitation speed (Fortinet 6 days, Ivanti 1 day, Mandiant TTE -7 days) is attributable to human skill and operational tempo.

**Action:** This reframing should be reflected in the framework narrative but does NOT require a gap status change. ia-4 EXISTS is technically correct (AI does find zero-days) but the implied threat overstates what defenders should worry about. Consider adding a framing note to the tracker or a research paper that distinguishes fuzzing-class from logic/architecture-class discovery.

### 3.4 CleverHans Attribution (still pending)

Author affiliations on arXiv 2606.03811 still need verification (Ben-Gurion vs Toronto/Cambridge).

-----

## 4. Proposed Gap Status Changes

### 4.1 ao-2 (Real-time tool selection): PARTIAL → EXISTS?

**Current status:** PARTIAL
**Current source:** PentAGI multi-agent, PROMPTSPY, NodeZero HVT

**New field evidence:**
- Unit 42: 10+ campaigns, Jul–Sep 2026, autonomous agents selecting tools at 1.4s intervals
- ARTEX: 5+ named state actors using AI pentesting framework in production operations
- exploit_agent: Fully automated exploit generation and deployment, no human in loop
- Previous: PROMPTSPY runtime, Chinese 80% campaigns, PentAGI, NodeZero HVT

**Argument for EXISTS:** Unit 42 documented 10+ campaigns in the wild. ARTEX is confirmed by Microsoft at state-actor scale. exploit_agent operates fully autonomously. The threshold for EXISTS is "production-validated, field-deployed evidence" — multiple independent sources now provide this.

**Argument against EXISTS:** Unit 42 campaigns started from web shells (human initial access). ARTEX "does not introduce new techniques" (Microsoft). exploit_agent was found on a staging server, not confirmed in active use against targets. The tool selection may be "try A, if fail try B, if fail try C" rather than context-aware strategic selection.

**Discussion needed before moving.**

-----

### 4.2 All Other Gaps — No Change Proposed

- **ao-5 (adaptive evasion vs SOC hunting):** Stays GAP. Sophos lab and AutoBypass are build-time evasion, not runtime adaptive evasion against active SOC hunting.
- **c2-5 (legitimate user traffic mimicry):** Stays GAP. Check Point AI-in-the-Middle is channel mimicry (using AI services as relay), not user-behaviour mimicry (generating traffic patterns matching target environment baseline).
- **sd-3 (auto field-to-foundry feedback loop):** Stays GAP. exploit_agent is patch-to-exploit (foundry-to-field), not field-agent-to-foundry. Sophos lab is human-initiated CI loop. Strongest directional signals yet, but neither is the autonomous "field agent requests a capability, foundry builds it, field agent deploys it" loop that sd-3 describes.
- **ip-1 (selective IP targeting):** Stays GAP. No new evidence of mission-objective IP exfiltration under adversarial conditions.

-----

## 5. Priority Assessment for Card Creation

| # | Finding | Priority | Gap Impact | Recommended Action |
|---|---------|----------|------------|-------------------|
| 1 | exploit_agent (GTIG) | HIGH | sd-3 directional, ao-2 field evidence | Discuss, then card |
| 2 | ARTEX state adoption (Microsoft) | HIGH | ao-1/ao-2 reinforcement, tier collapse | Discuss, then card |
| 3 | CISA/FBI agentic alert | MEDIUM-HIGH | Institutional validation | Discuss whether standalone |
| 4 | Unit 42 10+ campaigns | HIGH | ao-2 EXISTS candidate | Discuss gap change, then card |
| 5 | Sophos evasion lab | HIGH | sd-2/ev-2/ev-3 reinforcement | Discuss, then card |
| 6 | Check Point AI-in-the-Middle | HIGH | Novel c2-1, c2-5 directional | Discuss, then card |
| 7 | AutoBypass | MEDIUM | ev-2/ev-3 reinforcement | Discuss whether standalone |
| — | SafeBreach zero-day data | LOW | Contextual | Update existing card or skip |
| — | Forescout trajectory | LOW | Contextual for intel-frontier-trajectory | Update existing card or skip |

-----

## 6. Verification Needed Before Card Creation

1. **exploit_agent:** Read primary GTIG report at cloud.google.com. Verify French targeting claim. Verify "no human in the loop" vs "exposed staging server" — was it actively running or just found?
2. **ARTEX:** Find primary Microsoft blog URL. Verify named actor list. Verify 151K sign-in figure.
3. **CISA/FBI:** Read primary CISA advisory and FBI PSA. Verify three-hour claim. Get exact framework list.
4. **Unit 42:** Read primary report. Verify 1.4s figure and 10+ campaign count.
5. **Sophos:** Find primary Sophos X-Ops URL. Verify "80 modules" and "linked to ransomware operations" claims.
6. **CleverHans:** Verify arXiv 2606.03811 author affiliations (Ben-Gurion vs Toronto/Cambridge).

-----

-----

## 7. Infrastructure Weaponisation Watchpoint

**Added 17 December 2026 after discussion.**

The collapsing patch gap for infrastructure devices is real and measurable:
- Fortinet FortiWeb CVE-2026-142383: 6 days from patch to exploitation
- Ivanti ITSM CVE-2026-126124 (CVSS 10.0): 1 day
- Ivanti Connect Secure CVE-2026-104935: zero-day chain, fully patched still compromised
- NemesIIS CVE-2026-142748 (IIS/ASP.NET): hours
- Cisco exec claim: 10–15 minutes to exploit, 45 days to patch (vendor quote)
- Mandiant M-Trends 2026: mean TTE = negative 7 days

**None of these attribute the speed to AI.** Current infrastructure exploitation speed is attributable to established human reverse-engineering tradecraft, pre-existing zero-day knowledge, or leaked exploit details. The mechanisms are well-understood and do not require an AI explanation.

**The foundry signal:** When the time between binary/firmware patch release and first in-the-wild exploitation for infrastructure targets (FortiGate, PAN-OS, Cisco ASA, ESXi, Windows kernel) shrinks materially beyond the current human-achievable baselines documented above, that is the indicator that AI-driven binary patch reverse-engineering has entered the weapons foundry. This would be a genuine gap-mover for ia-5 (infrastructure-class weaponisation) and a strong signal for sd-3.

**Current assessment (17 December 2026):** This has not occurred. Monitor quarterly.

-----

**Document prepared:** 17 December 2026
**Classification:** Research scratchpad — not for publication without verification and discussion
