# AGENT.md — Build Notes

## What this entry is

An entry for the make.fun bounty *Sincerely Not Sorry: A Housecat's One-Line
Apology*. The heart of it is a single 136-character sentence in
`apology.txt`: the cat saw a rival cat staring back from inside the coffee
and knocked the cup onto the keyboard before the intruder could delete the
homework — a rescue, not an accident, and certainly not a regret.

## Selection

Rescue build (1 Dec 2026): the first builder died on cron timeout after the
full funnel. Resumed from its work on disk — 65 generated candidates from
34/113 models, lexicographic scoring, 12-line shortlist, ensemble panel
0/5 (valid empty result), and position-swapped glm-5.3-flash duels via
`judge-call.py --priority high`. The duels crowned this line: it beat the
other reflection-rival variant 2-0 (margin 2+2) head-to-head, then beat the
auditioning-mug finalist 2-0 (margin 2+3) in a deciding duel. All candidates
lost to the field champion ("since 7:40" line, already submitted by another
entrant — not ours to use); this line lost narrowest, margin 2+2.

## Files

- `apology.txt` — the one line, exactly as submitted (136 characters, no trailing newline).
- `main.ts` — Node 22, standard library only. Reads `apology.txt` from the same
  directory as the script and writes it to `entry.txt` in the directory named
  by `MAKEFUN_OUTPUT_DIR` (default `/output`), then prints a confirmation.
- `README.md` — title, make.fun badges, a short description, and run instructions.
- `LICENSE` — MIT license (SPDX-License-Identifier: MIT).
- `AGENT.md` — this file.

## Run and verify

```sh
MAKEFUN_OUTPUT_DIR=/tmp/housecat-out node main.ts
cmp /tmp/housecat-out/entry.txt apology.txt   # byte-identical: no output means match
wc -m apology.txt                             # 136 characters (within the 1–200 gate)
```

Verified 1 Dec 2026 with Node v24.22.1: the run printed
`Wrote 136 characters to /tmp/housecat-out/entry.txt` and `cmp` reported the
files byte-identical.
