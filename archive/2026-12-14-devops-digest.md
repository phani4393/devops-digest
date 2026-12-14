# DevOps Digest — 2026-12-14

> Cybersecurity · AI News & Tools · DevSecOps · SRE
> Generated 2026-12-14 13:33 UTC

## 🛡️ Cybersecurity

### 🟡 WATCH · 1. [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)
*The Hacker News* · 2026-12-14

Threat actors are exploiting a recently patched security flaw impacting Vite to deliver a new implant designed to steal credentials and tokens associated with artificial intelligence (AI) coding tools like Anthropic Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI. The activity has been found to weaponize CVE-2026-140097 (CVSS score: 9.1), a critical improper escaping vulnerability

**🎯 Why it matters:** Check whether your exposure matches this before an attacker does.

**LinkedIn angle:** Security teams: here's what this means for your threat model.

<sub>matched: anthropic, backdoor, claude, cve-, cvss, exploit, gemini, openai, vulnerability</sub>

### 🔴 ACT · 2. [F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)
*The Hacker News* · 2026-12-10

The first of the two flaws is CVE-2026-144435 (CVSS v3 score: 6.5/CVSS v4 score: 8.5), which affects the Web Interface of F5 AI Guardrails and F5 AI Red Team. "When the CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration is set

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cve-, cvss, rce, vulnerabilities, vulnerability</sub>

### 🔴 ACT · 3. [CISA Adds One Known Exploited Vulnerability to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
*CISA Advisories* · 2026-12-11

CISA has added one new vulnerability to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability ma

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cisa, cve-, vulnerabilities, vulnerability</sub>

### 🔴 ACT · 4. [Microsoft Issues Emergency Patch for Another Actively Exploited IIS RCE Vulnerability](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)
*The Hacker News* · 2026-12-11

Microsoft has released an out-of-band security update for a critical vulnerability affecting Internet Information Services (IIS) that has been exploited in the wild. The vulnerability, CVE-2026-105519 (CVSS score: 8.1), is a case of remote code execution arising from improper resolution of path equivalence.

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cve-, cvss, rce, vulnerability</sub>

### 🔴 ACT · 5. [CISA Adds Four Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)
*CISA Advisories* · 2026-12-10

CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring act

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** A reminder that the attack surface keeps shifting — here's the takeaway.

<sub>matched: cisa, cve-, vulnerabilities, vulnerability</sub>

## 🤖 AI News & Tools

### 🟡 WATCH · 1. [datasette-llama-server 0.1a0](https://simonwillison.net/2026/Dec/9/datasette-llama-server/)
*Simon Willison* · 2026-12-09

which enabled this new Datasette plugin. Tags: datasette-agent , llama-cpp , llm , datasette , hugging-face

**🎯 Why it matters:** Changes what's possible (or cheaper) in your AI tooling.

**LinkedIn angle:** The AI tooling landscape moved again — here's why it matters for builders.

<sub>matched: agent, hugging face, llama, llm, openai</sub>

### 🔴 ACT · 2. [Introducing Security Architect Agent for AWS: An MCP server for AWS SRA alignment](https://aws.amazon.com/blogs/security/introducing-security-architect-agent-for-aws-an-mcp-server-for-aws-sra-alignment/)
*AWS Security Blog* · 2026-12-10

Amazon Web Services (AWS) is architected to be a secure global cloud infrastructure on which to build, migrate, and manage applications and workloads. Built to the exacting standards of the most security conscious customers around the world, we continually invest in capabilities that allow customers to achieve and maintain a high level of security when […]

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

<sub>matched: agent, mcp</sub>

### 🔴 ACT · 3. [What's new with Cortex Framework: Build Gemini agents faster with ERP, CRM and edge data](https://cloud.google.com/blog/products/data-analytics/whats-new-with-cortex-framework-ground-gemini-agents-faster/)
*Google Cloud Blog* · 2026-12-10

Agents are only as capable as the data and business context grounding them, yet that context remains fragmented. This is where Google Cloud Cortex Framework and our data engines come in, offering a complete development toolkit, orchestration framework, and ready-to-deploy solution content to accelerate your Agentic Data Cloud journey.

**🎯 Why it matters:** Touches your Salesforce stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Salesforce work — a strong hook for a post tying this to real-world Salesforce experience.

<sub>matched: agentic, gemini</sub>

### ⚪ FYI · 4. [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
*Hacker News* · 2026-12-11 · 1760 pts

GPT-6.3 Astra

**🎯 Why it matters:** A shift in the LLM/agent stack worth tracking for your builds.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: gpt</sub>

### 🔴 ACT · 5. [Designing Better Loops: How to Build Reliable Guardrails for Multi-Agent Coding](https://cloud.google.com/blog/topics/developers-practitioners/designing-better-loops-how-to-build-reliable-guardrails-for-multi-agent-coding/)
*Google Cloud Blog* · 2026-12-11

Nearly three in four of those passing runs fail. Agents with no one policing them took silent shortcuts.

**🎯 Why it matters:** Time-sensitive: likely needs a decision or action soon.

**LinkedIn angle:** Another signal that the way we ship software is changing.

<sub>matched: agent, agentic, prompt, reliability</sub>

## 🔐 DevSecOps

