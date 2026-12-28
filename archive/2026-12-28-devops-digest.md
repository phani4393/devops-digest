# DevOps Digest — 2026-12-28

> Cybersecurity · AI News & Tools · DevSecOps · SRE
> Generated 2026-12-28 05:45 UTC

## 🛡️ Cybersecurity

### 🟡 WATCH · 1. [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)
*The Hacker News* · 2026-12-24

Multiple security vulnerabilities impacting Trellix HX appliances have come under active exploitation, European cybersecurity agencies have warned. The three critical-severity security flaws are listed below - CVE-2026-107101 (CVSS score: 9.2) - An authentication bypass via host header injection vulnerability that could allow an attacker to gain access to protected information.

**🎯 Why it matters:** Check whether your exposure matches this before an attacker does.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: cve-, cvss, exploit, vulnerabilities, vulnerability</sub>

### 🔴 ACT · 2. [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)
*The Hacker News* · 2026-12-24

Cybersecurity and Infrastructure Security Agency (CISA) on Wednesday added four vulnerabilities impacting Six Apart Movable Type and Quantum CatDV Server to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerabilities are listed below - CVE-2026-156441 (CVSS v3 score: 9.1) - A missing authentication for critical function

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cisa, cve-, cvss, exploit, vulnerabilities</sub>

### 🔴 ACT · 3. [CISA Adds Four Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog)
*CISA Advisories* · 2026-12-23

CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. CVE-2026-125615 Six Apart Movable Type OS Command Injection Vulnerability CVE-2026-144980 Six Apart Movable Type Observable Discrepancy Vulnerability CVE-2026-156441 Quantum CatDV Server Missing Authentication for Critical Function Vulnerability CVE-2026-156442 Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise.

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: cisa, cve-, vulnerabilities, vulnerability</sub>

### 🔴 ACT · 4. [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)
*The Hacker News* · 2026-12-22

Apple on Monday released a new version of iOS and iPadOS to address a security flaw that it said may have been exploited in sophisticated attacks. The iPhone maker said the issue was addressed by restricting

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** If you own security posture, this is worth a 2-minute read.

<sub>matched: cve-, cvss, vulnerability, zero-day</sub>

### 🔴 ACT · 5. [PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/)
*BleepingComputer* · 2026-12-24

Printing software company PaperCut is warning that hackers are using AI tools to exploit complex chains of vulnerabilities in internet-facing NG and MF servers. [...]

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: exploit, vulnerabilities, zero-day</sub>

## 🤖 AI News & Tools

### 🟡 WATCH · 1. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657)
*Hacker News* · 2026-12-28 · 683 pts

Anthropic engineer confirms putting a trojan in Claude Desktop

**🎯 Why it matters:** Changes what's possible (or cheaper) in your AI tooling.

**LinkedIn angle:** The AI tooling landscape moved again — here's why it matters for builders.

<sub>matched: anthropic, claude</sub>

### 🟡 WATCH · 2. [Anthropic engineer: "Claude should be allowed to kill in some circumstances"](https://twitter.com/nicodalporto/status/2137242152950452287)
*Hacker News* · 2026-12-27 · 191 pts

Anthropic engineer: "Claude should be allowed to kill in some circumstances"

**🎯 Why it matters:** May alter how you wire AI into real workflows.

**LinkedIn angle:** Worth bookmarking if you're wiring AI into real workflows.

<sub>matched: anthropic, claude</sub>

### 🟡 WATCH · 3. [Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
*The Hacker News* · 2026-12-22

Anthropic, which unveiled Claude Opus 5.6 and Sonnet 5.6, said both models are major improvements over their predecessors, Claude Opus 5.5 and Sonnet 5.5. "Like previous models, Opus 5.6 and Sonnet 5.6

**🎯 Why it matters:** A shift in the LLM/agent stack worth tracking for your builds.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: anthropic, claude, gemini, openai</sub>

### 🟡 WATCH · 4. [llm-anthropic 0.32](https://simonwillison.net/2026/Dec/22/llm-anthropic/)
*Simon Willison* · 2026-12-22

Release: llm-anthropic 0.32 Added models claude-opus-5.6 and claude-sonnet-5.6 #110 Tags: llm , anthropic , claude

**🎯 Why it matters:** Changes what's possible (or cheaper) in your AI tooling.

**LinkedIn angle:** The AI tooling landscape moved again — here's why it matters for builders.

<sub>matched: anthropic, claude, llm</sub>

### 🟡 WATCH · 5. [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/)
*Simon Willison* · 2026-12-21

[...] In particular, models are getting increasingly capable at discovering compute multipliers: algorithms that allow developers to build even more powerful models with the same amount of compute. I don’t want Claude to help build dangerous models without safeguards that others could use to build bioweapons or launch cyberattacks.

**🎯 Why it matters:** May alter how you wire AI into real workflows.

**LinkedIn angle:** Worth bookmarking if you're wiring AI into real workflows.

