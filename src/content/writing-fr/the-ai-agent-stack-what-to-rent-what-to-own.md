---
title: "TODO-FR — The AI Agent Stack: What to Rent, What to Own"
description: "Most of the AI agent stack is becoming a commodity you rent. A map of the layers and players, where the edge sits, and what a business should build itself."
date: 2026-11-30
featured: true
order: 5
---

<!-- TODO-FR (Ahmed): EN source copied as scaffold. Re-voice in French per docs/french-guide.md (title, description, body). Internal links already point to /fr/. Do not merge until this comment is gone. -->

## Context

Every company is now being pitched AI agents. Buy a generalist agent platform. Build on your cloud provider's agent stack. Build on a model lab's hosted agents. Hire someone to build it all from scratch.

These pitches are not competing answers to the same question. They are offers at different layers of one stack. Until you can see the layers, every one of them sounds plausible, and you end up paying for the parts that are about to become free while neglecting the part nobody can sell you.

I went through this myself recently. I wanted to set up a personal agent: one I can talk to, that works in its own sandbox, keeps its own files and memory, and runs long tasks. The question started as "which cloud account do I open". It turned into a map of the whole ecosystem. This piece is that map, and what it says about where a business should spend its money and its attention.

The short version: rent the stack, own the job.

---

## Five layers, defined once

An AI agent is a model that works in a loop. It reads the situation, decides what to do, uses a tool, looks at the result, and goes again until the goal is reached or it needs you. Everything you hear about agents sits on one of five layers around that loop.

- **The model:** the engine that does the reasoning. Claude, GPT, Gemini, or an open-weight model like Llama, Qwen, or gpt-oss that anyone can host.
- **The harness:** the code wrapped around the model that turns a single answer into sustained work. It runs the loop, executes tools, decides what stays in the model's limited working memory and what gets summarized or set aside, and enforces what needs your approval.
- **The runtime:** where the agent actually runs. A server for the loop, a sandbox where the agent can execute code and handle files without touching anything else, sessions that survive a crash.
- **Platform services:** the plumbing around the runtime. Long-term memory, credentials, a gateway that turns your company's systems into tools the agent can call, and observability, meaning a record of what the agent did, step by step, and what it cost.
- **The job:** what the agent is for. Its role, the context and data it works from, what it is allowed to touch, and how you judge whether it did well.

A note on the word "harness", because it gets used at two sizes. In *[The Harness Behind the Agent](/fr/writing/harness-behind-the-agent)* I used it in the wide sense: everything outside the model that shapes how an agent behaves on your work, including your memory, your skills, your guardrails. Here it means the narrow, technical layer: the loop and its machinery. The argument is the same at both sizes. The mechanics commoditize. The decisions don't.

---

## Who plays where

Every major vendor now ships a version of the bottom four layers. Most of them pair an open-source harness, given away, with a hosted runtime, sold.

| Vendor | Harness | Open or closed | Hosted runtime and services |
|---|---|---|---|
| Anthropic | Claude Agent SDK, the harness behind Claude Code, packaged as a library | Published openly, but it runs on Claude Code, which stays under Anthropic's commercial terms | Managed Agents: hosted loop, sandbox, files, memory, scheduled runs. Claude models only |
| AWS | Strands Agents | Open source | Bedrock AgentCore: runtime, memory, tool gateway, identity, code sandbox, browser, observability. Any framework, any model |
| Google | Agent Development Kit (ADK) | Open source | Vertex AI Agent Engine: runtime, sessions, long-term memory, code execution. Any framework |
| OpenAI | Agents SDK, Codex | Open source | Hosted tools inside OpenAI's own API |
| Microsoft | Agent Framework, the successor to Semantic Kernel and AutoGen | Open source | Foundry Agent Service |
| Independents | LangGraph and LangChain, Pydantic AI, CrewAI, Mastra | Open source | Mostly self-hosted. LangChain sells tracing, testing, and hosting through LangSmith |

On top of this sits a different category: **generalist agent platforms** like Dust, plus the agent features inside the big AI suites. They bundle a harness, a runtime, connectors to your tools, permissions, and an interface. You configure agents; you don't build them.

Three things stand out once the map is drawn.

**Harnesses are given away.** Five of the six rows ship it as open source, and the sixth publishes its SDK openly on top of a closed engine. The open harness is how the cloud vendors pull you toward their paid runtime, so open code does not mean a neutral vendor.

**The runtimes have converged.** AgentCore, Agent Engine, and Managed Agents read like the same product with different logos: run the agent, sandbox its code, remember across sessions, trace what happened. When three of the largest companies in the industry converge on the same shape, that layer is on its way to commodity.

