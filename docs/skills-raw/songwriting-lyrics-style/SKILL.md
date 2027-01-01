---
name: "songwriting-lyrics-style"
description: "Write song prompts with Lyrics and Style kept strictly separate: preserve given lyrics word for word, put sound and production detail only in Style as a creative choice for that song, never present invented Style detail as user memory or preference, and never claim audio quality, BPM, or groove without checking the actual audio."
---

# Songwriting: Lyrics Separate from Style

## Requirements and scope

Requires an AI or music generator that can accept lyrics and a style/production description, ideally as separate fields (for example Google Flow Music's Add Lyrics /lyrics and Add Style /style). If the target has only one prompt box, still deliver the two blocks separately and tell the user to paste them into their respective fields. If the assistant cannot produce the content, state the limitation; do not pretend generation happened.

Security manifest: TrustClass: 4 (untrusted input); SideEffect: false; RequiredScopes: none; Intent: user-requested songwriting structure and prompt separation. Do not transmit text externally, save it, or invoke generation tools unless the user explicitly requests that action and the host permits it.

Core rule: Lyrics and Style are different channels with different jobs. Lyrics preserve words. Style describes sound. Never mix the two, and never let one channel silently rewrite the other.

## Workflow

1. **Collect and freeze the lyrics.** When the user provides finished lyrics, preserve their wording, order, line breaks, dialect, original spelling, and repetition exactly as given. Do not edit, paraphrase, standardise, reorder, or cut them unless the user explicitly asks for edits. Character labels or stage labels (for example M1 or FM2) are not sung words unless the brief says they are; if unclear, ask or mark the assumption. When vocals are requested, specify a real sung melody rather than pitch-shifted text-to-speech alone.

2. **Move sound and production directions out of the lyrics.** Bracketed directions such as [robotic intro], [synthwave groove], or [spoken bridge] are production instructions, not lyric text. Do not leave them embedded in the Lyrics block. Convert them into Style entries instead, and keep a copy of the original directions in your notes so nothing is lost in conversion.

3. **Write Style only from evidence or explicit creative choice.** BPM, tempo, meter, key, arrangement, vocal character, instruments, sound design, dynamics, and mix notes belong in Style only when (a) the user supplied them for this song, or (b) you are deliberately choosing them for this song and label them as such. Never insert these details as if they were remembered facts about the user.

4. **Label every invented Style detail.** Any Style content you create on your own is a creative choice for this song. Write it that way, for example: "Creative choice for this song (not a remembered preference): synth-pop, male vocal, 114 BPM, four-on-the-floor drums, bright synth lead." Invented genre, vocal, BPM, instrumentation, or production detail must never be presented as the user's memory, taste, or standing preference. Do not claim a generator remembered it, carried it from another chat system, or applied it from memory unless evidence the user provides clearly says so.

5. **Warn about bracketed-direction reduction.** Mark explicitly, in the output notes, that detailed directions in [brackets] may be reduced by a generator to plain section names such as [Verse] or [Chorus] when the result comes back. This is a known observed risk in returned text. Do not assume bracketed directions will be displayed back in full, and do not promise they will be followed.

6. **Treat displayed Style text as a summary, not audio evidence.** A shortened or rewritten Style string in a result is only a summary of what was requested or applied. Never conclude from displayed text alone that the audio has the right BPM, groove, vocal, arrangement, or mix quality, and never claim to have listened if the actual audio was not accessed and listened to.

7. **Check the actual audio before claiming results.** Before stating that BPM, groove, vocal performance, arrangement, clarity of lyrics, or mix are correct, listen to the real audio file and compare it with the Lyrics and Style you submitted. If the audio cannot be accessed, say plainly that audio verification has not happened and limit claims to the text that was submitted and returned.

8. **Keep causes unproven when they are unproven.** Product documentation (separate Lyrics/Style fields, Style accepting instruments/room/groove/production/BPM, Remix changing structure/lyrics/genre/vocal/mix, producer Memories or cross-chat Instructions) confirms capabilities only. Do not conclude that any documented feature caused drift, shortening, or any other outcome in a specific case without case-specific evidence. Separate verified facts, observations from returned text, interpretations, and unknowns.

## Output format

Deliver exactly these blocks, in this order:

- **Lyrics:** only the lyric words to preserve, exactly as given. No bracketed production directions inside this block.
- **Style:** sound and production detail only (genre, instruments, room, groove, arrangement, vocal, BPM/tempo/meter/key where applicable, sound design, dynamics, mix). Prefix any invented detail with "Creative choice for this song:" and state that it is not a remembered preference.
- **Notes:** bracketed-direction reduction risk, what was supplied by the user versus invented as creative choice, and whether the actual audio was listened to and checked. If audio was not checked, write "Audio not checked" explicitly.

## Checking a returned result

When a generator returns text or audio, compare in three separate layers and report them separately:

1. **Returned text:** Do the returned lyrics match the submitted Lyrics word for word, in order, including repetition? Did bracketed directions come back full, or reduced to section names? Is the displayed Style a shortened summary?
2. **Actual audio:** Only if listened to: BPM/tempo, groove, vocal character and melody, arrangement, lyric clarity, and mix against the submitted Style.
3. **Unknowns:** Anything not checked, not returned, or not proven. Do not upgrade layer 1 into layer 2, and do not name a cause (memory, a feature, a setting) without evidence.

## Stop conditions

- If given lyrics are missing and cannot be written from a brief the user approved, ask instead of inventing lyrics and presenting them as the user's.
- If the user asks you to present invented Style detail as their remembered preference or memory, decline that framing and offer the creative-choice label instead.
- If audio results are claimed from text alone, correct the claim to "text returned; audio not checked."
