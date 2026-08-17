# clipdeck — design

**Status:** proposed, awaiting review
**Date:** 2026-08-17
**Supersedes:** medialoop (frozen, not forked; pieces ported by hand)

## What this is

A face-cam Shorts pipeline across two machines. Every clip has Jack's face in it,
from a real camera. A recording session becomes one or more vertical shorts with
the camera above the gameplay and corrected, eye-catching subtitles.

## What this is not

- Not a fork of medialoop. medialoop is frozen and stays readable; specific
  pieces (the YouTube uploader, the thumbnail generator, ffmpeg helpers, the
  caption builder) are ported deliberately, one at a time, with their reasons.
- Not an editorial engine. It proposes moments; a human greenlights them.
- Not a backlog processor. The ~247GB of existing NAS sessions stay archived.
- Not multi-platform publishing on day one. YouTube first, structured so TikTok
  and Reels are added later without rework.

## Two machines, one repo

| Role | Machine | Job |
|---|---|---|
| `capture` | Windows game machine | Record with OBS. Ship finished recordings to the NAS. Nothing else. |
| `edit` | This Mac | Ingest, detect, review, render, subtitle, publish. |

`config/role.json` (per-machine, gitignored) names the role. Every entry point
refuses to run in the wrong role by name rather than doing nothing. `git pull`
plus `setup` is the whole deployment on either machine.

### The OBS configuration is committed

