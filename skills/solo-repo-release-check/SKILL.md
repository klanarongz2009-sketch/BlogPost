---
name: solo-repo-release-check
description: Run a pre-release check on a solo or small-team repository: tests, README and docs, version and license consistency, platform/spec and minimum-age claims, a diff review, and a secret and personal-information scan. Report counts with details, keep failures and conflicting results visible, and design the rounds to be doable from a phone.
license: MIT
compatibility: A terminal is recommended for running tests and scans. Without a terminal, do the static review from the files and label every unrun check as "not run"; never claim tests passed. No paid service is needed.
---

# Solo Repo Release Check

One person shipping a repository needs the same final check a team would do, without needing a team. This skill is a repeatable pre-release pass: verify what the repo claims, run what can be run, scan for secrets, and report the result as counts with the failures left visible.

## Requirements and fallback

- Recommended: a terminal in the project, so tests and scans actually run.
- Without a terminal: review the files statically (README, license, version strings, docs, diff) and mark each runnable check as **not run**. A static review never upgrades to "tests pass".
- Work in short rounds. On a phone, one command or one check at a time is fine; record what is done so the next round continues instead of restarting.

## Workflow

1. **Inventory the claims.** From the README and docs, list what the project claims: version, license, supported platforms/OS versions, hardware needs (RAM, storage, CPU/GPU), minimum age or audience restrictions, and install/run commands. Every later check tests one of these claims.
2. **Run the tests the docs name.** Use the exact command the project documents. Report passed, failed, and skipped counts, and name each failing test. If two runs disagree (for example CI results conflict between runs), record both results separately and leave the conflict open — do not pick the passing one as the truth.
3. **Check version consistency.** Compare the version in every place it appears: code constants, package metadata, README, changelog or release notes, and the tag/release if one exists. List each location and value. Mismatched versions are a finding to fix or explain, not something to average away.
4. **Check the license.** Confirm a license file exists and that its text matches the license claimed in the README and package metadata. If the project uses per-file license headers or an exception, check that the files actually carry what the docs say they carry.
5. **Check spec, platform, and age claims against reality.** Supported OS/browser/device claims need a source (documentation, a real run, or a CI matrix). Hardware claims (RAM, disk, speed) need a measurement or a labelled estimate. A minimum-age or eligibility claim must match the project's actual requirements; flag any claim with no source as unverified rather than repeating it.
6. **Review the diff.** Read the full diff of what will ship. Only intended files should change. Generated outputs (built sites, lockfiles, bundled files) should be the ones the build actually produces. Unrelated edits, stray files, and debug leftovers are findings.
7. **Scan for secrets and personal information.** Search the diff and the shipped files for tokens, passwords, API keys, private keys, personal email addresses, real names or addresses that should not be public, account IDs, and local machine paths. Report the file and the type of finding — never copy the secret value into the report or chat.
8. **Rebuild and re-check the live destination when there is one.** If the project publishes a site or package, rebuild from the checked source and confirm the published output matches it. A check of the source does not cover a stale published copy.

## Output format

Report counts first, then details:

- Checked: N · Passed: N · Failed: N · Skipped / not run: N · Conflicts: N
- For every failure, conflict, and not-run check: what it is, where it was seen, and what would close it.
- A verdict in one of three states: **Ready**, **Not ready** (blocking failures listed), or **Ready except the listed unknowns**. Never hide a failure to reach "Ready".

## Stop conditions

- A secret or private credential is found in what would ship: stop. Do not commit, push, or publish it. Report only its location and type, and tell the owner it needs removing and rotating by them.
- Tests fail, or were not run when the release claim depends on them: the verdict is "Not ready" or "Ready except unknowns" — never "tests pass".
- Two sources conflict (test runs, version numbers, license texts): preserve both, name the conflict, and let the owner decide; do not silently pick one.
- A claim has no reachable source (spec, platform, age): label it unverified in the report instead of repeating it as fact.
