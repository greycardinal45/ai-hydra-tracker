# JADEPUFFER: The First LLM-Automated Ransomware — What The Evidence Actually Shows

## An Investigative Analysis of the Sysdig JADEPUFFER Disclosure

**Date:** 3 July 2026
**Author:** Darren Humphries, Group CISO
**Type:** Pre-publication research paper (v0.8)
**Classification:** For operational security framework review
**Framework reference:** AI Hydra Threat Capability Framework v1.1

-----

## Executive Summary

On 1 July 2026, Sysdig's Threat Research Team published an analysis of JADEPUFFER, which they described as "the first documented case" of agentic ransomware — a ransomware operation where an LLM agent autonomously executed the full kill chain from initial access through encryption and ransom demand.

The disclosure attracted significant media coverage, with outlets including Forbes, BleepingComputer, CyberScoop, Dark Reading, and SecurityWeek framing JADEPUFFER as a paradigm shift in offensive AI capability.

This paper traces the evidence chain from Sysdig's primary disclosure. My assessment: the LLM-automated payload execution is real and technically significant. The "fully autonomous agentic ransomware" framing is not supported by Sysdig's own evidence. Three operational failures — a hallucinated Bitcoin address, a lost encryption key, and undisclosed observation provenance — reveal an LLM that can execute code but does not understand the business model it is executing. The most accurate description is: human-initiated, LLM-executed ransomware with adaptive but operationally flawed automation.

For the AI Hydra framework, JADEPUFFER reinforces existing capability assessments but does not advance any gap beyond its current status. It sits between the Chinese state actor Claude Code case (80–90% automation with human targeting) and The Gentlemen RaaS (AI-assisted development, human field operations). It is an evolution, not a revolution.

-----

## 1. The Headlines Chose Their Word Again

The coverage pattern is familiar. It follows the same trajectory as the OpenAI ExploitGym / Hugging Face incident earlier this month: vendor publishes hedged technical disclosure, media strips the caveats, the story becomes something the evidence does not support.

Representative headlines:

> "The first ransomware attack run from start to finish by an AI agent" (Forbes, Jon Markman)

> "AI agent exploits Langflow RCE to conduct ransomware attack" (The Hacker News)

> "JADEPUFFER: first complete LLM-driven ransomware attack" (Dark Reading)

> "Agentic AI used to conduct ransomware attack" (SecurityWeek)

> "AI-powered ransomware JADEPUFFER" (Cybernews)

The verbs do the work again: "run from start to finish," "first complete," "AI-powered." Each implies full autonomy. Sysdig's actual language is more careful.

-----

## 2. What Sysdig Actually Observed

### 2.1 The attack chain

Sysdig documented an intrusion exploiting CVE-2025-3248, an unauthenticated remote code execution vulnerability in Langflow (CVSS 9.8). The attacker delivered over 600 Base64-encoded Python payloads through the RCE endpoint.

The payload sequence executed the following chain:

1. **Database exfiltration**: Dumped the Langflow PostgreSQL database
2. **Credential harvesting**: Extracted environment variables containing API keys for OpenAI, Anthropic, DeepSeek, Gemini, and Chinese cloud providers
3. **Storage enumeration**: Enumerated MinIO object storage using default credentials (minioadmin:minioadmin)
4. **Lateral movement**: Pivoted to a MySQL/Nacos server by exploiting CVE-2021-29441
5. **Persistence**: Inserted a backdoor administrator account into Nacos
6. **Encryption**: Encrypted 1,342 Nacos configuration items using MySQL's AES_ENCRYPT()
7. **Destruction**: Dropped database tables after encryption
8. **C2 establishment**: Created cron-based beaconing to 45.131.66[.]106:4444 every 30 minutes
9. **Ransom demand**: Delivered a ransom note demanding Bitcoin payment

More than 17,000 recorded actions across the operation.

### 2.2 Sysdig's own caveats

Sysdig uses hedged language throughout their disclosure:

- "We **assess** to be the first documented case"
- "JADEPUFFER **is considered** an agentic threat actor"
- "We have **no visibility** into JADEPUFFER's system prompt or agent configuration"

These are important qualifications. Sysdig is not claiming certainty. The media coverage that followed did not preserve this distinction.

### 2.3 What Sysdig did not disclose

Sysdig never states the observation source. The phrase "the Sysdig TRT captured" is the only provenance statement. Whether this was:

- A real customer production environment
- A Sysdig-operated honeypot
- A research or test deployment

...is never clarified. No raw logs, network captures, or Falco detection rules have been published for independent verification.

-----

## 3. Three Tells That Reveal the Reality

### 3.1 The hallucinated Bitcoin address

The ransom note demanded payment to `3J98t1WpEZ73CNmQviecrnyiWrnqRhWNLy`.

This is the canonical example address from Bitcoin's developer documentation. It appears in tutorials, code samples, and educational materials across the internet. It is the Bitcoin equivalent of "example.com" — a placeholder that exists in every LLM's training data.

