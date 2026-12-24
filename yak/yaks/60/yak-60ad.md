---
id: yak-60ad
title: Fetch tracks and radio samples
status: shorn
type: task
priority: 3
created: '2026-12-24T20:00:38Z'
---

This will likely take a combination of agent and human effort to fetch upstream sources.
Note that you have `sightmap browser` for local browser-use, and `yt-dlp for fetching MP4s from YouTube.

[kroq-sources](yak-60ad/kroq-sources.md)

#### 2026-12-24T20:29:59Z

*kroq-lead · kind: move · from: hairy · to: shaving · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: hairy -> shaving

#### 2026-12-24T20:30:26Z

*kroq-lead*

Decision: media lives outside the repo, in `$KROQ_MEDIA` (default `~/Music/kroq`); the repo commits only manifests ([sources/README.md](code:sources/README.md)).

- Why: Delta's isolated worktrees don't carry untracked or gitignored files between threads, and the airchecks are hundreds of MB. One absolute directory is shared by every thread on this machine.
- Rejected: committing media (repo weight, LFS for a personal project); gitignored `media/` in the repo (invisible to sibling worktrees).
- One manifest per fetcher (`archive.yaml`, `web.yaml`, `tracks.yaml`) so parallel fetchers never conflict.
- Fetch keeps original bytes; trimming and normalising belong to the build ([yak-41d2](/yak/yaks/41/yak-41d2.md)).

Split: [yak-7223](/yak/yaks/72/yak-7223.md) (archive.org) and [yak-aa29](/yak/yaks/aa/yak-aa29.md) (YouTube and other sites) go to subthreads; songs come through canon in [yak-bf78](/yak/yaks/bf/yak-bf78.md).

#### 2026-12-24T21:27:59Z

*kroq-lead*

All fetchers done: archive.yaml (55 fetched, 1 needs-human: 3.6 GB Video One original), web.yaml (33 fetched, 3 unavailable: tribe-and-stickers promo, Super Stores ad, Jed 'what the hell' drop), tracks.yaml (87 songs incl. 7-inch edits, 2 unavailable). About 12 GB in ~/Music/kroq. Evidence: tools/kroq.py sources lists every entry; fetchers checked each file and image exists.

#### 2026-12-24T21:28:00Z

*kroq-lead · kind: move · from: shaving · to: shorn · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: shaving -> shorn

#### 2026-12-24T21:28:00Z

*kroq-lead · kind: change · section: none*

No user-facing change.
