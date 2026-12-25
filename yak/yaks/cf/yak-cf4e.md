---
id: yak-cf4e
title: Web player
status: shorn
type: task
priority: 3
created: '2026-12-24T20:21:59Z'
---

Create a simple HTML/js player UI that lets anyone navigate the tapes, listen to tracks, and associated images with them (eg, for album art, images related to ads and promos, and so forth).

#### 2026-12-24T20:38:07Z

*kroq-lead · kind: move · from: hairy · to: shaving · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: hairy -> shaving

#### 2026-12-24T20:39:34Z

*kroq-lead*

First cut: [player/index.html](code:player/index.html), published into `build/web/` by `tools/kroq.py build <side> --web` (one static page, no dependencies).

- Side tabs from `sides.json`; now-playing card (art, kind badge, title, artist, year, notes); transport; scrub bar with a tick at each segment; segment list with start times and per-segment download links.
- Keys: Space, ←/→ ±10 s, Shift+←/→ previous/next segment. Deep links `#<side>/<n>`. Media Session metadata for lock screens. Rolls on to the next side at the end.
- Smoke test against a 3-segment demo side (an 1988 Blade aircheck clip, two canon-fetched tracks): `#demo/2` opened on segment 2 at 0:19 with its art; Next moved to segment 3 at 47.01 s and the hash followed. Autoplay was blocked under automation, as browsers do without a click.

Not yet: real sides, a listen on a phone.

#### 2026-12-24T20:39:35Z

*kroq-lead · kind: ask · needs: human*

asked: needs human

The player streams each side as **one file**, with segments as chapters, rather than one file per segment. Is that OK?

- Why I lean this way: crossfades and DJ talk-overs stay exactly as built. Separate AAC files leave small gaps at every boundary, because of encoder padding, unless the player stitches them in Web Audio, which is more code and touchier on iOS. Seeking a single file is a plain HTTP range request, which every static host handles.
- The per-segment files are still built and offered as downloads next to each segment.
- The alternative: play the per-segment files back to back through Web Audio for gapless playback. That's doable if you'd rather serve small files, for example because of a host limit on file size.

#### 2026-12-24T20:48:56Z

*Joel Webber · kind: answer · needs: agent*

That makes perfect sense to me. As long as the player can deal with chapter markers, either embedded in the file (if such a thing is possible with whatever format / container we're using), or externalized.

#### 2026-12-24T20:52:45Z

*kroq-lead · kind: pickup*

picked up

Decision: one file per side with chapters. Chapters are now both in the JSON index (the player's) and embedded in side.m4a as MP4 chapters; ffprobe -show_chapters on a demo build lists both segments with titles.

#### 2026-12-24T22:42:44Z

*kroq-lead*

Verified on the real build: all four sides in [build/web/](code:build/web/) (441 MB), served by `npx http-server` (range requests).

- Four side tabs load from `sides.json`. `#t1a/7` opened on segment 7, Shake the Disease, at 17:56 with its album art. Clicking row 12 seeked to 35:02 (Suburbia), and the hash followed (`#t1a/12`).
- Titles and albums drop catalog suffixes ("(2011 Remaster)", "[2008 Remaster]", "(Deluxe)").
- Not checked: a phone or Safari, and a hosted deploy.

#### 2026-12-24T22:42:45Z

*kroq-lead · kind: move · from: shaving · to: shorn · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: shaving -> shorn

#### 2026-12-24T22:42:45Z

*kroq-lead · kind: change*

A static web player for the tapes: side tabs, chapters, art, deep links; each side also carries embedded MP4 chapters

#### 2026-12-25T23:20:00Z

*kroq-lead*

Round 3 (Joel's notes): fixed-height deck (232 px whatever plays; titles and lines clipped), art letterboxed, DJ clips show period KROQ logos instead of the set thumbnails (one was an unknown woman), listener captions replace manifest notes (notes never reach the web now), 2B renamed Mexican Radio. R2 media refreshed; j15r c2e29ed pushed, but Netlify hadn't deployed it 22 min later. QR cards: tools/qrcard.py, two 46x58 mm cards linking #t1a and #t2a, decoded back to the right URLs with zxing.

#### 2026-12-25T23:25:18Z

*kroq-lead*

Netlify deployed c2e29ed (checked 23:25 UTC): live t2b.json titled 'Tape 2, Side B: Mexican Radio', no notes fields, captions present, letterbox CSS live, X-Robots-Tag intact.
