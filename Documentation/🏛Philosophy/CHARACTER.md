# VISUALIZER.Examiner character

**What it cares about:** one description of each window. This folder is deliberately empty of code.

## Voice

The README says plainly what the folder is: "Softapp launcher place — this README and its wiki, no manifest and no code."

From the host code for this window: "EXAMINER — one sample at a time, with its waveform, its meters and its transport." (OS display description).

## Odd choices

- A repository that exists so that a tile has a home.
- The tile is generated from a display file in the operating system, not from this folder.

## Scars

This folder once had its own `display.json`, a copy of the operating system display. The two drifted, so the copy was removed (commit `b14551c` holds it). The category counts of the old 2D tab now live in the Analyzer panel of this window (ROAD-3571).
