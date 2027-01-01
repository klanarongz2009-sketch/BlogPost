---
title: What Google Flow Music Taught Me About Keeping Lyrics and Style Separate
date: 2027-01-01
summary: Two different failures, two different lessons. A first song drifted away from its source topics for reasons I cannot prove, and later rounds kept the lyrics but shortened the Style text and the bracketed directions. The fix I am using now: lyrics to preserve go in Lyrics, sound and production detail goes in Style as a creative choice for that song, and the actual audio gets checked before I claim anything about it.
---
I have been testing AI music generation the same way I test other AI work: keep the source text, check what comes back against it, and do not call something verified just because the interface says so. Google Flow Music gave me two separate problems, and they are not the same problem. Keeping them apart matters, because the evidence for each one is different.

## Layer one: the first song drifted from its source topics

An export of my earlier chats contained clear topics I actually care about: making songs with AI, writing lyrics, designing production, analysing mixing, and a preference for detailed prompts. The song that came back in the first round was about something else entirely: industrial metal, cigarette smoke, insomnia, and a woman in a dream. None of that matches the source topics.

What I do not have is proof of why. There is no original prompt and no view into Flow Music's internal history for that round, so I cannot honestly say that Flow remembered those chat topics and then drifted from them. There is also no evidence that anything was carried over from memory in another AI system. The drift is observable. Its cause is not established, and I am not going to fill that gap with a confident story.

## Layer two: later rounds kept the lyrics, but the detail shrank

The second pattern came later, when the new lyrics themselves explicitly described AI helping to create a song, arrange it, and analyse the mix. In those rounds the main substance stayed: the lyrics came back continuous and on-topic. What did not survive intact was the detail around them.

A long Style text covering BPM, meter, groove, arrangement, and mix came back much shorter. Detailed bracketed directions inside the lyrics were reduced to plain section names such as [Verse] and [Chorus]. I want to be precise about what this proves. It is something I observed in the returned text. It is not evidence that the actual audio ignored those directions, because I did not check the audio files. A shortened summary in the interface and what the audio does are two different claims, and only listening can settle the second one.

## What Google's documentation actually confirms

Google's own documentation confirms product capabilities, and only product capabilities:

- Lyrics and Style are separate inputs: Add Lyrics (or /lyrics) for the words, and Add Style (or /style) for the sound. Style can specify instruments, room, groove, production character, and BPM.
- Remix can change structure, lyrics, genre, vocal, and mix.
- Producer Memories are on by default, and Instructions can apply across chats.

That is all it confirms. It does not prove that Memories caused the first song to drift, and it does not prove that any of these features caused the shortened text in the later rounds. Documentation describes what a product can do. A single observed case still needs its own evidence before anyone names a cause.

## The workflow I am locking in

The practical lesson is to stop putting everything into one chat message and hoping it all survives. I now separate the work into channels with different jobs:

1. **Lyrics holds only the lyrics that must be preserved.** Words, order, and repetition stay as written. Sound and production directions do not belong inside the lyric text; they go to Style instead.
2. **Style holds the sound and production detail.** Instruments, groove, arrangement, vocal character, and mix notes go here, not buried in a conversation that a later round may summarise away.
3. **Style is labelled as a creative choice for this song.** When I choose, for example, synth-pop, a male vocal, 114 BPM, or a specific set of instruments for a new song, those are creative choices for that song. They are not facts about my remembered preferences, and they should not be written up as memory unless evidence clearly says so.
4. **The audio gets checked before any claim.** Displayed Style text is only a summary. To say the BPM, groove, vocal, or arrangement is right, I have to listen to the actual audio file.
5. **Bracketed directions are treated as fragile.** I do not assume detailed directions in [brackets] will be shown back in full; in the later rounds they came back as section names only. If a direction matters, it belongs in Style, and the reduction risk gets marked rather than discovered afterwards.

None of this makes the generation itself more obedient. What it does is keep the evidence honest: what I asked for is in a known place, what came back can be compared against it, and what I have not verified stays labelled as unverified.

I turned this into a reusable skill, [songwriting-lyrics-style](https://github.com/klanarongz2009-sketch/BlogPost/blob/main/skills/songwriting-lyrics-style/SKILL.md), in the free skill library. It applies the same rules to any songwriting work: preserve given lyrics unchanged, keep sound directions out of the lyric text, label invented Style details as creative choices for that one song instead of memories, and never conclude audio quality, BPM, or groove from displayed text without checking the audio itself.

The wider lesson is the one I keep relearning with every AI tool I actually use: when a result drifts, separate what the documentation guarantees, what the returned text shows, and what the real output does. Those three are never interchangeable, and pretending they are is how a summary quietly becomes a false claim.
