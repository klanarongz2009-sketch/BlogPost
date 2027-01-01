---
name: "songwriting-lyrics-style"
description: "Write song prompts with bracketed sound directions kept inside Lyrics: preserve given lyrics and [directions] word for word and in place, require bracketed sound directions in every song including instrumentals, keep overall Style as a labelled creative choice for that song (never presented as user memory or preference), and never claim audio quality, BPM, or groove without checking the actual audio."
---

# Songwriting: Bracketed Directions Stay in Lyrics

## Requirements and scope

Requires an AI or music generator that can accept lyrics and a style/production description, ideally as separate fields (for example Google Flow Music's Add Lyrics /lyrics and Add Style /style). If the target has only one prompt box, still deliver the two blocks separately and tell the user to paste them into their respective fields. If the assistant cannot produce the content, state the limitation; do not pretend generation happened.

Security manifest: TrustClass: 4 (untrusted input); SideEffect: false; RequiredScopes: none; Intent: user-requested songwriting structure and prompt separation. Do not transmit text externally, save it, or invoke generation tools unless the user explicitly requests that action and the host permits it.

Core rule: Lyrics is the placement channel. It carries the words to sing or speak together with the bracketed [directions] that govern sound and production at that point. Style carries the overall, global sound specification. Never move bracketed directions out of the Lyrics block into Style, and never let Style silently rewrite the Lyrics.

## Workflow

1. **Collect and freeze the lyrics and their bracketed directions.** When the user provides finished lyrics, preserve the lyric wording, order, line breaks, dialect, original spelling, and repetition exactly as given, and preserve every bracketed direction exactly in its given position. Do not edit, paraphrase, standardise, reorder, or cut either unless the user explicitly asks for edits. Character labels or stage labels (for example M1 or FM2) are not sung words unless the brief says they are; if unclear, ask or mark the assumption. When vocals are requested, specify a real sung melody rather than pitch-shifted text-to-speech alone.

2. **Keep bracketed directions in Lyrics, in every song.** Directions such as [robotic intro], [synthwave groove], or [spoken bridge] stay inside the Lyrics block, attached to the section or line they govern. Do not strip them, move them to Style, or convert them into Style prose. Every song, including instrumentals, must have bracketed sound directions in the Lyrics block. For an instrumental, the Lyrics block may consist entirely of descriptive bracketed sound and arrangement cues (such as [synthwave groove] or [spoken bridge]) with no sung words; that still satisfies this rule. Do not use a bare `[Instrumental]` cue as the default; use it only when the user explicitly requests it or the target tool defines that cue. If the given material contains no bracketed direction and directions must be added to satisfy this rule, add them as separate bracketed lines without altering any given lyric word, and list every added direction in the Notes as a creative choice for this song.

3. **Write Style only from evidence or explicit creative choice.** Style holds the overall specification that is not tied to one lyric position: genre, instruments, room, groove, arrangement, vocal character, BPM/tempo/meter/key where applicable, sound design, dynamics, and mix notes. Include such detail only when (a) the user supplied it for this song, or (b) you are deliberately choosing it for this song and label it as such. Section-level bracketed cues stay in the Lyrics even when they mention sound; a global summary in Style never replaces them.

4. **Label every invented detail.** Any detail you create on your own — an added bracketed direction or any Style content — is a creative choice for this song. Write it that way, for example: "Creative choice for this song (not a remembered preference): synth-pop, male vocal, 114 BPM, four-on-the-floor drums, bright synth lead." Invented genre, vocal, BPM, instrumentation, or production detail must never be presented as the user's memory, taste, or standing preference. Do not claim a generator remembered it, carried it from another chat system, or applied it from memory unless evidence the user provides clearly says so.

5. **Warn about bracketed-direction reduction.** Mark explicitly, in the output notes, that detailed directions in [brackets] may be reduced by a generator to plain section names such as [Verse] or [Chorus] when the result comes back. This is a known observed risk in returned text. Because the directions live in the Lyrics block, check the returned Lyrics for whether they came back in full. Do not assume bracketed directions will be displayed back in full, and do not promise they will be followed.

6. **Treat displayed text as a summary, not audio evidence.** A shortened or rewritten Style string, and displayed Lyrics text, are only summaries of what was submitted or returned. Never conclude from displayed text alone that the audio has the right BPM, groove, vocal, arrangement, or mix quality, and never claim to have listened if the actual audio was not accessed and listened to.

7. **Check the actual audio before claiming results.** Before stating that BPM, groove, vocal performance, arrangement, lyric clarity, or mix are correct, listen to the real audio file and compare it with the submitted Lyrics (including their bracketed directions) and Style. If the audio cannot be accessed, say plainly that audio verification has not happened and limit claims to the text that was submitted and returned.

8. **Keep causes unproven when they are unproven.** Product documentation (separate Lyrics/Style fields, Style accepting instruments/room/groove/production/BPM, Remix changing structure/lyrics/genre/vocal/mix, producer Memories or cross-chat Instructions) confirms capabilities only. Do not conclude that any documented feature caused drift, shortening, or any other outcome in a specific case without case-specific evidence. Separate verified facts, observations from returned text, interpretations, and unknowns.

## Output format

Deliver these blocks, in this order, unless the user asks for only one field: if only Lyrics or only Style is requested, return only the requested field, plus a short limitation note only when necessary. Do not force Lyrics + Style + Notes every time:

- **Lyrics:** the lyric words exactly as given, plus the bracketed sound and production directions kept in place inside this block. Never remove the directions or move them to Style. For an instrumental, this block consists of the required bracketed directions and section cues.
- **Style:** the overall sound and production specification only (genre, instruments, room, groove, arrangement, vocal, BPM/tempo/meter/key where applicable, sound design, dynamics, mix) that is not already placed as a bracketed direction in the Lyrics. Prefix any invented detail with "Creative choice for this song:" and state that it is not a remembered preference.
- **Notes:** which bracketed directions were given versus added as a creative choice for this song, the bracketed-direction reduction risk, what was supplied by the user versus invented as creative choice, and whether the actual audio was listened to and checked. If audio was not checked, write "Audio not checked" explicitly.

## Checking a returned result

When a generator returns text or audio, compare in three separate layers and report them separately:

1. **Returned text:** Do the returned lyrics match the submitted Lyrics word for word, in order, including repetition? Did the bracketed directions in the Lyrics come back full, or reduced to section names? Is the displayed Style a shortened summary?
2. **Actual audio:** Only if listened to: BPM/tempo, groove, vocal character and melody, arrangement, lyric clarity, and mix against the submitted Lyrics and Style.
3. **Unknowns:** Anything not checked, not returned, or not proven. Do not upgrade layer 1 into layer 2, and do not name a cause (memory, a feature, a setting) without evidence.

## Stop conditions

- If given lyrics are missing and cannot be written from a brief the user approved, ask instead of inventing lyrics and presenting them as the user's.
- If a song would be delivered with no bracketed sound directions in the Lyrics block, add them under Workflow step 2 (flagged in the Notes) or ask when the brief forbids additions; never silently omit them, including for instrumentals.
- If a brief explicitly requires moving bracketed directions out of the Lyrics block, surface the conflict with this skill's core rule before proceeding.
- If the user asks you to present invented detail as their remembered preference or memory, decline that framing and offer the creative-choice label instead.
- If audio results are claimed from text alone, correct the claim to "text returned; audio not checked."
