---
id: yak-bf78
title: Use `canon` to fetch tracks from Tidal/Spotify
status: shorn
type: task
priority: 3
created: '2026-12-24T20:17:04Z'
---

For original music tracks, we should be able to use our local `canon` binary to do the fetching. It may require some tweaking, so feel free to edit the source to make this feasible.

#### 2026-12-24T20:31:44Z

*kroq-lead · kind: move · from: hairy · to: shaving · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: hairy -> shaving

#### 2026-12-24T20:37:23Z

*track-fetch*

track-fetch: starting main picks. Plan: search each song via canon tidal-get, choose original studio versions, fetch, ffprobe, write sources/tracks.yaml.

#### 2026-12-24T20:39:41Z

*kroq-lead*

canon side done: `canon fetch <tidal|spotify> <id> --out <path>` (canon farm `canon-92d1`, commit `274b2ca` in the Delta canon worktree, not pushed). Verified live on both services: Tidal gives FLAC in MP4 with full metadata, Spotify gives Ogg Vorbis 320k with no metadata.

The song fetch is handed to a subthread, which writes `sources/tracks.yaml` (about 37 main picks plus alternates) using the binary built in that worktree.

#### 2026-12-24T20:47:57Z

*track-fetch*

track-fetch summary: fetched 71 tracks with `canon fetch tidal` (39 main picks + 32 alternates; wait: main list is 40 songs, alternates 31 + 1 unavailable). 1 unavailable: Oingo Boingo "Cinderella Undercover" (Tidal has only live-album/live versions). Manifest: sources/tracks.yaml, commit [85100a2](commit:85100a2) (not pushed). Total tracks dir 1.9G, all FLAC-in-M4A 44.1k/16. Version calls for a human to check are listed in each entry's notes: pretty-in-pink (original 1981 vs the 1986 re-recording KROQ played), true-faith (only the 5:55 Substance version), enjoy-the-silence / personal-jesus (album versions, not 7" edits), hero-takes-a-fall (only "Single Remix" on Tidal), last-cigarette (1987 Box Office Bomb vs 1989 Stuck in Wonderamaland), master-and-servant, bizarre-love-triangle, rock-n-roll-high-school. Years: Tape 1 Side A use the KROQ years given; all others use single/original release year.
Friction: tidal search results have no release date and compilation/remaster dups abound, so album tracklists (/v1/albums/<id>/tracks) were needed to find original-album copies; terminal background jobs launched with ( & ) die with the call, use background:true.

#### 2026-12-24T20:48:02Z

*track-fetch*

Correction to the summary above: counts are 40 main + 31 alternates = 71 fetched, plus 1 unavailable alternate (Cinderella Undercover); 72 manifest entries. Commit: [85100a2](commit:85100a2).

#### 2026-12-24T20:48:25Z

*kroq-lead*

Summary: [sources/tracks.yaml](code:sources/tracks.yaml) has 72 songs; 71 fetched as lossless FLAC (44.1 kHz/16-bit, in M4A) with album art, 1.9 GB in `~/Music/kroq/tracks`.

- All 40 main picks; 31 of 32 alternates. Unavailable: Oingo Boingo "Cinderella Undercover" (Tidal has only live versions).
- Version calls for Joel to check are in each entry's `notes`; the big one is Pretty in Pink: the original 1981 recording was fetched, but KROQ in 1986 most likely played the 1986 re-recording (Tidal `1149532`).
- Evidence: `tools/kroq.py sources --kind track` lists 71 `fetched` entries; every `file` and `image` exists (checked by the fetch thread).

#### 2026-12-24T20:48:25Z

*kroq-lead · kind: move · from: shaving · to: shorn · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: shaving -> shorn

#### 2026-12-24T20:48:25Z

*kroq-lead · kind: change*

Tape songs fetched from Tidal as lossless files, via `canon fetch`