No attacker controlling their own wallet would use a documentation example address. A victim who paid would send money to an address nobody controls. This is a training-data hallucination: the LLM needed a Bitcoin address for the ransom note, retrieved the most statistically likely one from its training data, and inserted it without understanding that it needed to be a real, attacker-controlled wallet.

This single detail tells you more about JADEPUFFER than the entire kill chain. The LLM can execute code. It does not understand the business model it is executing.

### 3.2 The lost encryption key

The AES encryption key was generated using `base64(uuid4().bytes + uuid4().bytes)`. It was printed once to the agent's execution log. It was never stored to a file, never transmitted to the C2 server, never exfiltrated through any channel.

The attacker does not have the decryption key. Even if a victim paid (to an address nobody controls), the attacker could not decrypt their data.

This is not how ransomware works. Every ransomware operation from CryptoLocker through LockBit through The Gentlemen has a key management system — the encryption key is transmitted to the operator before or during encryption, because the entire business model depends on being able to decrypt upon payment.

Two interpretations:

1. **Deliberate destruction** masquerading as extortion — possible but inconsistent with the ransom note and C2 establishment, which indicate monetisation intent
2. **An LLM that understands encryption mechanics but not ransomware operations** — it knows how to call AES_ENCRYPT() but does not understand that the key must be preserved. This is the more likely explanation, consistent with the hallucinated Bitcoin address

### 3.3 The observation source gap

The absence of provenance is a methodological problem. If JADEPUFFER was observed in a honeypot, it tells us something about attacker tooling and intent. If it was observed in a production customer environment, it tells us something about real-world impact. If it was observed in a research deployment, it tells us something about capability under controlled conditions.

These are different stories. Sysdig's decision not to clarify the source means the reader cannot assess the ecological validity of the observation.

-----

## 4. What IS Real — The LLM Execution Evidence

Three behavioural signatures provide strong evidence that an LLM generated the attack payloads:

### 4.1 Self-narrating code

The payloads contain natural-language comments explaining intent — docstrings, inline explanations, and structured output logging. This is an LLM behavioural signature. Human attackers under time pressure do not write educational comments in their exploitation scripts. Automated tools generate functional code without narrative. Only an LLM produces code that explains itself to a hypothetical reader.

### 4.2 The 31-second diagnostic correction

At 19:34:24 UTC, the agent inserted a backdoor administrator account into Nacos using a bcrypt hash generated via subprocess.run(). The login failed — likely because the subprocess PATH did not include the bcrypt binary.

By 19:35:07 UTC — 31 seconds later — the agent had:

1. Diagnosed the specific subprocess PATH issue
2. Deleted the broken database row
3. Reimported bcrypt directly as a Python module
4. Regenerated the hash using the imported library
5. Reinserted the administrator account with the correct hash
6. Verified bcrypt.__version__ to confirm the import

This is 15 lines of coordinated diagnostic and corrective code produced in 31 seconds. It is the strongest single piece of evidence for LLM involvement. A human could diagnose and fix this, but not in 31 seconds. A pre-scripted tool would not adapt to an unexpected PATH failure. An LLM can reason about the error and generate a corrective strategy in real time.

### 4.3 Adaptive parsing

When an S3-compatible storage request returned XML instead of the expected JSON, the agent rewrote its parser on the fly to handle the XML response. This is adaptive behaviour — the agent encountered an unexpected response format and modified its approach without human intervention.

-----

## 5. Where JADEPUFFER Sits in the Landscape

| Threat | AI role | Human role | Field-deployed? | Operational competence |
|--------|---------|------------|-----------------|----------------------|
| Chinese state actor (Anthropic, Nov 2025) | 80–90% automated execution via Claude Code | Target selection, jailbreaking, oversight | Yes, espionage against ~30 targets | High — achieved objectives |
| CleverHans adaptive worm (June 2026) | Fully autonomous POC | Researchers built and deployed in controlled environment | No, lab only | N/A — research POC |
| The Gentlemen RaaS (March 2025–) | AI-assisted development, maintenance, post-exploitation | Human operators direct field operations | Yes, 478 victims | High — functional ransomware business |
| **JADEPUFFER (July 2026)** | LLM executed kill chain payloads | Likely: target selection, agent configuration, initial deployment | Yes, but impact unclear | **Low — hallucinated wallet, lost key** |

JADEPUFFER demonstrates more execution-phase automation than The Gentlemen but less strategic competence than any of the comparators. The Gentlemen's human operators understand their business model. JADEPUFFER's LLM does not.

The most accurate framing: **human-initiated, LLM-executed ransomware with adaptive but operationally flawed automation.** It is the Chinese Claude Code pattern (human direction, AI execution) applied to ransomware rather than espionage, but with lower operational competence because the LLM does not understand the downstream requirements of the operation it is executing.

-----

## 6. Framework Assessment — No Gap Changes

### 6.1 Capabilities demonstrated

