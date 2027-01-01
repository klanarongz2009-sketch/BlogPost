---
name: accessibility-real-user-test
description: Test a web page, app, or interactive activity with a screen reader or other assistive technology, and with real users when available: reading order, focus movement, keyboard operation, labels, and announcements after actions. Record the exact browser, device, and assistive-technology combination tested, and never conclude something is accessible from inspecting the code alone.
license: MIT
compatibility: A pass claim needs an actual screen reader or other assistive technology, or a guided session with a real user of one. Without either, the fallback is a code-and-structure checklist labelled "not user-tested"; that fallback never supports an "accessible" claim.
---

# Accessibility: Test With Real Assistive Technology

Semantic HTML, labels, and a passing automated audit are a starting point, not proof. Accessibility is a property of the experience a person actually has with their assistive technology, on their device, doing a real task. This skill tests that experience and reports exactly which combinations were — and were not — covered.

## Requirements and fallback

- Required for any "works with a screen reader / accessible" claim: a named combination of browser + operating system/device + assistive technology (with version when known), actually used to complete the tasks below.
- Best: at least one real user of that assistive technology completing the main task. Give the task, observe where they get stuck, and do not coach them through it.
- Fallback when no assistive technology or user is available: run the structure checklist (reading order in the accessibility tree, focus order, names and labels, keyboard reachability) and label the result **not user-tested**, with the exact test script a user or tester should run. Never upgrade the fallback into a pass.

## Workflow

Record the combination under test first: device, OS, browser, assistive technology and version, input method (touch, keyboard, switch, voice), and page/app version or URL. Every result below belongs to that combination only.

1. **Define the real tasks.** Pick the tasks that matter — the main job the page or activity exists for (answer, submit, buy, play, read the result) — not just "open the page". A test with no task proves nothing.
2. **Reading order.** Navigate by headings, landmarks, and elements in order. Note what is announced, in what order, and whether the order makes sense without seeing the screen: every control's name and role, image treatment (meaningful alt text or correctly decorative), and any content that is visual-only.
3. **Focus movement.** Tab (and swipe/navigate) through the whole flow. Check: focus is visible and its position is always understandable; the order is logical; nothing traps focus without an escape; after a dialog closes, a form submits, or an error appears, focus lands somewhere sensible and is announced.
4. **Keyboard operation.** Do every action with the keyboard alone: reach it, activate it (Enter/Space/arrows as appropriate), and undo or cancel it. Anything that needs a precise pointer gesture with no keyboard equivalent is a finding.
5. **Labels and instructions.** Every control must be intelligible from its own name and description before use. Instructions given only visually (colour, position, icon-only meaning) must have a text equivalent. Error messages must say what went wrong and be associated with the field or step they belong to.
6. **Announcements after interaction.** After an action changes state — submitting, answering, loading, error, success — check that the result is announced or otherwise perceivable without looking: live regions or focus moved to the result, status text that a screen reader will read, and no information carried by colour or motion alone.
7. **Real-user round when the claim is for real people.** Ask the user to complete the main task unaided. Record where they hesitate, get stuck, or need a workaround, in their terms. A task completed only with your coaching is a finding, not a pass.
8. **Repeat per combination.** A pass on one browser + screen-reader pair does not transfer to another. Test each combination you intend to claim, and list the combinations still untested.

## Output format

Report per combination, with counts:

- Combination tested (device, OS, browser, assistive technology/version, input method): …
- Tasks attempted: N · Completed unaided: N · Completed with help: N · Blocked: N
- For each finding: the step, what happened, what was expected, and the task it blocks.
- Combinations not tested, named explicitly.

End with the honest claim the evidence supports, for example: "Main quiz task completed unaided with VoiceOver on iOS Safari; TalkBack on Android Chrome and desktop screen readers not yet tested." Never shorten that to "accessible".

## Stop conditions

- No assistive technology and no real user available: deliver the fallback checklist and test script, labelled **not user-tested**, and stop. Do not conclude accessibility from code inspection, an audit score, or a component library's claims.
- A combination cannot be run (device or assistive technology unavailable): name it as untested; it blocks any general claim, not just that combination's line.
- A task is only completable with sighted help, precise pointing, or colour cues: report it as blocked for this combination, with the step and the announcement or label that was missing.
