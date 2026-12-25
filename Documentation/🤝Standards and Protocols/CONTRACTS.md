# VISUALIZER.Examiner contracts

This repository has no code. The contracts below are kept elsewhere and name this folder.

## Launcher contract

`PODS/POD.THIN/OS/Scanalyzer Examiner/display.json` says `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.Examiner"`. `launcher_mirrors()` and `walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235`, `:270`) then take the display's name, icon, description, group and stage as this folder's manifest.

## Window

| Item | Value |
| --- | --- |
| Display id | `Scanalyzer_Examiner` |
| Topic | `APK.audio/Gui/Display/Scanalyzer_Examiner` |
| Route | `#/scanalyzer-examiner` |
| Group | Data Process / 3 · Inspect, stage 10 |
| App | `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/examiner` |

## Viewer contract

The window frames VISUALIZER.Like.audio `analyzer.html` over `viz.like.audio/host@1` (`SCANALYZER.Like.audio/Web_Front/src/components/ExaminerTab/ExaminerTab.tsx:947`). See that repository's CONTRACTS.

The library panel is `VizFrame page="analyzer"` with the library records and schema (`ExaminerTab.tsx:947`).