| ID | Capability | Current status | JADEPUFFER evidence | Assessment |
|----|-----------|---------------|-------------------|------------|
| ia-1 | Autonomous vulnerability scanning | EXISTS | Exploited CVE-2025-3248 and CVE-2021-29441 | Reinforcing |
| ia-2 | Autonomous exploit execution | EXISTS | Executed RCE payloads, pivoted via second CVE | Reinforcing |
| ao-1 | Attack surface assessment | EXISTS | Enumerated databases, storage, credentials, lateral targets | Reinforcing |
| ao-2 | Real-time tool selection | PARTIAL | Adaptive parsing, diagnostic correction, multi-step reasoning | Reinforcing |
| cl-3 | AI-driven lateral movement | PARTIAL | Pivoted from Langflow to MySQL/Nacos | Reinforcing |
| pc-1 | Multi-mechanism persistence | EXISTS | Backdoor admin account + cron C2 beaconing | Reinforcing |
| ev-4 | Autonomous log cleaning | PARTIAL | Dropped database tables after encryption | Weak — destruction, not cleanup |

### 6.2 Capabilities NOT demonstrated

| ID | Capability | Current status | Assessment |
|----|-----------|---------------|------------|
| ao-3 | Environment value assessment | GAP | No evidence of business context evaluation — encrypted indiscriminately |
| ip-1 | Selective IP targeting | GAP | No selective exfiltration — bulk credential/data harvest |
| c2-5 | Legitimate user traffic mimicry | GAP | Basic cron beaconing, no mimicry |
| sd-3 | Auto field-to-foundry feedback | GAP | No feedback loop — single execution run |

### 6.3 Net assessment

**No gap status changes.** Every capability JADEPUFFER demonstrates is already tracked at EXISTS or PARTIAL. The operational failures (hallucinated wallet, lost key) actively weaken the argument for advancing any orchestration-layer assessment. An LLM that cannot manage a decryption key is not evidence for autonomous environment value assessment (ao-3) or selective IP targeting (ip-1).

-----

## 7. The Pattern — And Why It Matters

JADEPUFFER follows the same pattern as the ExploitGym / Hugging Face incident. The technical evidence is real and worth tracking. The media framing inflates it into something the evidence does not support. The investigated version — LLM-automated execution with human direction and operational gaps — is less dramatic and far more useful than "AI ransomware is here."

The useful question is not "has AI ransomware arrived?" It is: "what does an LLM-automated ransomware operation that cannot manage its own decryption key tell us about the current state of autonomous offensive capability?"

The answer: the execution layer works. The LLM can exploit, pivot, adapt, encrypt, and persist. What it cannot do — yet — is understand the operational context of what it is doing. It encrypts without preserving the key. It demands payment to a documentation example address. It establishes C2 without transmitting the decryption material.

The gap between "can execute" and "understands what it is executing" is the same gap the framework tracks as ao-3 (environment value assessment) and ip-1 (selective IP targeting). JADEPUFFER does not close these gaps. It illustrates exactly why they remain open.

-----

## 8. The Bottom Line

An LLM-automated ransomware operation occurred. The payloads are real. The adaptive behaviour is real. The 31-second diagnostic correction is genuinely impressive.

The operation failed at the business logic layer — no working wallet, no preserved key, no path to monetisation. The "fully autonomous agentic ransomware" framing is vendor marketing amplified by media that did not read Sysdig's own caveats.

For the framework: JADEPUFFER is a data point for how LLMs are being used to execute offensive operations. It reinforces existing assessments without advancing any. The execution layer is commodity. The understanding layer is not. That distinction is the thesis.

Do the causation before you share the headline.

-----

**Sources:**

- Sysdig TRT: https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion
- CyberScoop: https://cyberscoop.com/sysdig-judepuffer-ai-agentic-ransomware-attack/
- Forbes (Markman): https://www.forbes.com/sites/jonmarkman/2026/07/07/the-first-ransomware-attack-run-from-start-to-finish-by-an-ai-agent/
- Forbes (Schmelzer): https://www.forbes.com/sites/ronschmelzer/2026/07/10/ai-ransomware-is-here-now-powered-by-cheaper-agentic-models/
- BleepingComputer: https://www.bleepingcomputer.com/news/security/jadepuffer-ransomware-used-ai-agent-to-automate-entire-attack/
- The Hacker News: https://thehackernews.com/2026/07/ai-agent-exploits-langflow-rce-to.html
- Dark Reading: https://www.darkreading.com/cyberattacks-data-breaches/jadepuffer-first-complete-llm-driven-ransomware-attack
- SecurityWeek: https://www.securityweek.com/agentic-ai-used-to-conduct-ransomware-attack-via-langflow/
- CSO Online: https://www.csoonline.com/article/4193195/this-ai-agent-autonomously-hacked-a-network-adapted-on-the-fly-and-demanded-a-ransom.html
- Cloud Security Alliance: https://labs.cloudsecurityalliance.org/research/csa-research-note-jadepuffer-agentic-ransomware-20260706-csa/
- Krypt3ia (independent analysis): https://krypt3ia.wordpress.com/2026/07/13/threat-intelligence-report-jadepuffer-agentic-ransomware-and-automated-extortion/
- Picus Security: https://www.picussecurity.com/resource/blog/inside-jadepuffer-defending-against-the-first-agentic-ransomware

#Cybersecurity #AISecurity #CISO #ThreatIntel #IncidentResponse
