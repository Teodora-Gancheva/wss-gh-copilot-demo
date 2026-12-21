<!-- markdownlint-disable-file -->
# Task Research: AWS re:Invent 2026 vs Microsoft Ignite 2026

Comparison of the flagship announcements from AWS re:Invent 2026 (Nov 30 to Dec 4, Las Vegas) and Microsoft Ignite 2026 (Nov 17 to 20, San Francisco). It covers services both providers treat as strategic for 2027, the services unique to each, and how both companies' messaging has changed since the [2025 baseline research](./2026-09-01-aws-reinvent-vs-ms-ignite-2025-research.md).

## Task Implementation Requests

* Compare and contrast the biggest announcements from AWS re:Invent 2026 and Microsoft Ignite 2026.
* Use official event pages, the Book of News, and first-party news briefings.
* Highlight services both providers consider top priority for 2027, plus provider-unique services.
* Summarize evolving trends versus brand-new announcements, using the 2025 research as the baseline.

## Scope and Success Criteria

* Scope: Announcement-level comparison across agents, models, silicon and compute, data, security, operations, developer tools, modernization, endpoint, and sovereignty.
* Exclusions: Pricing deep dives, analyst commentary (used only where flagged), and session-level content.
* Assumptions:
  * The Amazon re:Invent 2026 news briefing and the Microsoft Ignite 2026 Book of News are the authoritative first-party announcement lists.
  * Status labels (GA, Preview, Frontier) come from those sources as written on announcement day.
* Success Criteria:
  * Headline announcements for both events captured with status and source.
  * Shared priorities and provider-unique services identified.
  * 2025 to 2026 evolutions separated from brand-new launches.
  * Unverified claims explicitly flagged.

## Outline

1. Sources and methodology
2. Executive summary
3. AWS re:Invent 2026 headline announcements
4. Microsoft Ignite 2026 headline announcements
5. Side-by-side comparison by theme
6. Shared top priorities for 2027
7. Provider-unique services
8. Evolving trends since 2025
9. Brand-new announcements in 2026
10. Overall takeaway and follow-up

### Potential Next Research

* Locate the official AWS News Blog re:Invent 2026 roundup and keynote recaps.
  * Reasoning: The predictable roundup URL returned 404 and no official keynote transcript was found, so AWS executive quotes remain unverified.
  * Reference: `https://www.aboutamazon.com/aws-reinvent-news-updates`
* Verify Maia 300 specifications and any Fairwater or sovereign-cloud updates.
  * Reasoning: Maia 300 appears only in Satya Nadella's keynote blog; neither the Book of News nor the Azure blog details it.
  * Reference: `https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/`
* Confirm whether Amazon Nova, S3 Vectors, Lambda Durable Functions, and the AWS European Sovereign Cloud received 2026 updates.
  * Reasoning: None appeared in the official briefing; absence is "not found", not "not announced".
* Run a head-to-head pricing comparison for Amazon Ergo vs MAI-Code-2, AgentCore vs Copilot Managed Runtime, and Bedrock Gateway vs Agent 365 FinOps.

## Research Executed

### External Research

AWS re:Invent 2026 (official):

