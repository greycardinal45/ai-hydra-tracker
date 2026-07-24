# Research Scratchpad — Intel Gaps & Missed Coverage

## Period: May 2026 – July 2026
## Date: 23 July 2026
## Owner: Darren Humphries, Group CISO
## Status: RESEARCH — not yet assessed for intel card inclusion

-----

## 1. Potentially Missed Intel — High Relevance

### 1.1 JADEPUFFER — First Fully Agentic Ransomware (Sysdig)

**Source:** Sysdig / BleepingComputer / Forbes / CyberScoop
**Date:** July 2026
**URLs:**
- https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion
- https://www.forbes.com/sites/jonmarkman/2026/07/07/the-first-ransomware-attack-run-from-start-to-finish-by-an-ai-agent/

**Summary:** Sysdig documented the first ransomware operation run entirely by an autonomous LLM agent. JADEPUFFER exploited CVE-2025-3248 (Langflow RCE), then the agent autonomously performed recon, credential theft, lateral movement, persistence, encryption, and ransom note delivery. Adapted in real-time, retrying failed steps within 31 seconds. Sysdig coined the term "Agentic Threat Actor" (ATA).

**VERIFIED 23 July 2026 — partially real, partially overhyped.**

**What is real:** An actual intrusion occurred exploiting CVE-2025-3248 (Langflow RCE, CVSS 9.8). 600+ Base64-encoded Python payloads delivered. Attack chain: dumped PostgreSQL, harvested API keys (OpenAI, Anthropic, DeepSeek, Gemini), enumerated MinIO with default creds, pivoted to MySQL/Nacos via CVE-2021-29441, inserted backdoor admin, encrypted 1,342 Nacos config items with AES_ENCRYPT(), destroyed tables, established cron C2 to 45.131.66[.]106:4444. Strong evidence an LLM generated the payloads: self-narrating code comments, 31-second adaptive diagnostic correction (diagnosed PATH issue, reimported bcrypt, reinserted correctly — 15 lines in 31 seconds), adaptive XML-to-JSON parser rewrite, and critically the ransom note demanded payment to `3J98t1WpEZ73CNmQviecrnyiWrnqRhWNLy` — the canonical example address from Bitcoin developer documentation. That is a classic LLM training-data hallucination. No real attacker would use a documentation example address.

**What is overhyped:** The "fully autonomous" framing. Sysdig itself hedges: "we assess to be the first documented case." They never disclosed whether this was a customer environment, honeypot, or research deployment. They explicitly state: "We have no visibility into JADEPUFFER's system prompt or agent configuration." Independent analysts (Krypt3ia, CSO Online experts Vibhum Dubey and Prashant Sharma) converge on "human-supervised AI agent" — a human selected the target, configured the agent, initiated the operation; the LLM executed the kill chain. The AES encryption key was generated but never stored or transmitted — the attacker cannot decrypt. This is either deliberate destruction or an LLM that didn't understand the operational requirement to retain the key. Forbes (Jon Markman) stripped all Sysdig caveats and called it "start to finish by an AI agent" then pivoted to stock recommendations.

**Framework assessment:** JADEPUFFER sits between the Chinese state actor case (80-90% Claude Code automation with human targeting) and The Gentlemen (AI-assisted development, human field operations). It shows more execution-phase automation than The Gentlemen but less strategic autonomy than "fully autonomous" implies. Most accurate description: "human-initiated, LLM-executed ransomware with adaptive but operationally flawed automation."

**Gap impact:** Reinforces ao-1, ao-2 (both already at EXISTS/PARTIAL). Does NOT demonstrate autonomous target selection (ao-3 stays GAP) or selective IP targeting (ip-1 stays GAP). No status changes warranted. Worth creating an intel card with honest framing — the LLM payload execution is real and novel, the autonomy claim is vendor marketing.

**Priority:** READY FOR CARD CREATION — frame as "LLM-automated ransomware operation" not "fully autonomous agentic ransomware."

-----

### 1.2 Sophos AI Malware Lab — Claude Opus 4.5 + Cursor EDR Evasion Factory

**Source:** Sophos / Dark Reading / Help Net Security
**Date:** 2 June 2026
**URLs:**
- https://www.helpnetsecurity.com/2026/06/02/ai-agents-edr-evasion-techniques/
- https://www.darkreading.com/endpoint-security/attackers-automate-edr-evasion-testing

