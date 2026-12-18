# Backlog: Data Spaces and AI

> **Status (December 2026):** The position paper *Data Spaces and AI: Trustworthy Agentic Participation in Data Spaces* (Version 1.0, July 2026) is published. The work now runs in tasks, listed with their members and working documents in the [task overview](Tasks/README.md). This backlog holds the topics that are not yet a task and, for reference, the ten earlier outcomes from 2026.

To take part, join a task or pick up an open topic: open a [GitHub issue](../../issues) or contact Anil.

## Current tasks

Since December 2026 the four pillars are merged into two groups. Standardization and the exchange with Catena-X run across both groups. All tasks build on the data space concept, the Dataspace Protocol (DSP) and the Decentralized Claims Protocol (DCP) without changing them.

| Group | Starts in January 2027 | Starts once three members join |
|---|---|---|
| **A · Trust and technology** (Pillars 1 and 2) | 1.1 Trust mechanism mapping, 1.4 Governance note, 2.1 Reference pattern, 2.2 MCP and A2A gap analysis | 1.3 Gaia-X alignment, 1.5 Risks and mitigations |
| **B · Use cases and AI testbed** (Pillars 3 and 4) | 3.1 Shared template, 3.2 First 10 use cases, 3.3 One-page value case, 4.2 AI testbed scenarios, 4.3 AI testbed demo plan | None |
| **Across both groups** | None | X.1 Standardization needs, X.2 Catena-X exchange |

MCP: Model Context Protocol. A2A: Agent2Agent protocol.

## Open topics

Topics raised by members that are not yet a task. A topic becomes a task as soon as three members join and one of them coordinates.

| Topic | Scope | Earlier outcome |
|---|---|---|
| Training data and usage control | Companion paper on training data announced in the position paper: policies that separate training, fine-tuning, inference and output reuse, with policy templates as input to future versions of the IDSA Rulebook | 3 |
| Legal and organizational aspects | EU AI Act, Data Act, Data Governance Act, General Data Protection Regulation (GDPR) and diverging rules outside the EU for agents acting across data spaces | 4 |
| International governance of AI agents | Policy view on trust rules for AI agents that act across jurisdictions | 4 |
| Data Spaces Support Centre (DSSC) Blueprint input | Impact of agentic AI on the building blocks of the DSSC Blueprint, with change proposals | 2, 5 |
| Metadata and catalogs for AI assets | Describing models, datasets and services for discovery and semantic interoperability, vector embeddings and data quality for AI | 8 |
| Compute-to-data and federated learning | Patterns for running AI close to the data without moving it across organizational boundaries | 6 |
| AI Factories and testing facilities | Links to AI Factories, data labs and Testing and Experimentation Facilities (TEFs) | 9, 10 |
| International Telecommunication Union (ITU) work on AI agents | Mapping the ITU work on AI agents to the shared template (3.1) and the gap analysis (2.2) | None |
| Open-source AI models | How data spaces support open-source AI models; the scope is still to be agreed | None |
| White paper and outreach | White paper and video on data spaces and AI, once the use case catalog exists | 1, 9 |

---

## Earlier outcomes (2026)

In spring 2026 the Task Force collected ten candidate outcomes. They shaped the position paper and the four pillars and are no longer worked on as separate items. Outcome 1 fed directly into the position paper. The table shows where each outcome continues. The original descriptions follow, so that earlier references stay valid.

| # | Earlier outcome | Continues in tasks | Continues in open topics |
|---|---|---|---|
| 1 | DSP × AI Protocols Position Paper | 2.2 | White paper and outreach |
| 2 | AI × Data Spaces Reference Architecture | 2.1 | DSSC Blueprint input |
| 3 | AI Governance Model & Usage Control Policies | 1.4 | Training data and usage control |
| 4 | Trust Framework & EU AI Act Alignment | 1.1, 1.5 | Legal and organizational aspects, international governance of AI agents |
| 5 | Guidelines & Best Practices for AI–DS Integration | 1.4, 2.1, X.1 | DSSC Blueprint input |
| 6 | Compute-to-Data & Federated Learning Patterns | None | Compute-to-data and federated learning |
| 7 | Agentic AI Blueprint | 1.1, 2.1 | None |
| 8 | Metadata & Catalogue Extensions for AI | X.1 | Metadata and catalogs for AI assets |
| 9 | Use Cases Collection | 3.1, 3.2, 3.3 | AI Factories and testing facilities, white paper and outreach |
| 10 | International Testbed for AI Data Spaces | 4.2, 4.3 | AI Factories and testing facilities |

<details>
<summary><b>Original descriptions of the ten earlier outcomes</b></summary>

## Outcome #1: DSP × AI Protocols Position Paper

How the Dataspace Protocol relates to emerging AI protocols and why they complement each other.

**Covers:**

- Potential role and function of DSP in UCP, MCP, A2A Agentic Protocols
- A whitepaper on how DSP and MCP will work together, and DCP
- Paper and diagram showing use cases for data space integration with initial set of AI types: RAG, MCP at minimum
- How DCAT, DSP & DCP need to be streamlined to integrate "agent" requests
- Clear and understandable communication how data spaces and AI harmonize
- Explore connections between DSP and MCP, including trust providers
- Communicate DS value alongside MCP: people think DSP is not necessary
- People uninformed about data spaces often think the DSP is not necessary
- With "Better together" positioning
- Distinguish Agentic AI (execution in data spaces) from AI training

