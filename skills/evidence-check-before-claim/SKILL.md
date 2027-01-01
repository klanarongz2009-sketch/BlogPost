---
name: evidence-check-before-claim
description: Verify a result against its primary artifact before claiming it is done. Re-read the actual file, page, output, audio, or live destination instead of trusting a summary, separate verified facts from interpretations and unknowns, and never claim something was listened to, tested, published, sent, or read unless a real check confirms it.
license: MIT
compatibility: Any AI. Best with access to the primary artifact (a file, a live URL, tool output, a build or test receipt, or the actual media file). Without that access, report the claim as unverified and name the exact check that is still needed.
---

# Evidence Check Before Claim

A fluent answer, a submitted draft, and a finished result are three different things. Before you say something is done, fixed, published, working, or checked, go back to the primary artifact and see what the evidence actually supports.

## Requirements and fallback

- Required for a confirmed claim: access to the primary artifact itself — the real file, the live page, the test or build output, the receipt or confirmation ID, or the actual audio/image/media file.
- If you cannot access the primary artifact, say the claim is **unverified**, state exactly which check could not be done and why, and stop there. Do not fill the gap with confident prose, a summary written by another tool, or a model's own statement that it did the work.
- A summary, a search snippet, displayed prompt text, metadata, or a chat claim that work happened is never a substitute for the artifact.

## Workflow

1. **Freeze the claim.** Rewrite the claim so it can be checked: what exactly is finished, in which file, page, account, or version, and at what time. Vague words ("works", "fixed", "published", "checked") must become a checkable statement first.
2. **Go to the primary source.** Read the actual file, not a summary of it. Open the live destination, not the draft. For an edit, read the diff. For tests, read the test output. For audio, use the actual audio file — metadata and on-screen text say nothing about how it sounds. For an email, message, order, or booking, look for the receipt, confirmation, or sent record, not the intention to send.
3. **Match the evidence to the claim, layer by layer.** Separate three things and never merge them:
   - **Verified fact:** observed directly in the primary artifact, with its source.
   - **Interpretation:** a conclusion drawn from those facts. Label it as an interpretation; other interpretations may fit the same facts.
   - **Unknown / not checked:** anything not observed. List it plainly. "Not checked" is a result, not a failure to hide.
4. **Keep counts and conflicts visible.** Report how many items were checked, passed, failed, and skipped, and list each failure. If two sources disagree (two test runs, two documents, two snapshots), report both results side by side. Do not settle a conflict by majority vote, by the newest-sounding text, or by dropping the inconvenient one.
5. **Use verbs only as far as they were performed.** Never claim you listened, watched, tested, published, sent, read, or approved something unless you actually did it and saw the result. Specifically:
   - Drafted or submitted is not published or sent.
   - Code that looks right is not tested, and a passing structural check is not a real-user result.
   - Returned or displayed text is not the actual media result.
   - A model's statement that it remembers, checked, or completed something is a claim to verify, not verification.
6. **Check scope and dates.** Evidence supports only its own scope and moment. One session's behaviour is not a product-wide fact. An old test result does not describe today's behaviour. Evidence from one device, browser, account, or version does not cover the others. State the scope the evidence actually covers.
7. **Re-check after any change.** Verification expires for whatever changed afterwards. If the file was edited, the page rebuilt, or the release replaced after you checked it, re-check the changed parts at the live destination before repeating the claim.

## Output format

Report in three labelled parts:

- **Verified:** each fact, with where it was observed (file, live page, output, receipt) and when.
- **Interpretation:** conclusions drawn from the verified facts, labelled as interpretations.
- **Not checked / unknown:** what was not accessed, not run, not listened to, or not confirmed — and the exact check that would close it.

Include counts where the work has countable items (files checked, tests run, links verified). A short claim with its evidence beats a long confident summary without any.

## Stop conditions

- The primary artifact is inaccessible (login wall, missing file, no receipt): report "unverified", name the missing check, and do not upgrade a summary into a fact.
- Evidence conflicts and cannot be resolved from a primary source: keep both results visible and leave the conflict open.
- The user asks you to state a result as confirmed when the check has not happened: decline that wording and offer the honest version ("prepared", "submitted", "text returned; media not checked") instead.
