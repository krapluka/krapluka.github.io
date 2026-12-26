---
layout: post
title: "Code went first: why every business capability needs its own repository"
description: "Software development is the first business capability run by agents, because code already gives them a shared environment. Every other capability needs one too."
---

Sydney Runkle from LangChain recently [posted the trends she anticipates, or hopes for, in 2027](https://www.linkedin.com/posts/sydney-runkle_some-trends-i-anticipate-hope-for-in-2027-activity-7542644803688214530-snsQ). Agents move to the cloud and run in sandboxes. Multiplayer becomes the default UX. MCP wins the protocol race. One agent works across many projects instead of one agent per project. Models learn to write well, AI teammates multiply, and governance gets real.

One reply under the post said it all happened in 2026 already, and that's not far off. But reading the list again, something is missing.

## Plumbing vs environment

Almost every point on that list is about *plumbing*: where agents run, how they connect to tools, how many projects one agent handles, and who keeps them in check. Good plumbing makes agents easier to run and safer to trust. It says nothing about what they actually work on.

Think of an office building. The pipes, the power and the safety codes matter. But better pipes don't make a team work well together. A shared space does: the whiteboards, the files, and a common understanding of the business, where everyone sees the same state.

That second thing is the *environment*. And that's the trend I'd add to the list:

**We'll stop building AI around human-centric use cases and chat, and start building environments that humans and agents both work in, without constant prompting.**

Even with great plumbing, today's default still looks like this: a human opens a chat, explains the context, and asks for one task. Use case by use case. The agent doesn't know the business. It knows whatever made it into the prompt.

## Code went first

There's a domain where this has already changed: software development.

On a scale from level 1 to 5, where 5 is the most AI-accelerated, software factories (setups where agents plan, build and ship most of the code) now run at level 4 and in places level 5. Humans set the intent and review the outcome. Nobody prompts the agents line by line.

Part of what makes that possible is everything around the model. There's no agreed definition of an agent harness. Here's how I see it: **an agent is a model plus a harness**, and the harness is everything except the model. The model comes from a provider and runs on-prem or in the cloud. The harness has seven parts:

- **Observability and operations:** logging and tracing, so you can see what an agent did and why, plus cost and latency, failure diagnosis and reliability engineering. In practice: a gateway like [LiteLLM](https://github.com/BerriAI/litellm), [OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/gen-ai/) with its GenAI conventions, collectors running inside your own infrastructure, and every agent reporting into them, whether open source or proprietary.
- **Execution environment and sandboxing:** a sandboxed runtime, clear resource boundaries and an execution substrate underneath. Some projects call themselves runtimes, others sandboxes, but they do the same job with a different focus: [Agent Substrate](https://github.com/agent-substrate/substrate) runs thousands of mostly idle agents and wakes them in under a second (Google [donated it to the CNCF](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html) in November), [Agent Sandbox](https://agent-sandbox.sigs.k8s.io/) is the Kubernetes building block, and [OpenSandbox](https://github.com/alibaba/OpenSandbox), which I've already used in client projects, wraps it in SDKs. On top, [kagent](https://github.com/kagent-dev/kagent) manages agents as Kubernetes resources and runs them on Substrate.
- **Tool interfaces and protocols:** tool schemas, a protocol layer and tool routing, so agents reach tools, clients and each other: [MCP](https://modelcontextprotocol.io/) for tools, [ACP](https://agentclientprotocol.com/) (Agent Client Protocol) for editors and clients, and [A2A](https://a2a-protocol.org/) for agent to agent.
- **Context and memory:** the active context of the current step, the session state, and long-term memory across sessions.
- **Lifecycle and orchestration:** single agent loops, multi-agent coordination with an orchestrator managing other agents, and task pipelines.
- **Verification and evaluation:** grounding against benchmarks, readiness evaluations, trace capture, judgment and attribution, regression feedback. For software factories, I've had good results with rubrics: evaluating a domain skill along several criteria at once instead of a single pass or fail.
- **Governance and security:** permissions, which tools and commands an agent may use, enforced policies, audit trails (OpenTelemetry again) and guardrails.

Observability watches over execution, tools, context and lifecycle. Verification checks them. Governance wraps it all. That's the plumbing from Sydney's list, and great harnesses bundle many of these pieces. For software development, they're largely solved. Outside code, the picture is thinner: [OpenClaw](https://openclaw.ai/) handles inboxes and calendars, and is most of the time still driven through a chat window.

But a great harness alone doesn't explain why software development went first. Developers being early adopters doesn't either. The reason is simpler: **code is the most machine-readable business domain there is.**

A codebase already is a shared environment. The repository holds the current state. Tests define what "correct" means. CI checks every change. The history records who changed what and why. Humans and agents read the same code, change the same code, and are checked by the same pipeline. No one has to explain the system in a prompt, because the system explains itself.

So software development became the first business capability to be transformed this way. Not because agents got good at chat, but because the environment was already there.

## Every other capability needs its own repository

Now look at finance, supply chain, sales or operations. Where is their repository?

The knowledge is spread across ERP systems, spreadsheets, inboxes and people's heads. There's no single state that a human and an agent can both read, no shared definition of "correct", and no pipeline that checks a change before it lands. So we fall back to chat: a human collects the context and hands it to the agent, again and again.

These capabilities need what code already has: an environment that describes the business in a way both humans and machines can read and act on.

That environment can take different shapes. It might be a world model of the business, an ontology on top of the source systems, or something we don't have a good name for yet. Whatever the shape, it needs:

- **A model of the business**, its objects, relations and rules.
- **Connections to the source systems**, so agents don't just read, but write back.
- **Events and automations**, so work starts because something changed, not because someone typed a prompt.
- **A place for humans to steer and review**, the way pull requests work for code.

Once that exists, agents stop being assistants waiting for instructions. They become participants in a sociotechnical system: humans and machines working on a shared understanding of the business they're part of.

## The plumbing becomes the building blocks

This doesn't compete with Sydney's list. It's what the list is for.

Sandboxes are where agents act on the environment safely. Governance decides who may change what in it. "One agent, many projects" only really works when all those projects share one model of the business. And multiplayer UX is what it looks like when humans and agents work in the same place.

That's why software factories are popping up everywhere right now: the plumbing is in place, and code brings its own environment. I expect many more factories to follow, and not only for software development. Once a company has seen it work for one capability, it gets the point: this was never about use cases, it's about business capabilities. And a company that has mastered one capability this way will start opening up the next. Once every source system is just another data source connected to the environment that humans and agents share, it no longer matters whether an agent writes to a database or calls the API of SAP or any other system. It's all just data, really.

In the end, it comes down to one question: how do you persist what your business knows? Not only the data in the ERP system, but the knowledge spread across spreadsheets and inboxes, and above all, the knowledge in people's heads.

The plumbing is arriving fast. The question for 2027 is whether we keep connecting it to chat windows, or start building the environments it was meant for.

Code went first because it already had one. Everything else has to build it.
