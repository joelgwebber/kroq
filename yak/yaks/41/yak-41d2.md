---
id: yak-41d2
title: Local editing stack
status: shorn
type: task
priority: 3
created: '2026-12-24T20:26:02Z'
---

Some simple CLI for editing these tracks into their final form, declaratively. Eg, a simple yaml file that allows us to organize input tracks, clipping, cross-fading, and maybe some basic volume/eq parameters to deal with varying input quality.

Rather than being interactive, we can just do it like a "build" step, though it would be convenient to be able to test particular sections of output without having to rebuild the whole thing. We'll also need the output to be playable end-to-end for line-out recording to tape. But also to produce separated files for serving & seeking in the web player.

#### 2026-12-24T20:33:23Z

*kroq-lead · kind: move · from: hairy · to: shaving · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: hairy -> shaving

#### 2026-12-24T20:37:56Z

*kroq-lead*

First cut of the editing stack: [tools/kroq.py](code:tools/kroq.py), spec format in [tapes/README.md](code:tapes/README.md).

- Python 3 + PyYAML + ffmpeg 9; no other dependencies.
- Per-segment render (trim, EQ, EBU R128 loudness match to -16 LUFS by default, gain, fades) cached by a hash of its shape; sides are laid out with `overlap` (crossfade, talk-over, or a gap when negative) and summed through a limiter.
- `build` writes `side.flac` for line-out; `--from/--to` writes `preview.flac` (with `--play`); `--web` writes one AAC side file, per-segment cuts and a JSON index for the player.
- Smoke test on two canon-fetched tracks with a 3 s crossfade: segment lufs measured -13.9 / -12.2, gains applied, total 38.98 s, cuts 17.0 + 21.98 s sum to the side, partial build and `check` work.

Not yet: real tape specs (waiting on sources), a full-side listen.

#### 2026-12-24T22:13:43Z

*kroq-lead*

Added `transcribe` and `grep` to [tools/kroq.py](code:tools/kroq.py): on-device mlx-whisper (`large-v3-turbo`, installed with `uv tool install mlx-whisper`) writes `<media>/transcripts/<id>.json`, and `grep` searches them with timestamps.

- Speed on the M4 Max: about 85x real time (90 min of aircheck in about 65 s). All 80 non-song sources (about 50 hours) are transcribed.
- First real side build ([tapes/t1b.yaml](code:tapes/t1b.yaml)): integrated -16.0 LUFS, true peak -3.0 dBFS, 1.5 min cold.

#### 2026-12-24T22:42:45Z

*kroq-lead*

All four sides build end to end from [tapes/](code:tapes/) with `tools/kroq.py build tapes/<side>.yaml --web`.

```text
t1a 42:44  I: -16.0 LUFS  true peak -0.9 dBFS
t1b 39:10  I: -16.0 LUFS  true peak -3.0 dBFS
t2a 29:54  I: -16.0 LUFS  true peak -1.8 dBFS
t2b 36:55  I: -16.0 LUFS  true peak -0.6 dBFS
```

The limiter ceiling is now -1 dBFS. Joel hasn't listened yet; tuning in/out points and gains is spec editing ([yak-7e79](/yak/yaks/7e/yak-7e79.md)), not tool work.

#### 2026-12-24T22:42:46Z

*kroq-lead · kind: move · from: shaving · to: shorn · thread: ksQQZHGbyGrdS1GeIU6gRfDfqZLOAMo5E5IBxBCA0aLJyrhJPreUvVwLftHG*

moved: shaving -> shorn

#### 2026-12-24T22:42:46Z

*kroq-lead · kind: change*

`tools/kroq.py` builds tape sides from YAML: line-out FLAC, partial previews, web export, transcript search