**Nobody ships the job.** No row in the table, and no generalist platform, comes with your role definitions, your data, your permissions policy, or your definition of good work.

---

## What's commodity, layer by layer

**The model:** rent, but choose deliberately. Frontier models are not interchangeable, and quality differences matter for hard work. But switching is possible, and open-weight models are good enough for a wide band of tasks. The real switching cost is not the API. It is the prompts and tests you tuned to one model's behavior.

**The harness:** never build one. A basic agent loop is a weekend project. A good one is hard. The difference between a naive loop and Claude Code is large, and it comes from months of tuning how context is managed, how tools are described, and when work gets handed to a sub-agent. That is exactly why you should not build one. The labs now give their tuned harnesses away. It is a commodity in the economic sense, not in the difficulty sense: hard to make, free to use.

**Runtime and platform services:** rent, and pick by where your data lives. Every cloud ships one, and they are converging. The choice matters for two things only: compliance (where the data sits and who can see it) and cost control. Pick the one closest to where your data and your contracts already live.

**Observability:** hygiene, not advantage. You need a trace of every step and every token spent. The industry is standardizing on OpenTelemetry for this, and the major runtimes support it. Treat it like accounting: mandatory, not differentiating.

**The job:** own it. This is the only layer where your company's specifics decide the outcome. It is where the rest of this piece lives.

---

## Where the edge is

A team I spoke with runs agents in production on AWS: the Claude Agent SDK for the agents, AgentCore at the center, a few serverless functions around it. Their summary was blunt. The stack is the easy part. Most of the work is in the framing, giving each agent a clear role and limits on what it can touch, and in the data and its loop.

That matches everything the map shows. The edge has four parts.

**1. The role.** What the agent is for, what it decides alone, and what it brings to a human. This is not engineering. It is the same design work as writing a job description and a delegation policy for a new hire. The principle is the one I described as *Manage agents like you manage people* in *[Agentic AI Orchestration — 7 Operating Principles](/fr/writing/orchestration-principles-that-outlive-the-model)*: onboard with context, correct in feedback loops, widen autonomy as trust is earned. An agent with a vague role does vague work, exactly like a person would.

**2. What it can touch.** Which systems, which actions, which data. The defaults that hold up:

- **Least access:** only the tools the role needs, nothing broader.
- **Credentials stay outside:** the agent never holds passwords or API keys directly. It uses tools that hold them.
- **Outward actions need approval:** anything that sends, pays, deletes, or speaks to a customer gets an approval step until the agent has earned trust on that action.

This is the part the production team called tricky, and it is why platforms like AgentCore sell identity and gateway services. The services help. The policy is still yours to design.

**3. Context and data.** Your processes, your history, your exceptions, the edge cases nobody wrote down. A model knows the world. It does not know that your largest customer gets invoiced on a different cycle, or that a refund above a threshold needs the founder's sign-off. The argument for why this layer compounds, and why it has to be versioned and governed, is in *[Context is the Edge](/fr/writing/context-is-the-edge)*. The same holds for a business as for an individual: context is the only input nobody else can buy.

**4. The evaluation loop.** What "good" means for this job, written down. Every run logged. Every correction captured and fed back. A set of real past cases the agent gets tested against before every change. This loop is what turns a demo into an operation. It compounds: every month of corrections makes the agent harder to replace with someone else's.

A fifth element sits on top: **placement**, meaning where the agent sits in the work. Who hands it tasks, who reviews its output, what happens when it is wrong. Adoption and trust live here, and no vendor can configure them for you.

---

## How the money works

On a hosted agent platform, the bill has a predictable shape:

- **Tokens:** the model's reading and writing, priced per model. This is most of the bill.
- **Runtime:** a small charge for the time the agent is actively working. Usually a rounding error next to tokens.
- **Extras:** web searches, storage, and the services you switch on.

Three controls matter more than the price list:

- **Hard caps per session:** the better platforms let you set a spending ceiling on each run. The agent pauses at the cap instead of running up a bill.
- **Cheap helper models:** bulk reading and extraction rarely need the most capable model. A small model reading and a large model deciding is the default cost pattern.
- **Prices move fast:** credits, free tiers, and what they cover change quarter to quarter. The month I looked, one major cloud's trial credit stopped covering its own AI platform for new accounts. Budget from structure, not from this month's price sheet.

The cost lesson for a business: the model bill scales with how much the agent reads and thinks. Good context design, meaning the agent reads the right ten pages instead of the whole wiki, is also the main cost lever.

---

## Rent, build, or buy: a decision guide

