---
id: yak-aa29
title: Fetch YouTube and other web sources
status: shorn
type: task
priority: 3
created: '2026-12-24T20:30:00Z'
parent: yak-60ad
tags:
- media
---

#### 2026-12-24T20:31:13Z

*web-fetch · kind: move · from: hairy · to: shaving · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMpIj5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: hairy -> shaving

#### 2026-12-24T20:35:54Z

*web-fetch*

Milestone 1: fetched 6 YouTube candidates (5 ok; k9_chXd9Q10 "This video is not available"), Biafra interview (YouTube embed yDbJkjWgNg0 on sacramentomusicarchive), Hitchcock Loveline 1989-04-24 (archive.org robynhitchcock1989-04-24, 11 FLAC), 3 pastdaily mp3s (Go-Go's 1980; Rodney 1979-04-08 parts 1+2). airchexx.com is dead (Wix "ConnectYourDomain" 404) but both pages + mp3s are in the Wayback Machine; fetched mp3s from there. Next: kroqjingles.com scouting, ad searches.

#### 2026-12-24T20:43:10Z

*web-fetch*

Done. sources/web.yaml committed as 1373c8a: 36 entries (33 fetched, 3 unavailable), ~800 MB under ~/Music/kroq.

Fetched: 6 YouTube candidates (all 6; k9_chXd9Q10 needed the nightly yt-dlp), Biafra/Rodney 1982-01-10 (YouTube embed yDbJkjWgNg0, audio webm), Hitchcock Loveline 1989-04-24 (11 FLAC from archive.org robynhitchcock1989-04-24 into raw/archive/), pastdaily Go-Go's 1980-03-30 + Rodney 1979-04-08 p1/p2, airchexx Boss 1982 + Anderson 1984 (site dead; mp3s from Wayback), kroqjingles "ROQ of the 80s" jingles mp3, plus 9 scouting YouTube clips (Oingo Boingo promo/bumper, KROQ commercial, Rock of California 1980, Ian Whitcomb IDs 1984, Bangles Rodney jingle 1983, 2x Federated, 1x Crazy Gideon).

Unavailable: Super Stores car stereo ad (no match), Jed the Fish "what the hell" drop (no standalone; airchexx-style candidates listed in manifest), "tribe and stickers" promo (none of the 6 candidates; all are the animated-logo spot, 3 with Pacific Amphitheatre footage, C1AMxJ is an audio drop; audio not heard).

kroqjingles.com scouting: WordPress/Elementor site, players are AudioIgniter playlists (?audioigniter_playlist_id=N; JSON with direct mp3 under /Audio Files/KROQ/). 70s/early-80s page: 10 players (1972 AM opening day, Great Simulcast AM promos, FM birth 1973-11-16, 70s jingles #1-3 + combined, ROQ of the 80s jingles+IDs [fetched], Future Rock 1981-03-08 [137 MB mp3, not fetched]). 80s off-air page: 47 Mixcloud embeds (Retro Radio Joe, stevie-nics), 1981-1988 (Jed/Danny Elfman 7/81, Freddie Snakeskin 7/2/81, Sam Freeze 7/26/82 x4, Dusty Street 8/15/83 x3, 12/31/83, 1984 Mason/Wild Bill/Snakeskin/Sam Freeze, 1985-88 sets). YouTube page: ~85 embeds (promos, airchexx, interviews). Also KMET pages. Mixcloud not fetched (scouting only).

Friction: Homebrew yt-dlp 2026.10.26 fails n-challenge (deno) and cannot fetch k9_chXd9Q10 (SABR-only); nightly 2026.12.22 (in scratch, not installed) works. Two clips 403 on default format selection; explicit -f 136+140 worked. airchexx.com returns Wix 404; Wayback has page+mp3. sightmap browser start dropped a .sightmap/ dir in the repo (removed).

#### 2026-12-24T20:43:10Z

*web-fetch · kind: move · from: shaving · to: shorn · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMpIj5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: shaving -> shorn

#### 2026-12-24T20:43:10Z

*web-fetch · kind: change · section: none*

No user-facing change.
