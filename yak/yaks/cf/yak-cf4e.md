---
id: yak-cf4e
title: Web player
status: shaving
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