**Summary:** Sophos uncovered a live threat actor lab using Claude Opus 4.5 as a manager agent coordinating ~80 modules covering 70+ evasion techniques. Payloads tested against live Sophos, CrowdStrike, and Microsoft Defender installations in a CI-like loop. After sufficient iterations, near-universal EDR bypass achieved. Cursor IDE also used for development.

**Preliminary assessment:** This is the weapons foundry (sd-2) operating at industrial scale with AI as the development orchestrator. Maps to ev-2 (EDR-specific evasion, EXISTS — reinforcing), sd-2 (AI-assisted exploit development, EXISTS — reinforcing), and potentially ev-3 (AI real-time evasion, PARTIAL — could strengthen). The CI-like loop against live EDR installations is close to sd-3 (field-to-foundry feedback) but is still human-initiated — the actor decides what to test, the AI executes the iteration. Distinct from The Gentlemen's AI-assisted development because here the AI is specifically orchestrating evasion testing, not just building tools.

**Priority:** HIGH — verify Sophos primary source.

-----

### 1.3 Check Point "AI in the Middle" — AI Services as C2 Proxies

**Source:** Check Point Research
**Date:** February–March 2026
**URL:** https://research.checkpoint.com/2026/ai-in-the-middle-turning-web-based-ai-services-into-c2-proxies-the-future-of-ai-driven-attacks/

**Summary:** Check Point demonstrated that AI assistants supporting web browsing (Microsoft Copilot, xAI Grok) can be abused as covert C2 relays, blending attacker traffic into legitimate enterprise communications. Enables prompt-driven, adaptive malware that autonomously plans operations and prioritises targets.

**Preliminary assessment:** Novel C2 vector not covered by existing APT34/35/MuddyWater cards or the Lumu prediction. Using legitimate AI services as C2 infrastructure is architecturally different from using cloud storage APIs (c2-1) or legitimate remote admin tools (cl-2). The traffic is not just "legitimate-looking" — it IS legitimate AI service traffic. Maps to c2-1 (EXISTS — reinforcing with a novel technique category) and directionally to c2-5 (traffic mimicry). Need to assess: is this demonstrated in the wild or a research POC?

**Priority:** HIGH — verify whether field-deployed or research-only.

-----

### 1.4 Sapphire Sleet (DPRK) — Axios + Mastra AI npm Supply Chain Campaigns

**Source:** Microsoft Security Blog / SANS
**Dates:** 31 March 2026 (Axios), 17 June 2026 (Mastra)
**URLs:**
- https://www.microsoft.com/en-us/security/blog/2026/04/01/mitigating-the-axios-npm-supply-chain-compromise/
- https://www.microsoft.com/en-us/security/blog/2026/06/17/postinstall-payload-inside-mastra-npm-supply-chain-compromise/

**Summary:** North Korean state actor Sapphire Sleet compromised Axios (70M weekly downloads) via malicious versions deploying a cross-platform RAT, then repeated the playbook against Mastra AI (140+ packages in 19 minutes). Microsoft/Google attributed both with high confidence. Repeatable, rapid supply chain playbook targeting AI-adjacent frameworks.

**Preliminary assessment:** Distinct from Mini Shai-Hulud — Shai-Hulud is a self-propagating worm that steals credentials and infects downstream. Sapphire Sleet is state-actor targeted compromise of specific high-value packages. Different lane: state-sponsored supply chain initial access (ia-1, ia-2) rather than autonomous worm propagation. The 19-minute timeline for Mastra is notable — speed of exploitation. The AI-framework targeting (Mastra is an AI agent framework) is interesting but may be opportunistic rather than deliberate AI-targeting.

**CARD CREATED 24 July 2026** — `intel-sapphire-sleet-npm`. Both Microsoft sources verified. Distinct lane from Shai-Hulud (human-directed targeting vs autonomous propagation). No gap status changes; reinforces ia-1, ia-2, pc-1, sd-1, ao-1.

-----

### 1.5 VEXAIoT — Autonomous IoT Exploitation Framework

**Source:** arXiv (2607.09653) / GBHackers / CyberPress
**Date:** July 2026
**URL:** https://arxiv.org/abs/2607.09653

**Summary:** Multi-agent LLM framework for autonomous IoT exploitation achieving 95% success rate across 260 attack executions. Two coordinated agents handle recon/planning and attack execution. Covers 9 of OWASP IoT Top 10 categories including RCE, credential recovery, backdoor creation, and PII extraction. Most attacks complete in under 2 minutes.

