# Crash Scout

**Find out why a Windows PC crashes, blue screens or restarts while a program is running.**

Crash Scout is a single portable program from Dialsoft LLC. Nothing is installed.

## Download

**[Download CrashScout.exe (version 1.2.1)](https://github.com/Dialsoft/crashscout-releases/raw/main/v1.2.1/CrashScout.exe)**

1. Save the file anywhere (a USB stick is fine) and run it.
2. Answer **Yes** to the Windows administrator prompt (needed to read blue screen dump files).
3. Press **Run Diagnosis**.

Windows SmartScreen may warn about a new program: choose **More info > Run anyway**.

## What it does

- **Event Watch**: a live Event Viewer in plain English - graphics driver resets, Explorer crashes, heat, throttling, stuck fans and hardware errors explained the moment they happen, with the technical details and the PC's readings at that instant
- Reads every blue screen (bugcheck) stop code and explains it in plain English
- Tells blue screens apart from sudden power-loss restarts and freezes
- Ranks the likely causes - graphics, processor, memory, power, heat, storage, drivers - with steps to try
- Record Now: records the screen and the readings so you can see what was showing just before a crash
- Names the program behind restarts that were requested rather than crashes
- Network share crashes: crash stack, mup.sys and file-system filter drivers (fltmc)
- Flight recorder: saves the PC's vital signs every second so the moments before a crash survive
- Stress test: is it the program, or the PC?
- Updates itself from this page

A narrated explainer video (about two minutes) is in this repository: `CrashScout-Explainer.mp4`.

## Release notes

See [RELEASE-NOTES.md](RELEASE-NOTES.md). Newest: **1.2.1** (December 3, 2026): Event Watch loads 30 days of event log history and groups the most frequent problems.

---
SHA-256 of CrashScout.exe 1.2.1: `9ad7ae9290807753ec599087388f9de3f25bc61c720a3711a54ffc373f905ed3`

Copyright (c) Dialsoft LLC. `version.json` is the update feed read by the program.