## Outcome #2: AI × Data Spaces Reference Architecture

A technical extension of the IDSA Reference Architecture showing where and how AI components fit into a data space.

**Covers:**

- AI Dataspaces Architecture (AIDA) concept development
- A reference architecture including typical data space components (connectors, TSPs, ...)
- Clear architecture of the use of AI with Data Spaces including security aspects of AI modules management
- Report/Reference model of how to integrate data spaces with standard techniques used in AI (VectorDB, GraphDB)
- Integration of AI, specially federated AI, with the Data Space
- Secure management of AI modules and data interactions
- Deepening the Reference Architecture by integrating AI protocols and corporate IT components

## Outcome #3: AI Governance Model & Usage Control Policies

The rules for AI in data spaces: when AI may use data, when not and how those rules are written and enforced.

**Covers:**

- Governance model for data spaces × AI
- Specific Usage Control Policies to manage AI scenarios
- Recommendations for governance principles and practices, including examples of policies
- Granular usage control distinguishing training / fine-tuning / inference / output reuse
- Definition of clear AI rules in Data Spaces (via Rulebook update or short AI Playbook)
- 3–5 ready-made policy templates (training allowed/not, retention, logging)
- Outputs should feed future versions of the Rulebook
- Model training is a key topic for the media industry, should be covered with more granularity

## Outcome #4: Trust Framework & EU AI Act Alignment

How data spaces deliver trust for AI and help meet regulatory obligations.

**Covers:**

- Trust Framework in AI
- Addressing the EU AI Act
- Oversight and safety of AI Agents interacting with/within data spaces
- Relationship with Trustworthy-AI and XAI
- How can we ensure data sovereignty and controlled data usage in the era of LLMs
- Sector-specific trust sandboxes for cross-border AI
- AI Act compliance: bill of data/software, proofable licence agreements
- Enable trustworthy and reliable use of AI for productive applications
- Rationale why DS is more trustworthy than general AI stacks like MCP
- Trustworthiness as the central value data spaces bring to AI

## Outcome #5: Guidelines & Best Practices for AI–DS Integration

A practical guide for organizations integrating AI into their data spaces.

**Covers:**

- Guidelines / Best Practices for AI-DS Integration: technical aspects, safety and security, AI governance in data spaces, enforcement.
- Requirements and technical specifications for AI data spaces standardisation
- Define clearly the Usage Control Policies of the AI Modules together with the actors involved in training, service providing and service AI Modules consuming
- Provide outlines on how to properly create an evolving ecosystem to leverage AI from data among multiple participants
- Define responsibility for both AI/Tools and the human users behind AI
- Actionable outputs: standards, governance frameworks, real-world pilots
- Guidance on interoperability, trust and policy enforcement in AI systems

## Outcome #6: Compute-to-Data & Federated Learning Patterns

Technical patterns for running AI close to the data without moving it across organizational boundaries.

**Covers:**

- Compute-to-data and trusted processing with AI
- How data spaces support federated/distributed machine learning
- Integration of AI, specially federated AI, with the Data Space
- Compute-to-Data and Federated Learning as concrete implementation assets
- How to manage Cybersecurity with AI (Federated Learning) → Trustworthy AI

## Outcome #7: Agentic AI Blueprint

How DSP can be extended to support AI agents with proper identity, accountability and decision boundaries.

**Covers:**

- Blueprint for how to extend/specify DSP for "agentic" and human decisions
- AI tools and AI agents as participants in a data space, including required interfaces and constraints
- Technical interactions: sequence diagrams showing RAG access, model use, agent↔connector under policy enforcement
- Outline the direction for mechanisms that enable assessment and verification of trustworthiness and reliability of AI agents on data spaces
- ML/AI for DSP/policy resolution/validation

## Outcome #8: Metadata & Catalogue Extensions for AI

How data spaces describe, catalogue and quality-check AI assets.

**Covers:**

- DCAT-AP: AP schema for all sorts of AI, harmonised with classic ML Meta-Data (MLflow, etc.)
- Clear standards for vectors in catalogue (beyond DCAT, maybe embedded simple json format)
- Metadata definition of AI modules to be integrated into the Data Space Catalogue
- Preparing Data Quality requirements for AI
- Vector-embeddings in the catalogue
- Extending the IDS Information Model to support discovery and semantic interoperability of AI assets: models, datasets, services
- More flexible application profiles harmonized with AI-stack
- Use of PETs linked to AI modules communication
- Impact on standardisation (both AI- and DS-related)

## Outcome #9: Use Cases Collection

A curated catalogue of real-world examples: what works, what doesn't and what's needed.

**Covers:**

- Examples that really show the impact
- Domain specific current use cases of AI in data spaces
- Use cases and examples of AI and data spaces implementation
- Real-world scenarios and possibilities for data spaces × AI
- List of unsolved use-cases
- A white paper describing recommendations for integration of AI and data spaces with specific use-cases and examples
- Integration of LLMs with source data using Data Space environment

## Outcome #10: International Testbed for AI Data Spaces

- Press Release on the International Testbed
- Definition of certification process for ML/AI training, incl. "bill of data"
- A reference implementation of AI and Data Spaces
- Organization of a conference and social event for TF members
- A list of liaison organizations collaborating to address challenges in AI data spaces
- A whitepaper "Challenges in the Appropriate Use of AI and Data in International Data Spaces"
- Establish partnerships with organizations for conducting research on AI data spaces

</details>
