---
id: yak-bf78
title: Use `canon` to fetch tracks from Tidal/Spotify
status: shaving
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