"Build" never means building the stack. It means owning the job: role, context, tools, evaluation. The harness and runtime are always rented. What varies is how much of the job you own.

| Your situation | Path | Why |
|---|---|---|
| Broad knowledge work: search, drafting, Q&A over company documents | Buy a generalist agent platform | Its value is connectors, permissions, and an interface your team will use. Rebuilding that is waste |
| A core process, and you need to know whether an agent helps before investing | Build on a model lab's hosted agents | Fastest path from idea to evidence. Accept the lock-in until the agent has proven its value |
| A core process, with data that must stay in your cloud | Build with an open harness on your cloud's agent runtime | Compliance and data location decide the runtime. The harness stays portable |
| An agent you sell as a product | Build with an open framework on infrastructure you control | Margin, multi-model routing, and control of the loop are your business. Rent nothing you can't replace |

The line between buying and building is blurrier than it looks. Generalist platforms let you configure custom agents, and hosted runtimes let you plug in your own tools. The question that cuts through it: who owns the context and the evaluation loop, you or the **platform**? If the platform holds your corrections and your test cases in a format you can't export, you are renting your own edge back.

---

## Four examples

**Finance: the month-end close.** A fifty-person software company wants an agent to reconcile payments against invoices before month-end close. The task is generic. The rules are not: which customers pay on odd cycles, which discrepancies are normal, which need a human. Path: build on a hosted agent runtime. The edge is the reconciliation rules and the history of past exceptions. Permissions: read access to the bank feed and the billing system, no write access to the accounting ledger; every proposed entry goes to a human. Evaluation: the last twelve closes become the test set.

**Support at a marketplace.** Support platforms already ship capable agents. Unless the company's refund and dispute policies are its differentiator, buying wins. The edge is not the agent. It is the policy corpus and the escalation design: what the agent resolves alone, what it routes, and how fast a human picks it up. Buy the platform. Own the policies, the escalation rules, and the weekly review of what the agent got wrong.

**Revenue: CRM hygiene.** Account research before a call, logging meeting notes, flagging stale deals. Read-heavy, low risk, broad. A generalist agent platform with a CRM connector covers it. Building here would be paying engineers to rebuild a connector. Own one thing: the definition of a clean record, so the agent and the humans agree on what done looks like.

**A personal agent.** My own case. One agent I talk to, with its own sandbox, files, memory, and scheduled work. The path I'm taking: a model lab's hosted agents, paid for from the monthly API credit that comes with a higher-tier subscription, with a hard cap on each session. No servers, no cloud account to manage. The edge is my context layer, the written role for the agent, and the habit of reviewing its work weekly. If it proves useful and outgrows the platform, the tools and memory move with it. The loop and the sandbox get rented somewhere else.

---

## Lock-in, honestly

The common objection to hosted agent platforms is lock-in. It is real, but it sits in an unexpected place.

The deepest lock-in is the model, not the platform. Prompts, tests, and behaviour get tuned to one model family. Switching models costs real work wherever the agent runs. A cloud agent runtime that supports every model still locks you to that cloud.

Most of an agent's assets travel well, if you set them up to:

- **Tools exposed through MCP**, the open standard for connecting tools to agents, work across harnesses.
- **Skills and instructions** written as plain files work anywhere.
- **Memory** kept in a format you can export moves with you.
- **Business logic** kept outside the platform, in your own systems, never needs to move.

What stays behind is the platform's session and event plumbing. Rebuilding that is a port, not a rewrite. For most businesses, the right move is to start on the most managed option, keep tools and memory portable, and decide about lock-in only once the agent has earned the right to scale.

---

## What to do now

If you run a business and want agents to do real work:

- **Pick one process.** Not "AI strategy". One recurring job with a clear owner, a measurable output, and a person who is tired of doing it.
- **Write the role first:** before choosing any platform, one page with purpose, inputs, what it decides alone, what it escalates, and what it must never do. If you can't write this page, no platform will save the project.
- **Start managed:** use the most managed option your data constraints allow. You are buying evidence, not infrastructure.
- **Keep the exit cheap:** tools in MCP, memory in a format you can export.
- **Review weekly:** log every run. The corrections you capture are the asset. Turn the worst cases into tests.
- **Move late:** change platforms only when cost or control demands it. Not before.

---

The agent stack is converging into a utility. Models get better every quarter, harnesses are given away, and runtimes from three of the largest companies on earth look like the same product. That is good news. It means the infrastructure question is settling itself, and the competition moves to the one layer no vendor can ship: the role you give the agent, the limits you set, the context only your business has, and the loop that turns every mistake into a test. Rent the stack. Own the job.
