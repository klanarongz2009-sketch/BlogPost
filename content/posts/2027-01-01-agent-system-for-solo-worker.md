---
title: An Agent System for One Worker: Context, Memory, Tools, Permissions, Verification
date: 2027-01-01
summary: A solo worker does not need a louder chatbot. They need a small system around agents: a brief that fixes scope, memory that is kept in labelled layers, tools with declared limits, permissions that gate real-world actions, and verification that separates facts from confident summaries.
---

When one person runs a project, that person is simultaneously the strategist, the builder, the reviewer, and the support desk. AI agents can take over slices of that work, but only if the system around them is designed. A model that answers well inside one chat is not yet a worker I can delegate to.

I learned this by building real things with agents and watching where they failed. The failures were rarely about raw intelligence. They were about missing context, unclear permission, memory treated as magic, and results accepted before anyone checked them. The fix was not a better prompt. The fix was a small operating system for delegation.

## The five layers

### 1. Context: what the task receives now

Every task needs a brief that travels with it: the goal, the exact inputs, the allowed scope, and what must not be assumed. Without that, an agent fills gaps silently, and a fluent answer hides the invention.

Context is also perishable. A decision made last month, a file state from yesterday, and a fact retrieved five minutes ago are three different kinds of evidence. A good brief names its sources and dates, so the worker can tell what was current when the task started.

### 2. Memory: labelled layers, not a magic box

"Remember this" hides several different mechanisms. A system may still see earlier messages in the current conversation. It may search a memory store. It may read files the user keeps. Or it may have no access to any of that, and an honest system says so instead of performing recall.

For solo work, I separate memory into layers:

- **Durable facts** that change slowly: who the user is, standing preferences, long-running commitments.
- **Project state**: what has been decided, what is still open, what was actually verified.
- **Task-local material**: files and notes that belong to the current job only.
- **Temporary material**: working notes that should never harden into permanent memory.
- **Uncertain conclusions**: kept labelled as uncertain instead of being promoted to facts because they were written confidently once.

Retrieval is not remembering correctly. A search can miss, return stale material, or fetch the related-but-wrong record. The check is behavioural: did the system actually read the named source, and can it show what it found? A claim of recall without a visible read is just a sentence.

### 3. Tools: capability is not permission

An agent system needs declared tools: search, file access, code execution, repository writes, messaging. But listing a tool is not the same as authorising its use for a given task.

Three distinctions matter. Read access is not write access. A connected service is not consent to act in it. And a tool that can send, buy, delete, or publish sits in a different risk class from one that can only read.

Agent-to-agent work has the same shape. Delegation needs a channel or endpoint, an agreed format for passing work, and permissions on both sides. A shared protocol connection by itself does not create a conversation between agents, any more than two phones create a call because both have a speaker.

### 4. Permissions: gates where the real world begins

Inside a draft, mistakes are cheap. The moment an action leaves the draft — sending a message to a person, spending money, publishing, deleting — the system needs a gate.

My rule is simple: approval belongs to one exact action with exact terms. A general "yes, go ahead" earlier does not cover a different recipient, price, or text later. Silence is not approval. A reaction is not approval. And when terms change, the review happens again with the new terms, not with a memory of the old one.

This is not bureaucracy for its own sake. In my own request-handling workflow, for example, an external forwarding email waits for human review of the exact draft before anything is sent, and only a confirmed send triggers the follow-up bookkeeping. The gate is what stops a well-meant automation from becoming an unreviewed action in somebody else's inbox.

### 5. Verification: facts, interpretation, unknowns

The last layer is the one solo workers skip most, because checking feels slower than shipping. It is also the layer that decides whether delegation worked.

Every result gets reported in three parts: what was verified, what is my interpretation of it, and what remains unknown. A diff reviewed before a merge. A test run with its scope stated. A live page checked after publishing, instead of assuming the push worked. And when an operation's outcome is uncertain — a send that may or may not have landed — the rule is to inspect before retrying, never to repeat the action blindly and hope.

Self-review is not verification. An agent grading its own output, or a system summarising its own log as proof, has not produced independent evidence. The evidence is the file, the test output, the rendered page, the returned record.

## A handoff I can actually use

Putting the five layers together, a delegation brief for a solo worker looks like this:

- **Goal:** the outcome, in one sentence, and how completion will be recognised.
- **Inputs:** the named sources to read first, with dates where freshness matters.
- **Scope:** what the agent may change, and the files or systems it must not touch.
- **Permissions:** which real-world actions are pre-approved, which need a review of exact terms, and which are out of bounds.
- **Evidence required:** the diff, test result, live check, or returned record that must exist before "done" is claimed.
- **Stop conditions:** what to do when evidence is missing, sources conflict, or the agent cannot verify the result.

With that brief, an agent can work unattended on the routine parts and hand back a reviewable package instead of a confident summary. Without it, the solo worker ends up doing the hardest work themselves: reconstructing what the agent actually did.

## The failure modes I watch for

- **Confidence as evidence.** Fluent text is not a test result.
- **Recall as theatre.** "I remember" without a visible read of a source.
- **Permission by proximity.** A connected tool treated as a standing invitation.
- **Blind retries.** Repeating an uncertain send, order, or publish instead of inspecting first.
- **Memory pollution.** Temporary task material hardening into permanent "facts."
- **Scope drift.** A small task quietly becoming a redesign because nobody froze the brief.

## The loop

The system I keep coming back to is short:

**Brief → retrieve with sources → act within permission → verify against evidence → report with limits.**

An agent system for one worker is not a bigger model. It is a management system small enough to run alone: context that says where things came from, memory kept in labelled layers, tools with declared limits, permissions that gate the real world, and verification that refuses to call a summary a result.

The worker stays accountable. The agents make the work faster — and, just as importantly, they make their own work easier to check.