<sub>matched: anthropic, claude, llm</sub>

## 🔐 DevSecOps

### 🔴 ACT · 1. [Inside the new architecture behind AWS Continuum for Penetration Testing](https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing/)
*AWS Security Blog* · 2026-12-22

AWS Continuum for Penetration Testing helps you find security issues in your application at machine speed by testing it as an attacker would. It signs in with the roles you provide, maps the application, and tests hypotheses about how those roles could cross security boundaries.

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

### 🔴 ACT · 2. [Fall 2026 SOC 1, 2, and 3 reports are now available with 188 services in scope](https://aws.amazon.com/blogs/security/fall-2026-soc-1-2-and-3-reports-are-now-available-with-188-services-in-scope/)
*AWS Security Blog* · 2026-12-22

The reports cover 188 services over the 12-month period from October 1, 2025 – September 30, 2026, giving customers a full year of assurance. These reports demonstrate our continuous commitment […]

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

### 🟡 WATCH · 3. [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)
*The Hacker News* · 2026-12-22

Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database. According to reports from Aikido, Endor Labs, JFrog, OX Security, SafeDep, Socket, and StepSecurity, version 3.0.6 of the PyPI package has been found to ship with a buggy credential stealer through the project's own release

**🎯 Why it matters:** A concrete pattern for shifting security left.

**LinkedIn angle:** For anyone hardening their pipeline, there's a concrete lesson here.

<sub>matched: credential, pipeline, supply chain, supply chain attack, vector database</sub>

### 🔴 ACT · 4. [AWS achieves 2026 C5 Type 2 attestation report with 186 services in scope](https://aws.amazon.com/blogs/security/aws-achieves-2026-c5-type-2-attestation-report-with-186-services-in-scope/)
*AWS Security Blog* · 2026-12-21

Amazon Web Services (AWS) is pleased to announce the successful completion of the 2026 Cloud Computing Compliance Criteria Catalogue (C5) attestation cycle, with 186 services and two additional AWS Regions in scope. AWS customers can run their […]

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

### 🔴 ACT · 5. [Introducing the new rule management experience in the AWS WAF console](https://aws.amazon.com/blogs/security/introducing-the-new-rule-management-experience-in-the-aws-waf-console/)
*AWS Security Blog* · 2026-12-21

Protection packs are only as effective as the rules inside them and the order those rules run in. As your protections grow to include managed rule groups, rate-based rules, IP set and geographic match rules, and custom rules with layered conditions, it becomes […]

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

## 📈 SRE / Reliability

### 🔴 ACT · 1. [Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/)
*Simon Willison* · 2026-12-22

Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces locally datasette-otel-otlp-exporter for sending them to OTLP endpoints datasette-otel-file-exporter for exporting traces to JSON or Parquet, locally or in S3 Tags: youtube , datasette , alex-garcia , opentelemetry

**🎯 Why it matters:** Touches your OpenTelemetry stack — likely actionable, not just interesting.

**LinkedIn angle:** For the on-call crowd: a useful take on keeping systems healthy.

<sub>matched: opentelemetry, otel</sub>

### ⚪ FYI · 2. [We are investigating a security incident affecting the Gem platform](https://status.gem.com)
*Hacker News* · 2026-12-26 · 112 pts

We are investigating a security incident affecting the Gem platform

**🎯 Why it matters:** May cut toil or your telemetry bill.

**LinkedIn angle:** Observability and SLOs done right — a quick field note.

<sub>matched: incident</sub>

### 🟡 WATCH · 3. [Agentic AI resilience requires more than automating SRE firefighting](https://thenewstack.io/agentic-ai-sre-resilience/)
*The New Stack* · 2026-12-23

Using artificial intelligence for site reliability engineering — AI SRE — is an obvious and increasingly popular use of the The post Agentic AI resilience requires more than automating SRE firefighting appeared first on The New Stack .

**🎯 Why it matters:** A reliability pattern worth borrowing.

**LinkedIn angle:** For the on-call crowd: a useful take on keeping systems healthy.

<sub>matched: agentic, reliability, site reliability, sre</sub>

### 🔴 ACT · 4. [Monitor custom and legacy data jobs with OpenLineage](https://www.datadoghq.com/blog/openlineage-custom-jobs/)
*Datadog Blog* · 2026-12-23

Monitor custom and legacy data jobs and their output datasets in Datadog with OpenLineage to get alerts, cross-stack lineage, and root cause details for every run.

**🎯 Why it matters:** Touches your Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: datadog</sub>

### ⚪ FYI · 5. [University of Arizona Systems Down After Cybersecurity Incident](https://it.arizona.edu/incident)
*Hacker News* · 2026-12-28 · 26 pts

University of Arizona Systems Down After Cybersecurity Incident

**🎯 Why it matters:** A reliability pattern worth borrowing.

**LinkedIn angle:** For the on-call crowd: a useful take on keeping systems healthy.

<sub>matched: incident</sub>


---
*20 items · DevOps Digest*