**Preliminary assessment:** Extends the autonomous exploitation thesis into IoT — a new environment category. The 95% success rate and 2-minute completion time are comparable to XBOW's performance on web applications. Maps to ia-1, ia-2 (EXISTS — reinforcing in a new domain), ao-1, ao-2 (multi-agent coordination). Does not advance any gap status but broadens the "constrained-problem autonomous exploitation" evidence base.

**Priority:** MEDIUM — reinforcing evidence in a new domain, not a new capability.

-----

## 2. Potentially Missed Intel — Medium Relevance

### 2.1 Check Point AI Security Report 2026

**Source:** Check Point Research
**Date:** 2026
**URL:** https://research.checkpoint.com/2026/ai-security-report-2026/

**Summary:** Documents intrusions where AI autonomously ran exploitation workflows. 5x increase in prompt-injection detections (March–May 2026). AI can turn fresh CVE disclosures into working exploits within hours. 87–93% of organisations experienced high-risk AI interactions monthly.

**Assessment:** Broad vendor report. The "CVE to exploit within hours" claim cross-references with CleverHans's CVE integration and The Gentlemen's same-day patching — both already tracked. The 87–93% high-risk AI interaction stat is new but is a defender-side metric, not an offensive capability. Would be a supporting/contextual card rather than a gap-mover.

-----

### 2.2 FIRST Mid-Year CVE Forecast — 66,000 CVEs Driven by AI Discovery

**Source:** FIRST / Help Net Security / Security Boulevard
**Date:** 15 June 2026
**URLs:**
- https://www.first.org/blog/20260615-vulnerability-forecast-update
- https://www.helpnetsecurity.com/2026/06/15/first-2026-cve-forecast/

**Summary:** FIRST raised 2026 CVE forecast from 59,427 to ~66,000. AI-assisted discovery (Mythos, GPT-5.4-Cyber) is a primary driver. Q1 2026 had 6,420 excess CVEs vs. projection. Microsoft June Patch Tuesday hit record 206 CVEs.

**Assessment:** Quantifies the impact of AI vulnerability discovery on the defensive landscape. Relevant to ia-4 (zero-day discovery, EXISTS) as a volumetric indicator. Cross-references with the existing cross-correlation analysis paper. Worth tracking as contextual evidence but does not move a gap.

-----

### 2.3 GPT-5.5-Cyber — Full Automation for Vulnerability Detection

**Source:** OpenAI / Fluid Attacks / CybersecurityNews
**Date:** July 2026
**URLs:**
- https://fluidattacks.com/blog/gpt-5-4-cyber-gpt-5-5-ai-cybersecurity-future
- https://cybersecuritynews.com/gpt-5-5-cyber/

**Summary:** GPT-5.5-Cyber released with full automation for vulnerability detection and patching. Restricted to "Trusted Access for Cyber" programme. Successor to GPT-5.3-Codex (already tracked at "High" threshold) and GPT-5.4-Cyber.

**Assessment:** Incremental update to existing intel-openai-high card. Could warrant an update to that card's source field or a new card if the capability jump from "High" to "full automation" is material. Verify: what specifically does "full automation" mean vs. the existing "High" classification?

-----

### 2.4 xOffense — Open-Source Multi-Agent Pentest Framework (Qwen3-32B)

**Source:** arXiv (2509.13021v2) / ResearchGate
**Date:** Updated 2026
**URL:** https://arxiv.org/html/2509.13021v2

**Summary:** Multi-agent autonomous pentesting framework using fine-tuned Qwen3-32B achieving 79.17% sub-task completion, outperforming GPT-4 baselines. Specialised agents cover recon, vuln analysis, and exploitation phases. Runs on open-weight models.

**Assessment:** Another open-source autonomous pentesting framework. Distinct from PentAGI but similar in concept. The open-weight model angle is already covered by CleverHans (single-GPU operation) and PentAGI (Ollama support). Reinforcing evidence for ia-1, ia-2, ao-1 — all EXISTS. Would not move any gaps.

-----

### 2.5 LLM Jailbreak Success Rates Hit 97% (Nature Communications)

**Source:** Nature Communications / redteams.ai
**Date:** 2026
**URL:** https://redteams.ai/blog/llm-jailbreaking-2026

**Summary:** Reasoning models can autonomously jailbreak other AI models with 97.14% success rate. NDSS 2026 study found 89.45% of 807,207 LLM-integrated apps showed at least one capability abuse vector. Jailbreak frameworks sold on dark web for $50–200/month.

**Assessment:** Maps to ao-1/ao-2 (model-on-model attacks as a new vector). The 97% success rate quantifies the erosion of guardrails that the Hydra thesis depends on. The dark web pricing ($50–200/month) is a tier accessibility data point. Contextual rather than gap-moving.

