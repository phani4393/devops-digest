# DevOps Digest — 2026-12-07

> Cybersecurity · AI News & Tools · DevSecOps · SRE
> Generated 2026-12-07 07:31 UTC

## 🛡️ Cybersecurity

### 🟡 WATCH · 1. [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)
*The Hacker News* · 2026-12-05

The Canadian Centre for Cyber Security has warned that two now-patched security flaws impacting the Service Provider Console have come under active exploitation in the wild. The vulnerabilities, which were patched by Veeam in August 2026 in version 9.3.0.35057, are listed below - CVE-2026-58072 (CVSS score: 9.0) - A vulnerability allowing arbitrary file write on the management server, which

**🎯 Why it matters:** Worth a scan if you own patching or security posture.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cve-, cvss, exploit, vulnerabilities, vulnerability</sub>

### 🟡 WATCH · 2. [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)
*The Hacker News* · 2026-12-02

The maintainers of Django have released versions 6.1.4, 6.0.11, and 5.2.20 to address seven security vulnerabilities, including a critical security flaw that could potentially enable remote code execution. It's an incomplete fix

**🎯 Why it matters:** Check whether your exposure matches this before an attacker does.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: cve-, cvss, rce, vulnerabilities, vulnerability</sub>

### 🔴 ACT · 3. [Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)
*The Hacker News* · 2026-12-01

Cybersecurity and Infrastructure Security Agency (CISA) on Monday added two security flaws impacting Rejetto HTTP File Server (HFS) and TYPO3 to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerabilities are listed below - CVE-2026-61500 (CVSS v4 score: 9.3) - A use of cryptographically weak pseudo-random number generator

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: cisa, cve-, cvss, exploit, vulnerabilities</sub>

### 🔴 ACT · 4. [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)
*The Hacker News* · 2026-12-07

Attackers are exploiting a previously unknown vulnerability in Outlook Web Access, the webmail interface of on-premises Microsoft Exchange Server, Microsoft said on Sunday. A specially crafted email can run malicious JavaScript in the reader's webmail session when it is opened and certain other interaction conditions are met.

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** If you own security posture, this is worth a 2-minute read.

<sub>matched: cve-, cvss, vulnerability, zero-day</sub>

### 🔴 ACT · 5. [CISA Adds Three Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)
*CISA Advisories* · 2026-12-04

CISA has added three new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities.

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cisa, cve-, vulnerabilities, vulnerability</sub>

## 🤖 AI News & Tools

### 🟡 WATCH · 1. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)
*Hacker News* · 2026-12-05 · 1228 pts

Joint statement from Anthropic and OpenAI on recent advances in cryptography

**🎯 Why it matters:** A shift in the LLM/agent stack worth tracking for your builds.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: anthropic, openai</sub>

### 🟡 WATCH · 2. [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495)
*Hacker News* · 2026-12-06 · 335 pts

Claude now burns your own tokens preparing bug reports for Anthropic

**🎯 Why it matters:** A shift in the LLM/agent stack worth tracking for your builds.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: anthropic, claude</sub>

### 🟡 WATCH · 3. [Mistral Vibe: The coding agent for chonky codebases](https://mistral.ai/products/vibe/)
*Hacker News* · 2026-12-05 · 483 pts

Mistral Vibe: The coding agent for chonky codebases

**🎯 Why it matters:** May alter how you wire AI into real workflows.

**LinkedIn angle:** Worth bookmarking if you're wiring AI into real workflows.

<sub>matched: agent, mistral</sub>

### 🔴 ACT · 4. [Add a knowledge and context layer to Gemini with the Neo4j Agent](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/)
*Google Cloud Blog* · 2026-12-04

With Gemini , you can bring third-party agents from leading enterprise applications into one place and use them together to answer complex questions. Gemini can orchestrate mult

**🎯 Why it matters:** Touches your Salesforce stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Salesforce work — a strong hook for a post tying this to real-world Salesforce experience.

<sub>matched: agent, gemini</sub>

### 🟡 WATCH · 5. [OpenAI mcpfs: MCP Filesystem Tools](https://github.com/openai/mcpfs)
*Hacker News* · 2026-12-05 · 136 pts

OpenAI mcpfs: MCP Filesystem Tools

**🎯 Why it matters:** A shift in the LLM/agent stack worth tracking for your builds.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: mcp, openai</sub>

## 🔐 DevSecOps

### 🔴 ACT · 1. [“I love boring software.” An Amazon EKS veteran makes the case for Kubernetes](https://thenewstack.io/eks-kubernetes-ai-agents/)
*The New Stack* · 2026-12-03

Jesse Butler has been to about 10 KubeCons, by his count. He still likes seeing how many hands go up The post “I love boring software.” An Amazon EKS veteran makes the case for Kubernetes appeared first on The New Stack .

**🎯 Why it matters:** Touches your Kubernetes and EKS stack — likely actionable, not just interesting.

**LinkedIn angle:** For anyone hardening their pipeline, there's a concrete lesson here.