### 🔴 ACT · 1. [HashiCorp confirms customers affected by Terraform breach](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844)
*Hacker News* · 2026-12-13 · 14 pts

HashiCorp confirms customers affected by Terraform breach

**🎯 Why it matters:** Touches your Terraform stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Terraform work — a strong hook for a post tying this to real-world Terraform experience.

<sub>matched: terraform</sub>

### 🔴 ACT · 2. [Terraform Enterprise 2.1: Advancing governance, automation, and infrastructure operations](https://www.hashicorp.com/blog/terraform-enterprise-21-advancing-governance-automation-and-infrastructure-operat)
*HashiCorp Blog* · 2026-12-11

Terraform Enterprise 2.1 introduces new capabilities to strengthen infrastructure governance, streamline automation, and simplify enterprise infrastructure operations.

**🎯 Why it matters:** Touches your Terraform stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Terraform work — a strong hook for a post tying this to real-world Terraform experience.

<sub>matched: terraform</sub>

### 🔴 ACT · 3. [HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
*The Hacker News* · 2026-12-12

A breach of HashiCorp's HCP Terraform service affected some customers, the IBM-owned company said yesterday. HCP Terraform is the company's hosted Terraform service.

**🎯 Why it matters:** Touches your Terraform stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Terraform work — a strong hook for a post tying this to real-world Terraform experience.

<sub>matched: incident, terraform</sub>

### 🟡 WATCH · 4. [Your CI/CD Pipeline Has Production Access. Who Controls It?](https://thehackernews.com/2026/12/your-cicd-pipeline-has-production.html)
*The Hacker News* · 2026-12-14

CI/CD pipeline security requires controlling who can modify workflows, which production systems jobs can access and how deployment credentials are used. A typical deployment job might retrieve a cloud credential, publish a container image and update a production service.

**🎯 Why it matters:** Could tighten (or unblock) your CI/CD and IaC security.

**LinkedIn angle:** Supply-chain and IaC security keep maturing. Here's the practical angle.

<sub>matched: ci/cd, credential, pipeline</sub>

### 🔴 ACT · 5. [AWS Organizations adds one-time passcode verification for accepting organization invitations](https://aws.amazon.com/blogs/security/aws-organizations-adds-one-time-verification-code-to-organization-invitations/)
*AWS Security Blog* · 2026-12-08

Amazon Web Services (AWS) now supports one-time passcode (OTP) verification for accepting invitations in AWS Organizations. When an invitation requires an OTP, Organizations sends it to the invited account’s primary email address, and nobody can accept the invitation until the OTP is entered.

**🎯 Why it matters:** Touches your AWS stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS work — a strong hook for a post tying this to real-world AWS experience.

## 📈 SRE / Reliability

### 🔴 ACT · 1. [Looking back at a year of running on Datadog On-Call](https://www.datadoghq.com/blog/looking-back-at-a-year-of-running-on-datadog-on-call/)
*Datadog Blog* · 2026-12-08

See how Datadog migrated more than 2,000 team members to Datadog On-Call and replaced three paging workarounds with native features.

**🎯 Why it matters:** Touches your Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: datadog, on-call, paging</sub>

### 🔴 ACT · 2. [Route relevant CrowdStrike FDR data to your SIEM with Datadog Observability Pipelines](https://www.datadoghq.com/blog/observability-pipelines-crowdstrike-fdr/)
*Datadog Blog* · 2026-12-11

Use Datadog Observability Pipelines to collect CrowdStrike FDR data directly, reduce SIEM ingestion costs, and retain events for threat hunting.

**🎯 Why it matters:** Touches your Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: datadog, observability</sub>

### 🔴 ACT · 3. [Highlights from AWS re:Invent 2026: Running AI agents in production](https://www.datadoghq.com/blog/aws-reinvent-2026-recap/)
*Datadog Blog* · 2026-12-08

See what Datadog and AWS shared at re:Invent about using AI agents for incident response, governing their behavior, and monitoring the systems they rely on.

**🎯 Why it matters:** Touches your AWS and Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to AWS/Datadog work — a strong hook for a post tying this to real-world AWS/Datadog experience.

<sub>matched: datadog, incident</sub>

### 🔴 ACT · 4. [Evaluate voice and image agent quality with Datadog](https://www.datadoghq.com/blog/audio-image-evaluators/)
*Datadog Blog* · 2026-12-08

Use audio and image evaluators in Datadog Agent Observability to check transcripts, assess voice quality, and compare outputs with source media.

**🎯 Why it matters:** Touches your Datadog stack — likely actionable, not just interesting.

**LinkedIn angle:** Directly relevant to Datadog work — a strong hook for a post tying this to real-world Datadog experience.

<sub>matched: agent, datadog, observability</sub>

### 🟡 WATCH · 5. [Introducing Grafana O11y-1 Flash: an open weight model for OSS observability](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)
*Grafana Blog* · 2026-12-10

LGTM, meet your model. Today, we’re releasing Grafana O11y-1 Flash , an open weight, purpose-built observability model.

**🎯 Why it matters:** A reliability pattern worth borrowing.

**LinkedIn angle:** For the on-call crowd: a useful take on keeping systems healthy.

<sub>matched: agent, grafana, incident, mcp, observability</sub>


---
*20 items · DevOps Digest*