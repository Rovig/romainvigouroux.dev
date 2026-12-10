---
title: "AI agents in production without the data leaving the client"
description: "One agentic factory per client on Scaleway, with the knowledge base on-prem or isolated: in production in 3 weeks to 3 months."
date: 2026-12-10
slug: sovereign-agentic-factories-scaleway
tags: [AI architecture, Multi-agent systems, Sovereign cloud]
keywords: [AI architect, agentic factory, multi-agent systems, sovereign cloud, Scaleway, RAG, data sovereignty]
tldr: "To get AI agents past the security review, I deploy an agentic factory dedicated to each client on Scaleway, with a knowledge base that stays on their side, on-prem or in an isolated environment. A proven Terraform foundation brings go-live down to 3 weeks to 3 months, depending on the need."
problem: "Putting AI agents into production for clients who refuse to let their documents and prompts go to a provider outside Europe."
context: "Partners and clients across every industry, from 10 to 120 partners or use cases depending on the deployment."
constraints:
  - "The client's knowledge base never leaves its perimeter"
  - "No data shared between clients"
  - "Hosted in France or Europe, outside the US CLOUD Act"
  - "Hold up in production: loss of a zone, a model or a tool"
stack: [Scaleway Kubernetes Kapsule, Scaleway Generative APIs, PostgreSQL, Object Storage, VPC, IAM, Secret Manager, Key Manager, Cockpit, Terraform]
outcome: "Agentic factories in production in 3 weeks to 3 months depending on the need, for 10 to 120 partners or use cases, across every industry."
faq:
  - q: "What is an agentic factory?"
    a: "It is a foundation for building and running AI agents at scale: orchestration of several agents, models served on controlled infrastructure, a knowledge base owned by the client, and operations tooling. A new use case becomes a new agent plugged into an already secured foundation, not a new project."
  - q: "How do you keep one client's data out of reach of other clients?"
    a: "Each client gets its own factory, in a dedicated Scaleway project and private network, or with a knowledge base that stays in its own datacenter. No knowledge base is shared between clients, and each agent only reaches the data it needs."
  - q: "Why Scaleway rather than a US hyperscaler?"
    a: "Scaleway is a French provider, part of the iliad group, with datacenters in Europe and outside the CLOUD Act. It is ISO 27001 and HDS certified, and its SecNumCloud qualification with ANSSI, the French cybersecurity agency, is under way. Its Generative APIs serve open-weight models without storing prompts."
  - q: "How long does it take to deploy a sovereign agentic factory?"
    a: "Between 3 weeks and 3 months, depending on the need. The foundation is written in Terraform and reused from one client to the next: it is adapted to the client's network, directory and data sources, then the work moves on to the business agents."
draft: false
---
To put AI agents into production for clients who won't let their data leave their perimeter, I deploy an
**agentic factory** dedicated to each of them on Scaleway, a French cloud. The knowledge base stays on the client's
side, on-prem or in an isolated private network. Thanks to a proven Terraform foundation, each factory goes live in
3 weeks to 3 months.

## Everyone loves the demo, until the CISO sees it

The story repeats itself. A business team spots tasks where agents would save huge amounts of time: triaging
requests, analysing documents, answering tenders, internal support. The proof of concept, built on a US API, wins
everyone over.

Then the project reaches the CISO, the DPO or the legal team. Are internal documents going to a provider subject to
the CLOUD Act? Are prompts stored? Who can read the knowledge base? The project stops there, and the agents remain a
demo.

## Client data must never leave its perimeter

The real problem isn't the model. It's the **knowledge base**, the KB: all of the client's documents, indexed so an
agent can find the right passage before answering. That is the idea behind RAG, retrieval-augmented generation: the
model answers only from the excerpts it is given.

That KB holds the client's most sensitive material: contracts, procedures, customer history. It has to stay with the
client, never sit next to another client's KB, and be readable only by the agents that need it.

On top of that comes an operations constraint: a factory used every day becomes critical. It has to survive the loss
of a zone, a model or a tool.

## What didn't get past the security review

| Option | Why I ruled it out |
|---|---|
| Plugging agents into a US LLM API | Documents and prompts sent outside Europe, to a provider subject to the CLOUD Act |
| A shared, multi-tenant agent SaaS platform | Several clients' data on the same platform, weak reversibility |
| Hosting everything on-prem, GPUs included | Buying and running GPUs is out of reach for most clients, long lead times |

## One factory per client, a knowledge base that stays home

```text
Client business teams
        │
Public Gateway + Load Balancer        ← the only exposed entry point
        │
┌─ Scaleway project dedicated to the client · private VPC ──────────┐
│  Kubernetes Kapsule: multi-agent orchestration, per-agent rights   │
│        │                    │                        │             │
│  Generative APIs     Knowledge base           IAM, Secret Manager, │
│  open-weight models  vector PostgreSQL        Key Manager, Cockpit │
│                      + encrypted Object Storage                    │
└────────────────────────────────────────────────────────────────────┘
        │  or, on-prem option: encrypted private link
Client datacenter: knowledge base, nothing replicated off-site
```

**Scaleway**, because it is a French provider, part of the iliad group, with datacenters in Europe and outside the
CLOUD Act. It is ISO 27001 and HDS certified, and its
[SecNumCloud qualification](https://www.scaleway.com/en/security-and-compliance/secnumcloud/) with ANSSI is under
way. I hold several Scaleway certifications: I know its services one by one, and I can carry over to this cloud what I
do on Google Cloud.

**Models** go through the [Generative APIs](https://www.scaleway.com/en/docs/generative-apis/): serverless to start
fast, dedicated deployment when reserved GPUs, guaranteed throughput or an isolated network are needed. The models
are open-weight, and Scaleway doesn't store prompts.

**The KB** lives in one of two places. Either it stays in the client's datacenter, and agents reach it over an
encrypted private link. Or it lives in a Scaleway project owned by the client: a vector PostgreSQL database and Object
Storage buckets, with no public exposure, encrypted at rest.

**Isolation** follows three rules: only the gateway is exposed, each agent reaches only its own tools and data, and
every agent action is logged, so you know who did what, when, and on which data.

**Resilience** is designed in from day one: nodes spread across the zones of the Paris region, managed PostgreSQL in
high availability with backups, and a fallback from dedicated deployment to serverless if an endpoint stops
responding. An agent that loses a tool says so instead of failing silently.

**Speed** comes from code: the whole factory is written in Terraform, as modules reused from one client to the next.
I never start from a blank page. I adapt an already hardened foundation to the client's network, directory and
sources, then we move on to the business agents.

## What came out of it

These factories go live in **3 weeks to 3 months**, depending on the need. They serve **10 to 120 partners or use
cases** and scale on demand. Clients come from **every industry**: the foundation stays the same, only the agents
change.

The security review is no longer where the project stops. It's where the architecture gets presented.