-----

### 2.6 AgentCyberRange — Open Benchmark for Frontier AI Cyber Capability

**Source:** arXiv (2606.14295)
**Date:** June 2026
**URL:** https://arxiv.org/abs/2606.14295

**Summary:** First open, multi-range evaluation infrastructure with 110 vulnerabilities across 15 real web apps and 8 enterprise cyber ranges (156 internal hosts). GPT-5.5 achieved 16.1% web exploitation and 31.7% post-exploitation success; with hints 33.0% and 46.3%.

**Assessment:** Provides benchmark data complementary to UK AISI + Palo Alto benchmarks (already tracked). The distinction: this is open infrastructure, enabling reproducible measurement. The success rates are lower than Mythos/frontier trajectory numbers — may represent more rigorous testing. Worth tracking for methodology validation.

-----

### 2.7 SentinelOne 2026 Annual Threat Report — AI Secret Sprawl

**Source:** SentinelOne
**Date:** 24 March 2026
**URL:** https://www.sentinelone.com/press/sentinelones-annual-threat-report-defending-against-the-industrialization-of-the-modern-cyber-breach/

**Summary:** AI-related secrets (OpenAI API keys, Azure OpenAI keys) increased ~140% YoY. "Shadow AI" identified as growing attack surface. Threat actors leveraging automated workflows to accelerate vulnerability scanning, credential harvesting, and lateral movement.

**Assessment:** The "shadow AI" attack surface is a new angle — compromised AI API keys as initial access vectors. Contextual/trend evidence. Not gap-moving.

-----

## 3. CleverHans Attribution Clarification

The existing intel-cleverhans-worm card attributes the research to Ben-Gurion University (arXiv 2606.03811). The research agent found coverage attributing it to University of Toronto / Vector Institute / Cambridge. Need to verify the actual author affiliations from the arXiv paper. If the Toronto/Cambridge attribution is correct, the existing card's source field needs updating. The capability description (runtime CVE ingestion, heterogeneous network propagation, open-weight LLM on single GPU) matches — this appears to be the same paper, not a distinct research output.

**Action:** Verify arXiv 2606.03811 author affiliations. Update intel-cleverhans-worm source if needed.

-----

## 4. Zero-Day Weaponisation — Framing Distinction

### The Problem with the Current Framing

The framework currently tracks ia-5 (zero-day weaponisation) with a logic-flaw vs memory-corruption split. The GTIG evidence moved ia-5 from GAP to PARTIAL based on an AI-developed 2FA bypass — a logic flaw. The implication is that "logic flaws are easy, memory corruption is hard, so ia-5 is PARTIAL."

This framing is incomplete. It conflates the **target class** with the **exploitation difficulty**.

### The Distinction That Matters

**What the Hydra thesis cares about** is not whether AI can find bugs in code via fuzzing, dataset analysis, or OWASP-pattern matching. That is CWE-class vulnerability discovery — input validation failures, injection flaws, authentication bypasses in web applications. Those are ia-4 territory (zero-day discovery, already EXISTS) and have been commoditised by tools like XBOW and Mythos for years.

**What ia-5 (weaponisation) should track** is the ability to turn a discovered vulnerability into a **field-grade exploit** against:

- **Operating systems** — Windows kernel, Linux kernel, macOS, FreeBSD (the Mythos FreeBSD NFS RCE is the benchmark here)
- **Black-box enterprise applications** — SAP, Oracle, Exchange, SharePoint, Active Directory Certificate Services
- **Network security appliances** — FortiGate, Palo Alto PAN-OS, Cisco ASA/IOS, Juniper, Check Point (the devices that sit between the attacker and the target)
- **Hypervisors and cloud infrastructure** — VMware ESXi, Hyper-V, Azure/AWS/GCP control planes
- **Firmware and embedded systems** — BMC/IPMI, UEFI, IoT device firmware

These are **CVE/CVSS-class targets** — assigned CVE identifiers, scored by CVSS, tracked by national vulnerability databases, patched by vendor security advisories. They are the targets that matter for nation-state operations and the Hydra's initial access and lateral movement layers.

### Why This Distinction Matters for the Framework

The current ia-5 PARTIAL assessment is based on a 2FA bypass in a web administration tool. That is a **CWE/OWASP-class** logic flaw — an authentication bypass pattern that any competent web application pentester would test for. It demonstrates AI can find and exploit web app logic bugs autonomously. That is real, but it is not the same as:

