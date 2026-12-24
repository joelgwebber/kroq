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
needs: human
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