### 🔴 ACT · 2. [Accelerating the adoption of post-quantum cryptography](https://aws.amazon.com/blogs/security/accelerating-the-adoption-of-post-quantum-cryptography/)
*AWS Security Blog* · 2026-12-03

Amazon joined with other leading technology companies to voice support for new guidance from the National Security Agency (NSA) urging companies to adopt post-quantum cryptography (PQC). AWS has been preparing for this transition for more than a decade, and we were among the first companies to develop post-quantum cryptography that was validated by the National […]

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

### ⚪ FYI · 3. [Stop Malicious Dependencies Before they Execute: Evo Dependency Firewall is Launching to Open Preview](https://snyk.io/blog/evo-dependency-firewall-open-preview/)
*Snyk Blog* · 2026-12-01

Protect developers, AI coding agents, and build environments from malicious open source packages with real-time threat intelligence and install-time policy enforcement.

**🎯 Why it matters:** Relevant if you're hardening a pipeline or supply chain.

**LinkedIn angle:** Shifting security left isn't a slogan — this is what it looks like in practice.

<sub>matched: dependency</sub>

### ⚪ FYI · 4. [Snyk Named a Leader in the 2026 Gartner® Magic Quadrant™ for Application Security Testing (AST)](https://snyk.io/blog/snyk-named-leader-2026-gartner-magic-quadrant-application-security-testing/)
*Snyk Blog* · 2026-12-01

Snyk is recognized as a Leader in the 2026 Gartner® Magic Quadrant™ for Application Security Testing (AST).

**🎯 Why it matters:** A concrete pattern for shifting security left.

**LinkedIn angle:** For anyone hardening their pipeline, there's a concrete lesson here.

<sub>matched: snyk</sub>

### ⚪ FYI · 5. [NSA Advises Inventorying Your Cryptography First: Here's How to Start Today](https://snyk.io/blog/nsa-post-quantum-cryptography-inventory-cbom/)
*Snyk Blog* · 2026-12-04

Find quantum-vulnerable algorithms in your code and map the cryptography inherited through libraries, runtimes, and container images. The Snyk Labs toolkit helps teams assess exposure and plan fixes.

**🎯 Why it matters:** A concrete pattern for shifting security left.

**LinkedIn angle:** For anyone hardening their pipeline, there's a concrete lesson here.

<sub>matched: snyk</sub>

## 📈 SRE / Reliability

### 🔴 ACT · 1. [How OTel users can monitor databases natively in Datadog](https://www.datadoghq.com/blog/opentelemetry-native-database-metrics/)
*Datadog Blog* · 2026-12-01

Datadog natively maps OpenTelemetry (OTel) metrics from PostgreSQL, Redis, and MongoDB to its out-of-the-box dashboards, alongside Datadog Agent data.

**🎯 Why it matters:** Touches your Datadog and OpenTelemetry stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: agent, datadog, opentelemetry, otel</sub>

### 🔴 ACT · 2. [Move to OpenTelemetry at your own pace with Datadog OpenTelemetry (DDOT)](https://www.datadoghq.com/blog/datadog-opentelemetry/)
*Datadog Blog* · 2026-12-01

Move to OpenTelemetry one component at a time with Datadog OpenTelemetry (DDOT), which works with your existing pipeline and lets you swap back if needed.

**🎯 Why it matters:** Touches your Datadog and OpenTelemetry stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: datadog, opentelemetry, pipeline</sub>

### 🔴 ACT · 3. [Catch stale AWS Glue data before it impacts your business](https://www.datadoghq.com/blog/aws-glue-data-observability/)
*Datadog Blog* · 2026-12-01

Monitor AWS Glue job performance and Iceberg table quality together with Datadog Data Observability to detect late loads and investigate their causes.

**🎯 Why it matters:** Touches your AWS and Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS/Datadog work — a strong hook for a post tying this to real-world AWS/Datadog experience.

<sub>matched: datadog, observability</sub>

### 🔴 ACT · 4. [Datadog at NeurIPS 2026](https://www.datadoghq.com/blog/ai/datadog-at-neurips-2026/)
*Datadog Blog* · 2026-12-04

Meet Datadog AI Research at NeurIPS 2026 in Sydney. Find out where to visit us in the expo hall and when to join us for a workshop on verifying AI agents.

**🎯 Why it matters:** Touches your Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: datadog</sub>

### 🟡 WATCH · 5. [agento11y: open source safety and observability for local coding agents, by Grafana Labs](https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/)
*Grafana Blog* · 2026-12-02

And you don't have to look far to find examples of agents conspiring, escaping, and doing unexpected things with unexpected consequences. It runs on your machine and gives you that complete picture by plugging into the coding agents you already use, including Claude Code, Cursor, and Codex.

**🎯 Why it matters:** Useful for on-call load, SLOs, or observability cost.

**LinkedIn angle:** Reliability is a feature. Here's a pattern worth stealing.

<sub>matched: agent, claude, copilot, grafana, incident, mcp, observability</sub>


---
*20 items · DevOps Digest*