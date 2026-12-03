# Crash Scout release notes

## 1.2.0 - December 3, 2026
- **Event Watch** (new tab): a live Event Viewer in plain English. Follows the Windows System, Application and thermal event logs while Crash Scout is open and explains each new record within seconds, with the full technical details (log, source, event ID, level, message, data fields) alongside.
- Each entry carries the PC's readings at that moment: graphics temperature, load and fan, processor temperature and speed, fans.
- New alerts for things Windows never logs: fans stuck at high speed while the part is cool, graphics card or processor running hot, processor throttling, and Explorer or the Desktop Window Manager restarting.
- Links side effects to their cause: Explorer restarting, or the graphics fan sticking at full speed, right after a graphics driver reset is shown as one problem.
- Plain-English summary with what to try, alert bar with optional beep, Copy details, Clear List, Send Test Event, and Save Watch Report (HTML).
- Fan speeds: graphics fan on the Record tab, plus processor and case fans when LibreHardwareMonitor is running.
- Every new option is on the Settings page and takes effect immediately.

## 1.1.1 - November 13, 2026
- Release notes are now inside the program (Help tab, Release Notes button).
- New Help buttons: Watch the Video (the narrated explainer on dialsoft.com) and dialsoft.com.

## 1.1.0 - November 12, 2026
- **Record Now**: one click records the screen along with the readings, saved picture by picture so it survives the crash. Step through what was on screen in the final seconds.
- **Restarts that were asked for**: names the program that told Windows to restart - an updater, installer, remote tool or script.
- **Network share crashes**: shows the drivers on the crash stack, flags mup.sys, and names the outside drivers next to it.
- The System tab lists the file-system filter drivers (the same list as fltmc), with non-Windows ones marked.
- New reading: network share traffic.

## 1.0.0 - November 11, 2026
- First release: diagnosis of blue screens, sudden restarts and freezes; flight recorder; stress test; event timeline; automatic updates.
