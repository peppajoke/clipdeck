# Capture contract

What the `capture` machine (Windows game machine) must produce, and where the
sync scripts live in this repo. This is the interface between the recording half
and the editing half. Conform to it and the edit side needs no knowledge of how
the files got to the NAS.

Design rationale is in
`docs/superpowers/specs/2026-08-17-clipdeck-design.md`. This file is the contract
alone.

## Where the code goes

```
capture/
  obs/          committed OBS profile + scene collection (JSON)
  ship.py       moves finished recordings to the NAS
  manifest.py   writes the session manifest
  setup.ps1     installs the OBS config, checks ffmpeg + python
```

Anything under `capture/` runs only when `config/role.json` names role
`capture`. An entry point in the wrong role must refuse by name, not no-op.

## What a session is

One recording session produces two or three files sharing a timestamp prefix:

```
2026-08-17_20-14-03__game.mkv       gameplay video, 2 audio tracks
2026-08-17_20-14-03__cam.mkv        camera video (Source Record output)
2026-08-17_20-14-03__session.json   the manifest
```

The timestamp prefix **is** the session id: `YYYY-MM-DD_HH-MM-SS`, local time,
zero-padded. The suffix is exactly `__game` / `__cam` (double underscore). The
manifest is `__session.json`.

Both video files must come out of **one OBS session** so their timelines share
an origin. When that is not possible, `sync_offset_s` in the manifest carries
the measured offset and a clap marker at the top of the session is required.

## The manifest

Written **after** both recordings have stopped and finished flushing, and
shipped **last**, after both media files have fully landed on the NAS. The edit
side treats a manifest as the signal that a session is complete; a manifest that
arrives before its media makes an incomplete session look ready.

```json
{
  "session": "2026-08-17_20-14-03",
  "layout": "separated",
  "audio": "dual_track",
  "video": {
    "game": "2026-08-17_20-14-03__game.mkv",
    "cam":  "2026-08-17_20-14-03__cam.mkv"
  },
  "tracks": { "mic": 1, "game": 2 },
  "cam_region": null,
  "sync_offset_s": 0.0,
  "game": "Overwatch",
  "obs_profile": "clipdeck-separated",
  "written_by": "clipdeck 0.1.0 / capture"
}
```

| Field | Required | Notes |
|---|---|---|
| `session` | yes | Must equal the filename prefix. |
| `layout` | yes | `separated` \| `composited` \| `game_only` |
| `audio` | yes | `dual_track` \| `mixed` |
| `video.game` | yes | Basename only, never a path. |
| `video.cam` | when `separated` | Omit or null otherwise. |
| `tracks` | when `dual_track` | 1-based audio track indices. |
| `cam_region` | when `composited` | `{"x":,"y":,"w":,"h":}` in source pixels, read off the OBS scene. |
| `sync_offset_s` | yes | Seconds to add to the cam timeline. `0.0` for Source Record. |
| `game` | yes | Human name. Drives thumbnail and title context downstream. |
| `obs_profile` | yes | Which committed profile produced this. |
| `written_by` | yes | Tool and role, for attribution months later. |

Basenames, never paths: the file moves between three filesystems and an absolute
Windows path is meaningless on the Mac.

## OBS settings the manifest is asserting

The manifest claims these are true. `setup.ps1` installs a profile that makes
them true, and the committed profile is the record of them.

- Container **MKV** (or hybrid/fragmented MP4; never plain MP4, which is
  unplayable if OBS crashes mid-recording)
- **Constant** frame rate, not variable. VFR breaks frame-accurate cuts and
  drifts over a long session.
- **Two audio tracks enabled** in Output settings; in Advanced Audio Properties
  the mic is on track 1 only and desktop/game audio on track 2 only. A source on
  both tracks defeats the whole point.
- Source Record on the camera source, writing to the `__cam` filename.
- Filename formatting producing the prefix above.

## Shipping rules

Non-negotiable, because each one is a way to lose or corrupt a session.

1. **Never ship a file still being written.** Stability is judged on **size
   holding still across a re-stat** plus a minimum age. Never on mtime: an
   in-flight write touches mtime constantly on some filesystems and not at all
   on others, so an mtime rule ships a third of a session in a file that looks
   complete.
2. **Never delete the local copy on the strength of an exit code.** Verify the
   destination file: size matches, and ffprobe reads a duration matching the
   source. ffmpeg and copy tools both report success on truncated output.
3. **The manifest ships last.** See above.
4. **Smallest first.** A run cut short by a reboot or a dropped mount has then
   finished the most sessions it could.
5. **Mount-absent and mount-refused are different failures.** The NAS being
   unreachable is normal and self-clearing: quiet, exit 0. A reachable NAS that
   refuses the write never clears on its own: full reason on stderr, exit **3**.
   Exit 1 is a crash and exit 2 is a usage error; keep them distinct so a
   scheduled job's status means something.
6. **One run at a time.** A lock file, with a staleness timeout so a killed run
   does not block forever. Two shippers writing one destination is a corrupt
   file with a clean exit from both.
7. **A dry run logs `dry-run:`, never `done:`.** A hand-run dry pass that writes
   the same log line a real run does will silence a genuine stall alert.
8. **Partial writes use a `.part` name on the destination and are renamed after
   verification.** A reader on the other end must never see an incomplete file
   under its final name.

## The NAS drop

Ship into a directory dedicated to this pipeline. Do not write into any
directory that another tool already reads or triages: medialoop's review app
**unlinks NAS files on rejection**, so a shared directory is a delete button on
raw footage.

The drop path is named in **one** place in this repo and both sides import it
from there. Two copies of a path is how a shipper and a watcher come to
disagree about which folder is the inbox while both look correct.

## Open, for whoever implements this

- Whether the shipper runs on a schedule or watches the OBS output directory.
  Either is fine; a watcher must still apply rule 1.
- Whether the local copy is deleted after verified shipping or retained for N
  days. Retention is safer and the game machine's disk is not the constrained
  one.
