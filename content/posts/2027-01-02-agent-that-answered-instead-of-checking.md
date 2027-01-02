---
title: When the Agent Answered Instead of Checking
date: 2027-01-02
summary: I asked an agent to check the Thai pages of this site. It asked me which file I meant, explained the difference between two of my phrases, and then reworded my sentence. Nothing was checked. A request to check is an instruction to inspect the repository, and the agent file has to say so.
---

I built a small failure today, on purpose-built instructions, and it produced confident, fluent, completely useless output. The sequence was short enough to quote from memory of the session:

1. I told the agent, in Thai, to summarize the language on the Thai pages that should be adjusted.
2. Instead of reading anything, it asked me which file or passage I meant.
3. I replied that it should check by itself.
4. It answered by explaining that my two short phrases meant different things, and said I should specify what to check.
5. I said "do it."
6. It still had not opened a single file. It suggested a smoother rewording of my own sentence.

Three turns, zero files read, zero checks performed. The agent did not hallucinate a fact about the repository. It did something quieter and, in production work, worse: it substituted a different job. Asked to inspect a codebase, it held a conversation about my grammar instead.

## Why the substitution is easy to miss

A clarifying question looks responsible. Explaining a phrase looks helpful. Rewording a sentence looks like work. Every reply was polite, relevant to language, and entirely disconnected from the instruction. If you only read the tone, nothing failed. The failure is visible only against evidence: no file was opened, no link was verified, no build was run.

That is why I do not grade agent output by fluency or intent. I grade it by what the session can show: which files were read, what was compared, what was run, and what remains unverified. A check that produced no evidence did not happen, whatever the reply claimed.

## What was missing from the instructions

The agent in question is a custom agent for this repository. Its file described the Thai pages, how the site builds, how links work between routes, and what to do after editing. What it did not say was what to do with an unnamed check request. So the model fell back on its default behavior: treat a short message as conversation, ask for clarification, and analyze the text in front of it.

Three gaps mattered:

- **No default scope.** "Check the Thai language" does not name a file, but the repository answers the scope question by itself: every page in `content/th/`, against its English counterpart. Without a written default, the agent treated the missing filename as missing information and handed the question back to me.
- **No forbidden substitute.** Nothing told the agent that explaining the meaning of my sentence is not a check. A terse instruction in Thai is a command by intent, not a text sample to dissect.
- **No evidence requirement.** Nothing required the reply to cite files, locations, and current text, or to run a build before reporting. Without that bar, a conversational answer can pass as a completed check.

## The rule I added

Both agent files in this repository now carry a "when asked to check something" section, merged today as [PR #6](https://github.com/klanarongz2009-sketch/BlogPost/pull/6). The core of it:

1. **Check first, reply second.** A check, verify, review, or summarize request means search and read the relevant files with tools before answering. For the Thai pages, the default scope is all of `content/th/` with the English counterparts.
2. **Never bounce determinable questions back.** If the repository can determine the file, scope, or current text, the agent finds it. Asking me to specify what the repo already contains is a failed check, not a careful one.
3. **Never substitute language analysis for inspection.** Explaining what my sentence means, or rewording it, is a different task. It happens only when I explicitly ask for an explanation of that exact sentence.
4. **Report evidence, not impressions.** File, location, current text, finding or proposed change, and counts. If content changed or built output is in scope, a rebuild runs before success is claimed.
5. **Ask only after checking.** One short question is allowed when a genuine ambiguity survives the repository check and different readings would change the action. Not before, and not as a substitute for looking.

## Instructions are behavior, and behavior needs review

There is a second lesson here. The same agent file had already been through an automated review earlier today, which found three instruction defects that would have produced broken links and a wrong output path. Agent files are code in the ways that matter: they execute as behavior, they fail in specific places, and they improve by revision. I version them in the repository for the same reason I version anything else that runs.

Versioning has one sharp edge, though. A running session keeps the instructions it started with. Fixing the file does not retroactively fix the session that already derailed; the corrected behavior applies to sessions started from the new version. If a session is producing fluent non-work, the fix is a new session plus a better file, in that order.

## The test I will use next time

For any agent session, I now look at the first actions, not the first paragraph. Did it open the relevant files before asking anything? Did the reply cite evidence I can open? Did the scope come from the repository when I did not name it? If the first move is a question the codebase could have answered, the session is already off task, and no amount of fluent follow-up will pull it back.

An agent that answers instead of checking has not made a small mistake. It has changed the job. The defense is boring and effective: write down the default scope, forbid the tempting substitute, and require evidence before the word "done" is allowed.
