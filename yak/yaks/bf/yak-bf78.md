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
