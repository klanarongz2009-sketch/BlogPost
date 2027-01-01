---
title: TER-AI Offline-First: What Fits on One Phone, Measured
date: 2027-01-01
summary: TER-AI started from a hard constraint: no desktop computer, no team, and a phone with limited storage. Its core intent router is small, CPU-only, and offline by design. The measured results are useful precisely because their limits are stated with them.
---

I do not have a personal computer. I build TER-AI from a phone, with limited storage and no separate test machine, so "offline-first" is not a marketing label for me. It is the budget every feature has to fit into: size, memory, network, and the work I can actually verify.

That constraint shaped the project in two ways. The core had to be small enough to run anywhere. Everything outside the core had to say honestly whether it was offline, optional, or not yet tested.

## The core is deliberately small

The centre of TER-AI is a Thai intent router. It reads one Thai or Thai-English message and returns one of 15 intents with a confidence score. The router is 1.1 MB, CPU-only, has no runtime dependencies, and needs no network.

That small core matters more than any single feature. A router that fits in a browser page or a short Python command can be tried by other people without a server, an account, or a download measured in gigabytes. It can also be the first step of a larger system: route the message first, then let a handler the user controls decide what happens next.

Offline-first, in this sense, is not "nothing ever uses a network." It is a design order. The essential path works locally. Optional parts are labelled optional. Anything that downloads a model or calls an online service is outside the core claim and has to be judged separately.

## Measured, with the conditions attached

Numbers only help if they carry their conditions with them. TER-AI's router results are internal evaluations, not an independent benchmark, and I want to keep them labelled that way:

- On the frozen 124-sentence test set, the intent router scored 121/124 (97.6%).
- On the held-out set of 112 sentences, it scored 111/112 (99.1%).
- Latency was about 0.2 ms per message on one CPU thread. That figure depends on the machine and its load, so it is a reference point, not a promise for every device.
- The three misses on the frozen test set were English name and number questions. Publishing the misses matters: they show where the current scope ends.

The test set is frozen and is not used for training. That separation is the point of the exercise. A score on sentences the system has already seen would only prove memorisation. A frozen set, plus a held-out set, at least measures something closer to generalisation — while still falling short of independent evaluation by other people.

Unit-test counts tell a similar story at a different layer. A passing test suite proves that specific behaviours were checked. It does not prove the tool is good for a real user in a real situation. I keep those claims separate because mixing them is how a development build quietly gets described as a finished product.

## What a phone cannot prove

Working from a phone also means some claims simply cannot be tested properly yet. Large local models need memory and storage that a phone-first workflow may not have. In one small smoke test, a 0.5B model running through Termux answered a Thai prompt, but the Thai was repetitive and loading it put visible pressure on memory and swap. That was one smoke test, not a benchmark — and that is exactly why it should be reported as a smoke test, not converted into a performance claim.

The same honesty applies to desktop testing. LM Studio presets for the TER-AI models ship with a desktop-check runbook, but desktop testing has not been done yet and external testers are wanted. Until someone runs that checklist on a desktop, the correct statement is "prepared for desktop testing," not "tested on desktop."

There is a related trap with browser demos. Checking that a JavaScript version and a Python version return the same output proves implementation parity. It does not prove the answer is good. Consistency between two implementations and quality for a user are different measurements, and they belong in different columns.

## Rules I now build by

Working phone-first taught me a short set of rules that I would apply to any offline tool:

1. **Make the core path local and small.** If the essential job needs a server, the design has already failed for a solo worker.
2. **Label every component's offline scope.** "The project is offline" is too vague when some optional parts download models or use online services. Say which part does what.
3. **Freeze the test set before trusting a score.** Unfrozen tests drift toward what the system already handles.
4. **Publish the misses with the score.** The failures define the real boundary of the system.
5. **Say what has not been tested, and on what.** A phone smoke test, a CPU-only internal evaluation, and a desktop run by an external tester are three different kinds of evidence.
6. **Ask for testers where the builder cannot test.** A runbook that other people can execute is worth more than a confident claim nobody has checked.

None of this makes the tool impressive by itself. It makes the claims reviewable. For a solo builder with one phone, that is the real product constraint: not whether something can be built, but whether what is built stays inside what can be measured, stored, and honestly described.

TER-AI is still an indie project and may pause with little warning. The router core, the frozen evaluations, and the stated limits are the parts I can stand behind today. The rest is labelled work in progress — and keeping that label visible is part of the design.