- Discovering a memory corruption vulnerability in the Windows kernel and writing a reliable privilege escalation exploit
- Chaining 6 RPC requests against a FreeBSD NFS server for unauthenticated root (CVE-2026-4747 — Mythos did this, but Mythos found it, not weaponised it into a field-deployable exploit)
- Writing a working exploit for a FortiGate SSL-VPN vulnerability that bypasses ASLR and stack canaries on a hardened appliance
- Developing a hypervisor escape from a VM guest to host

The gap between "AI found a logic bug in a web app" and "AI wrote a reliable exploit for a kernel vulnerability in a hardened OS" is enormous. The former is pattern matching against known vulnerability classes. The latter requires understanding memory layouts, bypass techniques for exploit mitigations (ASLR, DEP, CFI, stack canaries), and reliability engineering for exploit stability across different target configurations.

### Proposed Reframing

**ia-5 should be split** or at minimum the assessment should distinguish:

| Sub-capability | Target class | Current evidence | Proposed status |
|---|---|---|---|
| ia-5a: Logic-flaw weaponisation | Web apps, authentication systems, API logic | GTIG 2FA bypass; XBOW 1,060 vulns; Mythos logic-class findings | EXISTS |
| ia-5b: Infrastructure weaponisation | OS kernels, network appliances, hypervisors, firmware | Mythos found vulns in every OS but weaponisation is discovery not exploitation. GPT 5.3-Codex "High" threshold. No documented AI-written kernel exploit or appliance exploit | GAP or early PARTIAL |

**The honest assessment:** AI can discover vulnerabilities in infrastructure targets (ia-4 at EXISTS covers this — Mythos found bugs in every major OS and browser). AI can weaponise logic-class flaws in web applications (ia-5 at PARTIAL is correct for this sub-class). AI has NOT demonstrated reliable weaponisation of infrastructure-class vulnerabilities — the kind that require defeating exploit mitigations, understanding memory layouts, and engineering reliability across configurations.

**The ExploitGym benchmark is relevant here:** ExploitGym contains 898 real-world CVEs. The OpenAI models were being tested against these. The fact that they escaped the sandbox via a zero-day in the proxy rather than solving the benchmark directly does not tell us how many of the 898 CVEs they could reliably exploit. That benchmark performance data — if it exists in the OpenAI disclosure — would be the most relevant evidence for ia-5 assessment.

### What Would Close ia-5b

A documented case of AI autonomously:
1. Discovering a memory corruption vulnerability in an OS kernel, network appliance, or enterprise application
2. Developing a reliable exploit that defeats modern mitigations (ASLR, DEP, CFI)
3. The exploit being field-deployable (works across multiple target configurations, not just one lab setup)

Until that evidence exists, ia-5 should be assessed with this distinction visible — logic-flaw weaponisation is demonstrated, infrastructure weaponisation is not.

-----

## 5. Priority Assessment for Intel Card Creation

| # | Finding | Priority | Gap impact | Recommended action |
|---|---------|----------|------------|-------------------|
| 1 | JADEPUFFER | HIGH | Potential ao-1/ao-2 reinforcement; could be strongest field evidence for autonomous orchestration | Verify primary source, then create card |
| 2 | Sophos AI Lab | HIGH | sd-2 reinforcement; directional for sd-3/ev-3 | Verify primary source, then create card |
| 3 | AI-as-C2-proxy | HIGH | Novel c2-1 technique; directional for c2-5 | Verify research vs field-deployed, then create card |
| 4 | Sapphire Sleet | MEDIUM-HIGH | ia-1/ia-2 reinforcement; state attribution | Create card — Microsoft attribution is strong |
| 5 | VEXAIoT | MEDIUM | Reinforcing in new domain | Create card if IoT extends framework scope |
| 6 | GPT-5.5-Cyber | MEDIUM | Incremental update to existing card | Update intel-openai-high or create new |
| 7 | ia-5 reframing | DISCUSSION | Could split ia-5 or add sub-assessment | Discuss before any gap changes |

-----

## 6. Next Steps

1. Verify JADEPUFFER primary source (Sysdig blog) — was this a real attack or honeypot observation?
2. Verify Sophos AI Lab primary source — was this an in-the-wild discovery or a research demonstration?
3. Verify Check Point AI-in-the-Middle — research POC or field-deployed?
4. Verify CleverHans author affiliations (Ben-Gurion vs Toronto/Cambridge)
5. Discuss ia-5 reframing before any gap changes
6. Create intel cards for verified high-priority findings

-----

**Document prepared:** 23 July 2026
**Classification:** Research scratchpad — not for publication without verification
