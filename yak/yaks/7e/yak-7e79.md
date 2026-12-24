---
id: yak-7e79
title: Write the four tape side specs
status: hairy
type: task
priority: 3
created: '2026-12-24T20:48:41Z'
depends_on:
- yak-7223
tags:
- media
---

#### 2026-12-24T20:48:47Z

*kroq-lead · kind: ask · needs: human*

asked: needs human

With the fetched (mostly album) versions, the songs alone don't fit Tape 1 (a C90 side is 45:00):

| side | songs | songs alone | room left for clips |
| --- | --- | --- | --- |
| 1A (1984–86) | 12 | 56:45 | −11:45 |
| 1B (1987–90) | 12 | 53:05 | −8:05 |
| 2A (Rodney) | 7 | 24:34 | +20:26 |
| 2B (Loveline) | 9 | 32:46 | +12:14 |

How should Tape 1 come down to about 40 minutes of songs, leaving roughly 5 minutes for 3–4 clips?

1. Use the 7" edits radio actually played where Tidal has them: Enjoy the Silence, Personal Jesus, Shout, How Soon Is Now, etc. This saves maybe 6–8 minutes a side and sounds more like the radio. Ids are in `sources/tracks.yaml` notes.
2. Drop 2–3 songs per side (move them to an extra tape).
3. Fade some songs early, the way a DJ would talk over an outro.

My lean: 1 first, then 3 for the last minute or two. Separately, Tape 2 has room for 4–6 more songs or longer Rodney/Loveline clips; tell me which you'd rather.

#### 2026-12-24T20:56:44Z

*edit-fetch*

edit-fetch progress: fetched 15 Tidal 7" edits/alternates to `~/Music/kroq/tracks` (How Soon Is Now 3:41, Head Over Heels 4:17, Suburbia 4:05, Oh L'amour 3:08, Pretty in Pink 1986 4:13, True Faith 4:12, So Alive 3:47, Personal Jesus 3:45, Ball and Chain 4:40, Enjoy the Silence 4:15, Shout US 4:07, Master and Servant 3:46, NLMDA 4:20, BLT Shep 7" remix edit 3:45, Hero album mix 2:52). Manifest not yet written. Tidal lacks the Dazzle 7" (3:38-3:41 per Discogs/hitparade) and Just Another Day 7" (3:56); trying YouTube fallback for those two.

#### 2026-12-24T20:59:37Z

*edit-fetch*

edit-fetch summary (commit [5ae86d9](commit:5ae86d9), `sources/tracks.yaml` only, 17 entries appended: 16 fetched, 1 unavailable; album entries untouched). Not pushed.

