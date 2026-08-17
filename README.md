# clipdeck

Face-cam Shorts pipeline across two machines. Every clip has Jack's face in it,
from a real camera: camera above, gameplay below, corrected subtitles.

Supersedes medialoop, which is frozen. Pieces of it are ported deliberately
rather than inherited.

## Status

Design only. Nothing is implemented yet.

- [`docs/superpowers/specs/2026-08-17-clipdeck-design.md`](docs/superpowers/specs/2026-08-17-clipdeck-design.md)
  — the full design: roles, layouts, pipeline stages, invariants, build order.
- [`docs/CAPTURE-CONTRACT.md`](docs/CAPTURE-CONTRACT.md) — what the Windows game
  machine must produce and where its sync scripts live. Read this before writing
  anything under `capture/`.

## Two roles, one repo

| Role | Machine | Job |
|---|---|---|
| `capture` | Windows game machine | Record with OBS. Ship recordings to the NAS. |
| `edit` | Mac | Ingest, detect moments, review, render, subtitle, publish. |

`config/role.json` (per-machine, gitignored) names the role. Deployment on
either machine is `git pull` plus setup.

## Layout

```
capture/    capture-machine code: OBS config, shipper, manifest writer, setup
edit/       edit-machine code: ingest, detect, review, render, subtitle, publish
config/     committed defaults; per-machine files are gitignored
docs/       design and contracts
```

## Rules that are not up for rediscovery

Each was learned by something failing quietly. Full list in the design doc.

1. Could-not-measure is never reported as a clean zero.
2. A refusal is loud: exit 3 for "present and refused", exit 0 for "absent, normal".
3. Quality is never opt-in; the flag turns it off.
4. Nothing works in place. Source media is never deleted.
5. Idempotent on a size+mtime record, never on output-exists.
6. A dry run logs `dry-run:`, never `done:`.
7. The boot disk is never a waypoint for media.
8. Editorial stays human: clip choice, running order, titles, thumbnails.
