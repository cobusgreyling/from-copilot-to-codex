# From Copilot to Codex

## The Shift from Autocomplete to Delegation

![From Copilot to Codex](images/header.svg)

The developer's relationship with AI is undergoing a fundamental transition.

We started by accepting code suggestions.

Now we are delegating entire tasks.

This is not an incremental improvement.

It is a change in the nature of the interaction.

---

## The arc

### 2022

In 2022, GitHub Copilot changed how developers write code.

An AI model watched what you typed and predicted what came next.

It was autocomplete on steroids.

You were still writing code.

The AI was finishing your sentences.

### 2023

In 2023, Copilot Chat added a conversational layer.

You could ask questions about your codebase, request explanations, generate snippets through dialogue.

You were still driving.

The AI was a knowledgeable passenger.

### 2024

In 2024, Copilot Workspace introduced planning.

Point it at a GitHub issue, and it would generate a spec, a plan and coordinated multi-file changes.

You reviewed and approved. The AI was drafting. You were editing.

### 2025

In 2025, OpenAI shipped Codex.

You describe a task.

Codex spins up a cloud sandbox, reads your codebase, writes code, runs tests, fixes its own errors, and hands you a pull request.

You are no longer writing or editing.

You are delegating.

---

Three years.

Four paradigms.

Each one moves the developer further from the keyboard and closer to the role of reviewer, architect, and decision-maker.

---

## What changed

The shift from Copilot to Codex is not just about capability.

It is about the direction of the interaction.

### Copilot is reactive

It responds to what you are currently doing.

You type, it suggests. You ask, it answers. The developer initiates every action. The AI amplifies it.

### Codex is proactive

You describe an outcome.

Codex decides how to get there.

It chooses which files to read, which tools to run, which tests to execute, when to retry.

The developer sets the destination.

The AI drives.

---

This is the difference between a tool and an agent.

A tool extends your capability.

An agent acts on your behalf.

You describe what you want built.

The agent figures out the hammering.

---

## The delegation stack

What we are seeing is a stack forming.

Each layer represents a different level of developer involvement:

![The Delegation Stack](images/delegation-stack.svg)

Most developers today operate between Level 1 and Level 2.

The tooling exists for Level 4.

The gap is trust, workflow integration and habit.

What is significant is that each level does not replace the one below it.

A developer using Codex still uses autocomplete when writing code manually.

The levels coexist.

What changes is the default mode of interaction for different types of work.

Bug fixes and boilerplate … delegate.

Architecture and design … manual.

Refactoring a well-tested module … delegate.

Prototyping a novel algorithm … manual.

**The developer's new skill is knowing which level to operate at for a given task.**

---

## The mediation layer shift

This maps directly to a broader pattern I have been writing about.

The AI model is becoming the mediation layer between human intent and system execution.

![The Mediation Layer Shift](images/mediation-layer.svg)

In traditional development:

> Developer → IDE → Code → Compiler → System

With autocomplete:

> Developer → IDE + AI → Code → Compiler → System

With delegation:

> Developer → Intent → AI Agent → Code + Tests + PR → System

The developer's input has moved from syntax to semantics.

From "how" to "what."

From implementation to specification.

This is the same shift that happened in infrastructure.

We went from writing shell scripts to writing Terraform declarations to describing what we want in natural language.

The abstraction level keeps rising. The human keeps moving upstream.

---

## The landscape right now

The interesting thing is that multiple approaches to this delegation model are shipping simultaneously.

They are not identical.

Each makes different trade-offs.

![Comparison Table](images/comparison-table.svg)

### OpenAI Codex runs in the cloud

Each task gets its own sandboxed environment.

No internet access during execution.

The agent runs asynchronously — you fire off a task and come back to the result.

Built on codex-1, a version of o3 optimised for software engineering.

Tasks take 1 to 30 minutes.

### GitHub Copilot Coding Agent

It lives inside the GitHub ecosystem.

Assign an issue to Copilot, and it creates a draft PR.

It runs in the same cloud infrastructure as GitHub Actions.

Deeply integrated with the repository workflow developers already use.

Now generally available.

### Claude Code

It takes a different approach entirely.

It runs locally, in your terminal.

No cloud sandbox.

The agent has direct access to your file system, shell and git.

It reasons across your full codebase with long-context models.

Interactive by default — you watch it work and can intervene.

Best for complex reasoning and repo-scale refactoring.

### Gemini CLI

This is Google's open-source entry.

Also terminal-based.

Apache 2.0 licensed.

Ships with a 1 million token context window. Free tier with 1,000 requests per day. Built for developers who want maximum context and open-source flexibility.

---

These are not competing products in the way that, say, two text editors compete.

They serve different moments in a developer's workflow.

You might use Copilot for inline suggestions while typing, Codex for fire-and-forget feature implementation, Claude Code for deep refactoring sessions, and Gemini CLI for exploratory prototyping.

---

## The future for developers…

The transition from autocomplete to delegation changes what it means to be productive.

**In the autocomplete era …**

productivity meant typing faster, knowing APIs by heart, and writing clean code on the first pass.

The AI accelerated your existing workflow.

**In the delegation era …**

productivity means writing clear specifications, reviewing AI-generated code effectively, knowing when to delegate and when to write manually, and maintaining architectural coherence across AI-authored changes.

The bottleneck shifts from implementation to judgement.

---

## Where this might go…

Level 5 in the delegation stack — orchestration — is where multiple agents collaborate.

One agent plans, another implements, a third reviews, a fourth tests.

The developer oversees the team.

It is the natural extension of what Codex and Claude Code already do internally.

Codex runs tests and fixes errors in a loop.

Claude Code spawns sub-agents for research, analysis, and writing.

The agent loop is already multi-step.

Making it multi-agent is an engineering challenge, not a conceptual one.

The developer's role continues to evolve: from writer, to editor, to reviewer, to architect, to orchestrator.

The code still gets written.

The question of who writes it is becoming less important than the question of who decides what should be written and why.

---

*Cobus Greyling*