Tape 1 Side A (album total 56:45)
| song | chosen (id) | dur | saved vs album |
| --- | --- | --- | --- |
| The Killing Moon | killing-moon (album; Songs to Learn & Sing 217170 is 5:46, 2 s, not taken) | 5:48 | 0:00 |
| How Soon Is Now? | how-soon-is-now-7in | 3:41 | 3:07 |
| Dazzle | dazzle-7in (YouTube, official channel video = 7" version) | 3:38 | 1:53 |
| Head Over Heels | head-over-heels-7in (Bascombe 7" N.Mix) | 4:17 | 0:45 |
| Shake the Disease | shake-the-disease (already single length) | 4:48 | 0:00 |
| In Between Days | in-between-days (already single length) | 2:58 | 0:00 |
| Just Another Day | just-another-day (7" 3:56 not obtainable) | 5:12 | 0:00 |
| If You Leave | if-you-leave (already single length) | 4:28 | 0:00 |
| Pretty in Pink | pretty-in-pink-1986 (re-recording) | 4:13 | -0:15 vs 1981 |
| Suburbia | suburbia-7in | 4:05 | 1:02 |
| Anything, Anything | anything-anything (already single length) | 3:26 | 0:00 |
| Oh L'Amour | oh-lamour-7in | 3:08 | 0:29 |
Side A songs total: 49:44 = 9:44 OVER the 40:00 target.

Tape 1 Side B (album total 53:05)
| song | chosen (id) | dur | saved vs album |
| --- | --- | --- | --- |
| Just Like Heaven | just-like-heaven (single length) | 3:32 | 0:00 |
| Stop Me If You Think... | album (single length) | 3:36 | 0:00 |
| True Faith | true-faith-7in | 4:12 | 1:43 |
| Lips Like Sugar | lips-like-sugar (UK 7" is 4:35, not on Tidal) | 4:52 | 0:00 |
| We Close Our Eyes | album (7" is 3:37) | 3:39 | 0:00 |
| Peek-a-Boo | album | 3:13 | 0:00 |
| Every Day Is Like Sunday | album | 3:35 | 0:00 |
| So Alive | so-alive-7in | 3:47 | 0:31 |
| Personal Jesus | personal-jesus-7in | 3:45 | 1:11 |
| Been Caught Stealing | album (promo is 3:33) | 3:34 | 0:00 |
| Ball and Chain | ball-and-chain-7in | 4:40 | 1:03 |
| Enjoy the Silence | enjoy-the-silence-7in | 4:15 | 1:58 |
Side B songs total: 46:40 = 6:40 OVER 40:00.

Alternates / extras fetched: shout-7in 4:07 (US edit; album 6:33), master-and-servant-7in 3:46 (album 4:13), never-let-me-down-again-7in 4:20 (album 4:48), bizarre-love-triangle-single-remix 3:45 (Shep Pettibone 7" remix edit; album 4:23), hero-takes-a-fall-album-mix 2:52 (Super Hits "Album Version", 1984 ISRC code; existing Single Remix is 2:55; not confirmed by ear).

Unavailable: Just Another Day 7" short version (3:56, MCA-52726). Not on Tidal; YouTube only has video edits (4:04-4:07) that are not plainly the 7". Recorded as just-another-day-7in, status unavailable.

Verdict: 7" edits alone do not reach 40:00 (side A -7:01, side B -6:25 vs album). Remaining gap per side is 9:44 and 6:40. Needs dropping songs or DJ-style early fades as well (option 2/3 in the earlier ask). Biggest remaining items: A: Killing Moon 5:48, Dazzle 3:38 chosen, Just Another Day 5:12, Shake the Disease 4:48; B: Lips Like Sugar 4:52, Ball and Chain 4:40.

Friction: Tidal's duration labels were not enough to tell a 7" from a remaster, so I checked Discogs/hitparade pages for several (HSIN 3:41, Dazzle 3:38/3:41, True Faith 4:10, Oh L'amour 3:06, Head Over Heels credit). Not verified against a 7" listing: Suburbia, Ball and Chain, Pretty in Pink 1986 length. Homebrew yt-dlp failed the n-challenge (deno error); the nightly yt-dlp_macos worked from the scratch dir. Dazzle is a lossy opus rip (YouTube stream, not re-encoded).

#### 2026-12-24T21:00:15Z

*kroq-lead*

Joel (in chat): use the 7-inch edits where findable, plus the 1986 Pretty in Pink and the single remixes. Fetched in 5ae86d9; Tape 1 is still 9:44 (A) and 6:40 (B) over a 40:00 song budget.

#### 2026-12-24T21:00:15Z

*kroq-lead · kind: ask · needs: human*

asked: needs human

The 7" edits leave Tape 1 over budget (40:00 of songs per side, with about 5 minutes left for clips): Side A runs 49:44 and Side B 46:40. Proposal, using Tape 2's spare room:

1. Side A: move Dramarama "Anything, Anything" (3:26) to Tape 2 Side B, the Loveline side, where a local band fits. Drop Oingo Boingo "Just Another Day" (5:12); the side keeps the Boingo promo, and Boingo is on Side B with "We Close Our Eyes". Side A comes to 41:06, and early fades on two outros close the rest.
2. Side B: move Social Distortion "Ball and Chain" (4:40) to Tape 2 Side A, since Rodney played Social D and that side has 20 minutes free. Drop Echo & the Bunnymen "Lips Like Sugar" (4:52); Echo already opens Side A. Side B comes to 37:08, which leaves room for a longer Kevin & Bean clip.

OK as is, or would you rather drop different songs?

#### 2026-12-24T21:27:19Z

*Joel Webber · kind: answer · needs: agent*

Great, that sounds like a plan to me!

#### 2026-12-24T21:27:49Z

*kroq-lead · kind: pickup*

picked up

Plan approved; writing the four side specs.
