# Examiner manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The Examiner window shows one sample at a time. It shows the waveform, the meters and the transport. A side panel holds the Analyzer viewer for the library.

This repository holds no program. It marks the place of the **Examiner** tile. The screen is part of SCANALYZER.

## Before you start

- The operating system shell must run.
- SCANALYZER must have a sample collection.

## Start the window

1. Open the operating system shell.
2. Open the Launch Pad.
3. Press the **Examiner** tile.

## The screen

![The screen that the Examiner tile opens, with no data](../%F0%9F%93%B8Shots/examiner-screen.png)

The picture shows the window with no samples and no host data. The bottom row is the Scanalyzer footer.

## Operate the window

1. Scan or load a sample collection in Scanalyzer.
2. Open the **Examiner** tile.
3. Click a sample in the table.
4. Press **Play** to hear it.
5. Use **Go Back** and **Go Forward** to step through samples.
6. Press **Extract** to cut a part of the sample.

The window has its own audio element. It plays even when other Scanalyzer windows do not.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| "The data sent has no records." | No samples are loaded or selected | Scan a folder, or widen the scope |
| The tile is missing | The Launch Pad snapshot is old | Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py` |
| The window shows no viewer | The viewer files are not served | Check VISUALIZER.Like.audio `dist/` |

## Limits

- The window shows only the samples that SCANALYZER sends to it.
- To change the tile, edit the display file of the operating system, not this repository.
