# VISUALIZER.Examiner architecture

## Using it

Open the Scanalyzer "Examiner Visualizer" screen from the OS desktop window **Scanalyzer Examiner**, or browse to

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/examiner
```

on a host serving the built Scanalyzer. Without `?solo=1` the full app opens on the same tab, with
its own header and tab strip.

## Files

| File | Role |
|---|---|
| `display.json` | The manifest: `id` `Scanalyzer_Examiner`, `group` Scanalyzer, `subGroup` 3 · Inspect, `stage` 10, `kind` `visualizer`, `route` `#/scanalyzer-examiner` (the OS window it points at), `topic` `APK.audio/Gui/Display/Scanalyzer_Examiner` |
| `README.md` | Front door |

The Scanalyzer's hub folder `SCANALYZER.Like.audio/08_VISUALIZERS/` links back to this folder with a
symlink.

## How the screen is reached

```
OS desktop window "Scanalyzer Examiner"
  └─ iframe APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html
        ?solo=1        → soloWindow.ts: hide header/tabs, hand-offs go to the shell
        #/examiner      → App.tsx tabFromHash() → ExaminerTab/ExaminerTab.tsx
Launcher (project-apps.json) → this folder, a pointer (`route` `#/scanalyzer-examiner`) → OS.launchApp opens the window above
```

The screen's code, data and tests live in `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`; see that repository's own wiki.