* [About Amazon: AWS re:Invent 2026 AI news and updates](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) (primary briefing, fetched in full)
* [About Amazon: AWS Greenlight](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)
* [About Amazon: Trainium3SR inference chip](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
* [About Amazon: Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)
* [About Amazon: Graviton5](https://www.aboutamazon.com/news/aws/aws-graviton-5-cpu-amazon-ec2)
* [AWS What's New: EC2 P7-VeraRubin and P7-Rubin](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)
* [AWS What's New: AgentCore payments](https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/)
* [AWS What's New: AWS Ops Agent constellations](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/)
* [Kiro blog: Crew for teams](https://kiro.dev/blog/crew-for-teams/)
* [AWS re:Invent event page](https://aws.amazon.com/events/reinvent/)
* Failed: `https://aws.amazon.com/blogs/aws/top-announcements-of-aws-reinvent-2026/` (404)

Microsoft Ignite 2026 (official):

* [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) (fetched in full)
* [Official Microsoft Blog: Ignite 2026, building the frontier ecosystem (Satya Nadella)](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)
* [Azure Blog: What's new in Azure at Ignite 2026 (Arun Ulag)](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/)
* [Copilot Blog: Copilot at Microsoft Ignite (Jared Spataro)](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
* [Microsoft Security Blog: Security for the agentic era, powered by Microsoft Perception (Aleš Holeček)](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/)
* Failed: `https://news.microsoft.com/ignite-2026-book-of-news/` and `https://news.microsoft.com/ignite-2026/` (both 404)

Third-party (used only where flagged):

* iTWire coverage of the Matt Garman keynote (search snippet only)
* LinkedIn keynote recap (search snippet only)

### Project Conventions

* Standards referenced: `.github/copilot-instructions.md`, `.github/instructions/markdown.instructions.md`, `.github/instructions/writing-style.instructions.md`.
* Instructions followed: Research-only output under `docs/research/`, matching the naming and template of the 2025 baseline document.

## Executive Summary

* Both vendors moved from "agents are coming" (2025) to "agents are in production and must be governed, paid for, and secured" (2026). Trust, cost control, and agent identity were the common headline.
* AWS led with its stack: a first-party open-weights frontier model (Amazon Ergo), new inference silicon (Trainium3SR), NVIDIA Vera Rubin instances, deterministic guardrails (AWS Greenlight), and an autonomous security service (AWS Continuum).
* Microsoft led with control and context: Agent 365 FinOps and risk controls, Microsoft IQ as the enterprise context layer, Copilot as "the new OS for work", Microsoft Perception for agentic security, and a new wave of first-party MAI models.
* Both now ship their own models, both added agent spend governance, both made agent identity a first-class security primitive, and both treat MCP as the default integration protocol.

## Key Discoveries

### AWS re:Invent 2026: Headline Announcements

Primary source: [AWS re:Invent 2026 news briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates). The briefing framed the event around "trust in depth"; the keynote theme on the event page was "Trust, cost, and security stand between AI agents and real work."

#### Models

| Announcement | Description | Status |
|---|---|---|
| Amazon Ergo | Frontier open-weights agentic reasoning model for coding and agents. 1.1T-parameter MoE, 55B active. $1 / $3 per million input / output tokens. 400+ tokens/sec on Trainium3 in Bedrock; available in Kiro | Launched (Turbo mode on Trainium3SR at 2,200 tokens/sec in limited preview) |
| Claude Managed Agents for Amazon Bedrock | Anthropic-managed agents running inside the customer's AWS environment | Preview |
| Claude on-premises via AWS AI Factories | Claude inference inside customer data centers through Bedrock, "for the first time" | Announced |
| OpenAI GPT-6 Cyber on Bedrock | Security-specialized OpenAI model, with up to $25M AWS credits for eligible customers | Announced |

#### Agents and agent platform

| Announcement | Description | Status |
|---|---|---|
| AWS Greenlight | Automated reasoning guardrails: natural-language rules enforced deterministically outside the agent in the open-source Strands Box sandbox. Ships as a Kiro power and Claude Code / Codex plugin | Preview |
| Amazon Bedrock Gateway and smart routing | Per-user, group, or IAM-role dollar limits, CloudTrail logging, and right-sized model routing | Gated preview |
| Bedrock AgentCore payments | Agentic e-commerce via Stripe, PayPal, Amazon Pay with signed buyer approvals and policy spend limits | Available (5 regions) |
| AgentCore fleet cost visibility and Connections | Agent fleet cost tracking; external tool connections | Connections in preview |
| Kiro Crew (shared) | Team-wide agent workspace with shared memory, skills, schedules, identity, and inference budget | Available |
| AWS Ops Agent (formerly AWS DevOps Agent) | Adds cross-team incident "constellations", code-change risk analysis, mitigation plans, FinOps, networking (preview), Well-Architected optimization | Mixed |
| AWS Quick | AI-for-work suite adds Quick Assist, Quick Docs (preview), industry solutions (preview), shared Kiro license | Mixed |
| Amazon Connect Customer, WorkSpaces agentic capabilities | Agentic contact center features; agent-operated WorkSpaces (preview) | Mixed |

#### Silicon and compute

| Announcement | Description | Status |
|---|---|---|
| Trainium3SR | Disaggregated inference: Trainium3 for prefill paired with an SRAM-based decode chip | Limited preview |
| Trainium4 | Targets raised to 10x compute, 5x memory bandwidth, 2x memory capacity vs Trainium3 | Due 2H 2027 |
| EC2 P7-VeraRubin UltraServers / P7-Rubin | NVIDIA Vera Rubin; 72 GPUs per NVLink domain, 2.3x compute vs P6e-GB300 | GA (Capacity Blocks) |
| Graviton5 instances and Nitro v7 | Six new Graviton5 instance types (M9g / M9gd already GA since June 2026) | Status not verified |

AWS reported its custom silicon business passed a $25B annual run rate in Q2 2026.

#### Data, analytics, and databases

| Announcement | Description | Status |
|---|---|---|
| Amazon Athena powered by DuckDB | DuckDB SQL positioned as the universal analytics language; coming to EMR and Redshift | Preview |
| AWS Context | Enterprise context graph across Aurora, RDS, DynamoDB, Athena, Redshift, S3 Tables; graph creation and storage free | GA |
| Aurora updates | PostgreSQL branching, PostgreSQL to S3 Tables integration, MySQL cluster groups | Preview |
| S3 updates | S3 Files mountable by agents outside the VPC; S3 Metadata live inventory tables fee removed | Available |
| Glue Data Catalog, SageMaker AI Catalog | Semantic search; Snowflake Horizon and Databricks Unity Catalog discovery | Announced |

#### Security, identity, and governance

| Announcement | Description | Status |
|---|---|---|
| AWS Continuum | Autonomous security service. Continuous pentesting GA; Continuum for agents, threats, and software supply chain in preview | GA + Preview |
| AWS IAM for agents, EKS Workload Identity | Cryptographically verifiable, task-scoped agent identities | EKS Workload Identity in preview |
| AWS Assurance | Audit evidence mapped to 15+ compliance frameworks | GA |
| AI Cost Governance, CloudWatch Observations, CloudWatch Omni | Agent spend governance and agent observability | Observations in preview |

#### Developer tools and modernization

* New AWS Amplify launches apps in under a minute, with flat-rate pricing and spend controls.
* Project C2 combines agentic AI with automated reasoning; it found 800+ bugs across 22 open-source projects (limited access).
* AWS Transform added a mainframe modernization build agent.

Executive quote (third-party, unverified against an official transcript): Matt Garman, "Agents want their compute infrastructure available in milliseconds." (iTWire keynote coverage)

### Microsoft Ignite 2026: Headline Announcements

Primary source: [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/). Keynote framing from Satya Nadella: "Copilot is the new OS for work."

#### Agents and agent platform

| Announcement | Description | Status |
|---|---|---|
| Agent 365 expansions | Control plane now governing 50M+ agents. Adds Business Analytics and Cost Management (FinOps for AI), Dynamic Agent Risk, MCP server governance, local and shadow agent governance, action center | Plugin and skill governance GA; most new items preview / Frontier |
| Microsoft IQ | Unified context layer combining Work IQ, Fabric IQ, Foundry IQ, Web IQ; 350+ connectors; context exposed via MCP to Copilot, GitHub Copilot, Foundry, Claude, and ChatGPT | GA (no new SKU) |
| Copilot Managed Runtime | Hosts apps and agents built in Copilot Code, Cowork, and Copilot Studio with optional Fabric backend; CLI publishing | GA |
| Foundry continuous improvement | Agent optimizer, multi-turn evaluation, Managed Training GA; Programmed Training, Foundry IQ knowledge graphs, Microsoft-Retriever-1 in preview | GA + Preview |
| Copilot SDK 2.0 | Rust runtime, six languages | GA |
| Windows 365 for Agents | Copilot Credits eligibility, persistent Cloud PCs (Frontier), on-premises app access via agent identity (preview), Foundry MCP (early 2027) | Mixed |

#### Microsoft 365 Copilot and productivity

* The new Copilot app adds Home, Auto (smart model router, GA), and Office in Copilot (GA).
* Copilot Code (Frontier, GA expected in December), Autopilot long-running agent (Frontier), and Copilot Workspaces (Frontier, evolved from Copilot Notebooks).
* Users can manually select OpenAI or Anthropic models under org policy (Copilot blog).
* Dynamics 365 Sales and ERP plugins (GA) bring 100+ prebuilt skills; Salesforce in Copilot (preview).

#### Models

| Announcement | Description | Status |
|---|---|---|
| MAI-Code-2 / MAI-Code-2-Flash | First-party coding models | GA in GitHub; Flash private preview in Foundry |
| MAI-Image-2.7 / 2.7-Flash | First-party image models | Preview |
| MAI-Cyber-2-Flash | First-party security model, used in Codename MDASH | Preview |
| Microsoft-Decision-1.1 | Routing model built on Gemma 4, powers Copilot Auto | GA |
| Foundry catalog | 11,000+ models; GPT 6.2 and Meta's latest models coming; fal and Baseten video models (preview) | Mixed |

#### Azure infrastructure and operations

| Announcement | Description | Status |
|---|---|---|
| Azure Cobalt 200 VMs | Up to 50% better CPU performance vs Cobalt 100; Mpsv4 and Lpsv5 series | GA |
| Maia 300 | About 40% more tokens per watt than leading GPU systems (Nadella keynote only) | Not detailed in Book of News |
| Foundry on your own AKS, Agent Grid, Agent Sandbox for AKS, Flex nodes | Agent hosting on customer-controlled Kubernetes | Preview |
| Confidential computing | VR72 multi-GPU confidential compute, Confidential Enclaves, AKS Kata CoCo, Confidential Clean Room | Preview |
| Azure Catalyst | Unified agentic modernization (former Azure Copilot migration agent) prioritizing vulnerable code and databases | GA |
| Azure Copilot | Deployment agent GA; spaces and custom skills preview; Azure Workload Center for Oracle / SAP preview | Mixed |
| Azure SRE Agent | Entra Agent ID, Agent 365 integration, cross-agent communication, multicloud investigations | Preview |
| Windows Server 2028 | Includes post-quantum cryptography | Preview |

#### Data

* Azure HorizonDB is now GA, with AI Functions, Pipelines, and Fabric mirroring in preview. Fabric HorizonDB (serverless PostgreSQL in Fabric) is in public preview.
* Rayfin and Fabric apps GA (100,000+ apps created), Database Hub in Fabric GA, database agents in preview.
* Cosmos DB Shell, Rust SDK, semantic reranker GA; Azure DocumentDB on Arc and Azure Local in preview; Managed Redis 8 with agent kit in preview.
* Oracle-to-PostgreSQL migration and Database Migration Service to HorizonDB in preview.

#### Security

| Announcement | Description | Status |
|---|---|---|
| Microsoft Perception | Red, blue, and green team agents with playbooks; Triage Agent handles about 80% of Defender alerts | GA (several agents in preview) |
| Codename MDASH | Agentic code-security system orchestrating 100+ agents | Preview |
| Defender | Integrated SOC core GA; runtime protection for local AI agents (Claude Code, GitHub Copilot CLI) GA | GA + Preview |
| Entra | Microsoft MCP Server for Enterprise GA; Agent ID for local and Autopilot agents, MCP Firewall in preview | GA + Preview |
| Intune, Purview, Edge for Business | Local agent governance, Copilot and endpoint-agent DLP, managed agent browsing with Entra agent identity | Preview |
| On-Premises Baseline Security Mode, AI Transparency Initiative | Extends 2025 Baseline Security Mode; collaboration with NIST's Agent Standards Initiative | Announced |

Executive quotes (official):

* Satya Nadella: "Copilot is the new OS for work." and, on Agent 365 Business Analytics, "your ERP system for AI usage." ([Official Microsoft Blog](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/))
* Arun Ulag: "With the same frontier models available to everyone, the advantage comes from what no one else has: your context." ([Azure Blog](https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/))
* Jared Spataro: "No single lab is the best at everything, and you shouldn't have to pick just one." ([Copilot Blog](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/))
* Aleš Holeček: "Agents are the new insiders." ([Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/))

## Side-by-Side Comparison by Theme

| Theme | AWS re:Invent 2026 | Microsoft Ignite 2026 |
|---|---|---|
| Headline story | "Trust in depth" for production agents: guardrails, identity, cost, silicon | "Copilot is the new OS for work": context (IQ), control (Agent 365), Perception security |
| First-party models | Amazon Ergo (open weights, 1.1T MoE) | MAI-Code-2, MAI-Image-2.7, MAI-Cyber-2-Flash, Microsoft-Decision-1.1 |
| Partner models | Claude Managed Agents, Claude on-prem, OpenAI GPT-6 Cyber | GPT 6.2 and Meta models in Foundry; OpenAI and Anthropic selectable in Copilot |
| Agent runtime | Bedrock AgentCore (payments, Connections), Kiro Crew | Copilot Managed Runtime, Foundry, Foundry on your AKS, Agent Grid |
| Agent governance and FinOps | Bedrock Gateway dollar limits, AI Cost Governance, AgentCore fleet costs | Agent 365 Business Analytics and Cost Management, Dynamic Agent Risk |
| Deterministic guardrails | AWS Greenlight (automated reasoning) | MCP Firewall, Dynamic Agent Risk (policy-based, not formal reasoning) |
| Agent identity | IAM for agents, EKS Workload Identity | Entra Agent ID for local and Autopilot agents |
| Enterprise context | AWS Context (graph over AWS data stores, GA) | Microsoft IQ (Work, Fabric, Foundry, Web IQ, GA) |
| Custom CPU | Graviton5 instances, Nitro v7 | Cobalt 200 GA |
| AI accelerators | Trainium3SR (preview), Trainium4 (2H 2027), P7 Vera Rubin (GA) | Maia 300 (keynote claim), NVIDIA VR72 confidential |
| Analytics engine | Athena on DuckDB | Fabric, Database Hub, Fabric HorizonDB |
| Operational database | Aurora branching, S3 Tables integration | Azure HorizonDB GA |
| Autonomous security | AWS Continuum, Project C2, GPT-6 Cyber | Microsoft Perception, Codename MDASH, MAI-Cyber-2-Flash |
| Ops agent | AWS Ops Agent (renamed from DevOps Agent) | Azure SRE Agent, Azure Copilot deployment agent |
| Modernization | AWS Transform mainframe build agent | Azure Catalyst, GitHub Copilot modernization, Oracle-to-PostgreSQL |
| Productivity surface | AWS Quick, Amazon Connect, WorkSpaces agents | Microsoft 365 Copilot app, Cowork, Autopilot, Workspaces |
| Developer tooling | Kiro, Kiro Crew, new Amplify | GitHub Copilot, Copilot SDK 2.0, MAI-Code-2 |
| Hybrid and sovereign | AI Factories with Claude and P7 on-prem | DocumentDB on Arc / Azure Local, Windows Server 2028, Foundry on your AKS |

## Shared Top Priorities for 2027

Both providers invested heavily in the same six areas, signaling where enterprise buyers should expect the most competition and fastest iteration in 2027.

1. Agent cost governance (FinOps for AI). AWS Bedrock Gateway and AI Cost Governance vs Microsoft Agent 365 Business Analytics and Cost Management. Both treat agent spend as a first-class budgeting problem.
2. Agent identity as a security primitive. AWS IAM for agents and EKS Workload Identity vs Microsoft Entra Agent ID. Both now issue task-scoped, auditable identities to agents, including locally running coding agents.
3. Autonomous, agentic security operations. AWS Continuum vs Microsoft Perception, and AWS Project C2 vs Microsoft Codename MDASH for code security. Both also added a security-specialized model (GPT-6 Cyber on Bedrock vs MAI-Cyber-2-Flash).
4. Enterprise context layers. AWS Context vs Microsoft IQ. Both concluded that model quality is commoditizing and that proprietary context is the differentiator.
5. First-party models for coding and agents. Amazon Ergo vs MAI-Code-2, each wired into its own developer tool (Kiro vs GitHub Copilot).
6. Operations agents. AWS Ops Agent vs Azure SRE Agent, both extending into cross-team incident response, FinOps, and multicloud investigation.

Both also lean on MCP as the integration fabric: AWS ships Greenlight as Claude Code and Codex plugins and lets agents mount S3 Files, while Microsoft exposes IQ, Perception, Cosmos DB, and Entra via MCP and governs MCP servers through Agent 365 and the MCP Firewall.

## Provider-Unique Services

### Unique to AWS

* AWS Greenlight: formal automated reasoning applied to agent behavior. Microsoft has no equivalent deterministic, proof-based guardrail service.
* Open-weights frontier model: Amazon Ergo ships open weights; Microsoft's MAI models are hosted (with "MAI Licensed Weights" only via Frontier Co.).
* Disaggregated inference silicon: Trainium3SR splits prefill and decode across different chips.
* Agentic payments: AgentCore payments with Stripe, PayPal, and Amazon Pay.
* DuckDB as the analytics SQL standard across Athena, EMR, and Redshift.
* Claude inference on-premises via AI Factories.
* AWS Assurance for audit evidence across 15+ compliance frameworks.

### Unique to Microsoft

* Productivity distribution: Copilot app, Office in Copilot, Cowork, Autopilot, and Workspaces across Microsoft 365, plus Dynamics 365 and Salesforce plugins.
* Endpoint and OS control: Windows 365 for Agents, Windows Endpoint Security Platform, Intune local-agent governance, Edge for Business managed agent browsing, Windows Server 2028.
* Runtime protection for third-party local coding agents (Claude Code, GitHub Copilot CLI) via Defender.
* Unified SaaS data estate: Fabric, Fabric HorizonDB, Rayfin apps, Database Hub.
* Routing models as a product: Microsoft-Decision-1.1 powering Copilot Auto.
* Confidential multi-GPU compute (VR72) and Confidential Clean Room.
* AI Transparency Initiative with NIST's Agent Standards Initiative.

## Evolving Trends Since 2025

| Trend | 2025 baseline | 2026 evolution |
|---|---|---|
| Agent narrative | Agents moving from demo to production | Agents in production at scale: Agent 365 governs 50M+ agents; AgentCore customers deployed twice as many agents in Q3 2026 as the prior three quarters combined |
| Agent governance | Agent 365 Registry; AgentCore evaluations and policy | Spend governance (FinOps), dynamic risk scoring, shadow and local agent governance, deterministic guardrails |
| First-party models | AWS Nova 2 family; Microsoft featured partners only | AWS pivots to open-weights Ergo (no Nova update found); Microsoft launches a full MAI model family |
| MCP | IAM Policy Autopilot MCP server; MCP on Windows | MCP is the default interface: MCP governance, MCP Firewall, MCP Server for Enterprise, context-over-MCP |
| Custom silicon | Graviton5 preview, Trainium3, Trainium4 previewed | Graviton5 GA (June 2026) and expanding, Trainium3SR, Trainium4 targets raised; Microsoft Cobalt 200 GA and Maia 300 |
| Ops agents | AWS DevOps Agent (preview); Azure Copilot | DevOps Agent renamed AWS Ops Agent with FinOps and constellations; Azure SRE Agent goes multicloud; Azure Copilot deployment agent GA |
| Security agents | AWS Security Agent (preview); Purview for GenAI, Baseline Security Mode | Full autonomous security platforms (Continuum, Perception) plus code-security agents (C2, MDASH) |
| Modernization | AWS Transform for Windows and mainframe | AWS Transform mainframe build agent; Microsoft answers with Azure Catalyst (rebranded migration agent) |
| Managed PostgreSQL | Azure HorizonDB launched | Azure HorizonDB GA plus Fabric HorizonDB and DMS-to-HorizonDB |
| Windows as agent host | Windows 365 for Agents, agents on the taskbar | Persistent agent Cloud PCs, Copilot Credits billing, on-prem app access via agent identity |
| On-prem AI | AWS AI Factories | AI Factories now run Claude and P7 Vera Rubin; Microsoft offers Foundry on your own AKS |
| Developer tools | Builder primitives, Nova Act | Team-scale agent workspaces (Kiro Crew) vs Copilot SDK 2.0 and Copilot Code |

> [!NOTE]
> The 2025 baseline cited only the top Bing result per event. Several 2026 "evolutions" (for example Graviton5 GA in June 2026 and the DevOps Agent rename) were confirmed in official 2026 pages rather than inferred from the 2025 document.

## Brand-New Announcements in 2026

AWS:

* Amazon Ergo (open-weights frontier agentic model)
* AWS Greenlight (automated reasoning guardrails)
* Amazon Bedrock Gateway and smart routing
* Trainium3SR
* EC2 P7-VeraRubin UltraServers and P7-Rubin
* Amazon Athena powered by DuckDB
* AWS Context
* AWS Continuum
* AWS IAM for agents and AWS Assurance
* AgentCore payments
* Kiro Crew
* Project C2
* New AWS Amplify

Microsoft:

* Microsoft IQ (as a unified platform)
* Copilot Managed Runtime and Copilot SDK 2.0
* MAI-Code-2, MAI-Image-2.7, MAI-Cyber-2-Flash, Microsoft-Decision-1.1
* Microsoft Perception GA (previously Project Perception)
* Codename MDASH
* Azure Catalyst
* Fabric HorizonDB
* Copilot Code, Autopilot, Copilot Workspaces
* Agent Grid and Agent Sandbox for AKS
* Windows Server 2028
* MCP Firewall and Microsoft MCP Server for Enterprise
* AI Transparency Initiative

## Overall Takeaway

* The 2025 thesis held. Agents became the primary AI workload, and both vendors spent 2026 building the guardrails, identity, cost controls, and security systems production agents need.
* Strategic positioning has converged more than it diverged. AWS now ships its own frontier model and an AI-for-work suite (Quick), while Microsoft ships a full first-party model family and agent hosting on customer AKS. Each vendor is closing the gap it had in 2025.
* The remaining differentiation is structural:
  * AWS competes on verifiable trust and infrastructure economics: formal reasoning (Greenlight, C2), open weights, disaggregated inference silicon, and on-prem Claude.
  * Microsoft competes on distribution and context: Copilot across Microsoft 365 and Windows, Microsoft IQ over the enterprise data estate, and Agent 365 as the single control plane.
* For 2027 planning, expect the sharpest head-to-head competition in agent FinOps, agent identity, autonomous security, and enterprise context graphs.

## Unverified Items and Gaps

> [!IMPORTANT]
> The following items could not be confirmed from official sources and should not be cited as fact without further verification.

* AWS executive quotes. No official keynote transcript or AWS News Blog roundup was found; the Garman quote comes from third-party coverage.
* Status of the six new Graviton5 instance types and Nitro v7.
* Any 2026 update to Amazon Nova, S3 Vectors, Lambda Durable Functions, or the AWS European Sovereign Cloud (not found in official sources).
* A Kiro Developer Agent and AWS Security Agent GA in March 2026 (third-party recap only).
* Maia 300 specifications beyond Nadella's 40% tokens-per-watt claim; Fairwater datacenters, sovereign cloud, quantum, and App Service / Container Apps / Functions updates (absent from the Book of News).
* Azure Cobalt 200 regional availability (24 regions per the Book of News vs 14 live and 23 by year-end per the Azure blog).
* Quotes from Judson Althoff, Scott Guthrie, or Charles Lamanna.
