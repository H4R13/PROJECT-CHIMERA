# CLAUDE.md — PROJECT CHIMERA

Working notes for Claude. Read this, then BLUEPRINT.md and HARDWARE.md, before
discussing or building anything.

## What this is

The owner's long-term personal project: a child-like brain made of simulated spiking
neurons — a fruit-fly + mouse-cortex chimera organized like human brain regions — that
learns like a kid from seeing, hearing, feeding, reward, pain and failure, and learns to
speak by itself from daily talking. Designed on 2026-11-21 in a long conversation that
started from "can a robot like M3GAN be built?"

**Status:** design stage. No hardware bought, no code written, no software installed.
Research collection and a three-model debate are in progress (started 2026-11-21).

**Location:** `Y:\PROJECT CHIMERA` is the main folder — everything for the project goes
here. (Moved from the Desktop on 2026-11-21 because the laptop's C: drive is nearly full.)

## Folder layout

| Folder | What goes there |
|---|---|
| `research-papers/` | Research papers (open-access PDFs) |
| `internet-findings/` | Notes on tools, datasets, hardware, courses, projects found online |
| `growth-ideas/` | Ideas and inspiration for what the mind still needs in order to grow |
| `debate/` | Records of the model debates that sort everything |

Each of the first three has `_inbox/` (new, unsorted), `recommended/` and `relevant/`.

**Owner's triage rule — applies to every paper, finding, idea or inspiration, now and in
future:** new material lands in `_inbox/`, a debate between three Claude models (Opus, Sonnet,
Fable; the owner asked for Opus 4.8/4.7/4.6, which aren't selectable) sorts each item into
`recommended/` or `relevant/`, and whatever isn't needed is deleted. The debate record in
`debate/` keeps the links of deleted items. `_inbox/` is never committed to git.

## Source of truth

- `BLUEPRINT.md` — the design. Update it when a design decision changes, and add a row to
  its decision log (§18) with the date.
- `HARDWARE.md` — machines, builds, prices. Prices go stale fast (memory shortage, 2026):
  re-check before quoting them as current.
- `README.md` — short overview and next steps; keep the status line current.

## Design rules the owner set (don't drift from these)

1. **No language model anywhere in the brain** — not as a mouth, not as ears. Eyes, ears and
   mouth are dumb sensors/speaker; all understanding is learned inside the brain. (An LLM
   "mouth" was proposed once and the owner rejected it.)
2. **Hands off the mind:** never edit its connections; the owner only monitors through a
   one-way link. Body repairs (code bugs, hardware) are allowed.
3. **Isolated machine:** no internet / Wi-Fi / Bluetooth; its own mind SSD; growth by
   adding neurons/connections plus pruning.
4. **Move, don't copy** the mind between machines.
5. Keep the safety pieces Claude recommended and the owner accepted: emergency power switch,
   capped drives and pain, balancers + watchdog, hard limits outside the brain if it ever
   controls real things.

## How to work with the owner

- Explain in plain, simple language; the owner is learning, not a neuroscientist. Short
  sections, tables, concrete examples.
- Be honest about what will and won't work — the owner builds on the answers.
- When something needs doing on their machines, do it directly rather than giving steps
  (UAC prompts are fine).

## Machine facts

- **Laptop** (Lenovo 20VE): i7-1165G7, 7.8 GB RAM, MX450 2 GB. **C: is almost full
  (~3.5 GB free)** — the project lives on **Y:** (~74 GB free); put environments, datasets and
  brain files there (or on the future mind SSD), never on C:. Role: monitoring screen; can
  run a fly-sized starter.
- **Office PC:** 14th-gen i7 (~20 cores), 16 GB RAM, RTX 5050 8 GB, no camera/mic/speaker.
  Used for gaming/streaming. Can host ~250,000 neurons.
- **Dedicated build:** not bought yet — Starter (used RTX 3060 12 GB) or Best value
  (RTX 5060 Ti 16 GB), see HARDWARE.md.

## Dev environment (planned, not set up)

- Python with a spiking simulator: Brian2 / Brian2CUDA or GeNN (NVIDIA GPU); NEST and
  Nengo as alternatives.
- Data: FlyWire fly connectome; MICrONS and the Allen Institute mouse V1 model for the
  cortex recipe.
- Dedicated machine OS: Ubuntu Linux.
- On the laptop, create any virtual environment on Y: because C: is nearly full.

## Open next steps

See BLUEPRINT.md §17: pick a build, decide where eyes/ears live, neuron counts per module,
first teaching game, fly-sized starter brain, software environment.
