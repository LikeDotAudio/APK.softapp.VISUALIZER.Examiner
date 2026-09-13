# Examiner Visualizer (`VISUALIZER.Examiner`)

> **Type**: `visualizer` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/examiner`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/examiner`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `Examiner Visualizer` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Detailed single sample inspector with waveform, FFT spectrum, LUFS meters, ADSR overlay, and transport control.
- **Arrays In**: `['selected_sample_record', 'audio_pcm_waveform']`
- **Data Out**: `['starred_status', 'lufs_meter_reads']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_Examiner', 'apkos/scanalyzer/handoff']`