The single highest-leverage decision here. OBS stores profiles and scene
collections as JSON under `%APPDATA%\obs-studio\`. Those files live in
`capture/obs/` in this repo, and `setup` installs them.

That makes the capture contract version-controlled instead of remembered:

- MKV container, constant frame rate
- Two audio tracks: mic alone on track 1, game audio alone on track 2
- The Source Record plugin writing the camera source to its own file
- The filename convention below

A capture setting that drifts becomes a diff. A second game machine becomes a
clone. And the settings this pipeline depends on cannot be silently changed in a
dialog box with nothing recording that they were.

### Filenames and the shared clock

```
2026-08-17_20-14-03__game.mkv
2026-08-17_20-14-03__cam.mkv
2026-08-17_20-14-03__session.json
```

The timestamp prefix is the session id. Because both files come out of one OBS
session (Source Record), their timelines share an origin and no sync correction
is needed. A session recorded without Source Record needs a clap marker at the
top and a per-session offset in the manifest; that path exists but is the
degraded one and says so.

## The session manifest

The contract between the two machines, written by `capture` beside the media.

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

Why a manifest rather than inference:

- **Pairing becomes a lookup**, not a filename-similarity heuristic. Two files
  paired by "nearest timestamp" mispair occasionally and produce a short with
  the wrong face on the wrong gameplay, which looks like a correct file.
- **Layout becomes a fact**, not a detection. Detecting a facecam box in
  gameplay footage is unreliable and fails silently.
- **The manifest travels with the media.** A file found on the archive in six
  months is still attributable, which is the property medialoop's trailer cache
  earned the hard way.

A session with **no** manifest is still ingestible: `layout` and `audio` are
probed from the file (audio track count is reliable). A single-file source with
no declared `cam_region` is treated as `game_only` and **named as such in the
record** rather than guessed at. Refuse-and-say, never infer.

## Layouts

| Layout | Input | Handling |
|---|---|---|
| `separated` | game + cam files, mic isolated | Full quality. Independent crop and scale per panel. Game audio duckable under voice. |
| `composited` | one file, facecam baked into a corner | `cam_region` (x, y, w, h) is **declared** in the manifest, sourced from the committed OBS scene. The camera is cropped out of that region and repositioned. |
| `game_only` | one file, no camera | Gameplay vertical, no camera panel. |

Audio is an independent axis: `dual_track` or `mixed`.

### One consequence of `composited` worth designing for

Extracting the camera from a corner leaves the original camera box still visible
inside the gameplay panel: the same face twice. This is free to solve rather than
expensive, because the gameplay crop discards roughly half the frame width
anyway (see geometry below). **The crop window is chosen to exclude the declared
`cam_region`.** With the camera in a left or right corner that costs nothing. With
the camera near center the region is covered instead, and the stage says which
of the two it did.

### One consequence of `mixed` audio worth designing for

Mixed audio degrades moment detection: game transients score like speech.
That degradation is **recorded on the session**, not absorbed. A mixed-audio
session yielding two candidates must be distinguishable from a clean session
yielding two.

This is medialoop's signature failure, and it is the single most important rule
carried forward: **"could not measure well" and "genuinely quiet" must never
produce the same answer.** An unreadable file, a stream with no audio, and a
genuinely silent session all produce an empty candidate list; they are three
different facts and get three different exit codes.

## Pipeline (edit role)

### 0. Ingest and pair

Reads the NAS drop directory, pairs by manifest, and archives to the external
drive. medialoop's `stream_archive.py` is the reference implementation and its
properties are ported wholesale:

- **The container decides the work, and the work is never a re-encode.** MKV is
  remuxed to MP4 (`-c copy` plus `+faststart`); a source already in MP4 is
  passed through. Frames stay byte-identical either way and multi-track audio
  survives. Because the stage reads the container rather than assuming one,
  improving the capture-side format later removes work here with no change to
  this stage.
- **If capture moves to MP4, it must be OBS's hybrid (fragmented) MP4.** Plain
  MP4 writes its index at end of file, so a crash or power loss mid-session
  leaves an unplayable recording with nothing to recover. That is the reason MKV
  is the safe default recording container, and hybrid MP4 is the only variant
  that is both crash-safe and remux-free.
- **The boot disk is never a waypoint.** Every temp file is written on the
  external. The boot volume runs at ~3GB free; a multi-gigabyte staging file
  fills it.
- **A file still being written is never touched.** Stability is judged on size
  holding still across a re-stat plus a minimum age, never on mtime.
- **Success is the verified destination file, never ffmpeg's exit code.** ffmpeg
  exits 0 on a truncated remux; duration is read back with ffprobe.
- **The NAS source is never deleted.** NAS holds the master, external holds the
  working copy.
- Candidates sorted **smallest first**, so an interrupted run has finished the
  most sessions it could.
- **Not mounted and mounted-but-refused are different.** Unplugged is normal,
  quiet, exit 0. A mounted volume refusing a write never clears on its own and
  exits 3 on stderr.

A session whose manifest names a `cam` file that is absent is a **refusal**, not
a fallback to `game_only`: silently degrading a separated session produces a
short with no face, which is the one thing this pipeline exists to guarantee.

### 1. Normalize audio

Two-pass `loudnorm` with `linear=true` on the **mic track**, measured then
applied as one flat gain. Single-pass loudnorm is a dynamic normalizer that
pumps quiet passages up to meet loud ones and makes the result breathe.

Never in place; output beside the source, never into a directory any other stage
scans. Idempotent on a **record keyed by size+mtime**, never on an
output-file-exists proxy, or every file a human moves gets re-normalized forever
while logging success.

Video is stream-copied. An audio fix must not re-encode video.

### 2. Detect moments

Two signals, computed together, compared on real footage before either is
trusted:

- **Speech density** — words per second from the transcript of the isolated mic
  track. Expected to be the better signal for face-cam content: it measures
  Jack talking, which is what the format is.
- **Voice energy** — loudness on the mic track only. Catches genuine reactions
  and shouting that speech density flattens.

Each candidate is a **span in a JSON plan**, roughly a minute either side of the
event. Nothing is cut and no media is written: spending an encode on a moment
nobody greenlit is minutes of CPU per rejected candidate.

Overlapping padded windows are **merged**, keeping the stronger peak. With
60-second pads, two events 40 seconds apart produce windows sharing most of
their length: two full renders of one moment arriving in review as separate
cards.

The transcript produced here is the same transcript the subtitle stage uses.
Transcribing twice risks two different answers for the same audio.

### 3. Review and select

A local web page listing each session's candidates with a player, the detected
signal drawn against the timeline, and greenlight / reject / trim per candidate.

- A verdict is bound to the candidate's **span**, never its index. Indices are
  positions in a list a re-scan rewrites, so an index-keyed verdict silently
  transfers a greenlight to a different moment.
- **Unreviewed is not rejected.** A session nobody has opened must not read
  identically to one rejected outright.
- A trim may only **narrow** the reviewed window, never widen it. Widening ships
  footage nobody watched.

### 4. Render the vertical composite

1080x1920. Camera above, gameplay below.

**The split ratio and the gameplay field of view are the same decision.** Source
gameplay is 16:9, so at full width it is only 608px of the 1920px canvas. A
shorter camera panel means the gameplay panel is taller than 16:9 allows and the
source must be cropped horizontally, discarding field of view.

Three presets, to be compared on the test session:

| Preset | Camera | Gameplay | Gameplay width kept |
|---|---|---|---|
| `wide-game` | 1080x1312 (portrait crop of camera) | 1080x608, uncropped | **100%** |
| `balanced` | 1080x672 | 1080x1248 | ~49% |
| `game-forward` | 1080x480 | 1080x1440 | ~42% |

`wide-game` is worth taking seriously rather than treating as the odd one out:
it keeps the entire gameplay frame, including minimap and callouts, and gives
the face a large portrait box. For a shooter that may simply be correct.

Layout is a **per-clip parameter**, not a constant, and the renderer can emit
one moment in all three presets side by side for comparison.

Render properties:

- **One ffmpeg pass**, filter graph, no intermediate files. AAC encodes in
  1024-sample frames, so an intermediate's audio outlives its video by up to
  21.3ms and the surplus becomes a visible gap at every join.
- Seeks are **accurate, not fast**: `-ss` after `-i`, video re-encoded. A stream
  copy snaps to the nearest keyframe, up to seconds away on a game capture, so a
  frame-precise trim lands somewhere else in a file that looks correct.
- Game audio is **ducked** under voice using the isolated tracks. Not possible
  from a pre-mixed source, which is most of why two tracks matter.

### 5. Subtitles, and correcting them

Subtitles are burned last, after every other visual element, or a later filter
paints over the text.

**Captioning is not idempotent.** A second pass burns a second copy over the
first. So a correction means rebuilding from the uncaptioned render, never
re-burning a finished file. This rule is inherited and non-negotiable.

**One transcript per clip**, keyed on the clip stem, shared by every render of
it. Per-render transcription gives the same audio three chances to mishear the
same word.

The correction surface is a local browser page: one row per cue, timing as a
clickable label that seeks the player, words as an editable field. Save rewrites
the transcript and rebuilds. Timings are shown but not editable; the words are
what is wrong, and letting both move at once makes a bad save unreasonable to
diagnose.

Edited subtitles carry cue timings but no per-word timings, so the karaoke-style
active-word highlight redistributes each cue's duration across its words in
proportion to their length. Without this a corrected clip looks *worse* than an
uncorrected one, which would make nobody use the feature.

This stage runs **last**, after selection, because most candidates never become
shorts and transcription time spent on a rejected clip is wasted.

### 6. Publish

YouTube, private, one uploader. Ported from medialoop with its invariants:

- A title is **never invented**. A missing title is a refusal, not the filename.
  A plausible machine-generated placeholder reached a live playlist once.
- Nothing publishes without an explicit human action.
- The publish log is append-only, one file per video, and is committed.
- Never a second upload of the same source: the ledger is consulted before the
  upload, keyed on size+mtime.

## Invariants

Carried from medialoop because each one was learned by something failing quietly.

1. **Could-not-measure is never reported as a clean zero.** Distinct exit codes,
   distinct records, distinct messages.
2. **A refusal is loud.** Exit 3 for "the resource is there and refused", exit 0
   for "not present, normal, self-clearing". Never a plausible success.
3. **Quality is never opt-in.** Every step that improves output is on by
   default; the flag turns it off.
4. **Never in place.** No stage overwrites its input. Source media is never
   deleted by anything.
5. **Idempotent on the record, not the file.** Keyed on size+mtime, never on
   output-exists.
6. **A dry run says `dry-run:`, never `done:`.** A hand dry-run once cleared a
   real stall alert for two days.
7. **The boot disk is never a waypoint.**
8. **Editorial stays human.** Clip choice, running order, titles, thumbnails.
9. **Every spawned child gets `PYTHONIOENCODING=utf-8`.** A piped child on
   Windows dies on a non-ASCII character in a print statement, reported as an
   unrelated codec traceback.
10. **ffmpeg is resolved per platform**, never hardcoded.

## Build order

Each phase is runnable and measurable by hand before the next depends on it, and
nothing is wired into a scheduler until it has been watched working.

1. **Capture contract.** OBS profile committed, setup script, filename
   convention, manifest writer, shipper. Ends with a real test session on the
   NAS, correctly paired and manifested.
2. **Ingest.** Pair, remux, archive, verify. Ends with that session on the
   external drive as playable MP4s.
3. **Detect.** Both signals computed on that session and compared against what
   Jack actually thinks the good moments were. This is where the detector is
   chosen, on evidence.
4. **Render.** All three geometry presets on one greenlit moment, both
   `separated` and `composited` paths. Jack picks.
5. **Review page.** Candidate greenlight and trim.
6. **Subtitles.** Burn, plus the correction page.
7. **Publish.** Ported uploader and thumbnail generator.

## Open questions

- Which detection signal wins is deliberately unresolved; phase 3 answers it
  with measurement rather than this document answering it with reasoning.
- The `cam_region` for the composited backlog has to be read off the OBS scene
  that produced it. If that scene no longer exists, the region is measured once
  by hand from a frame and recorded.
- Thumbnails: medialoop's generator is Shorts-aware and enforces a
  never-touch list. Ported as-is in phase 7 unless the style brief changes.
