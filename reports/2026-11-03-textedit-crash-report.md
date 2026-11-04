# TextEdit Crash Report: Full Breakdown

**Date of crash:** November 3, 2026 at 3:59:55 PM (Pacific)
**App:** TextEdit 1.21 (build 419), Apple's built-in text editor
**Computer:** MacBook Pro (Mac17,2), Apple M5 chip, 16 GB memory
**macOS:** macOS 27.2 (build 26B123)
**Incident ID:** 4A23B833-FBD9-461F-AA9D-1C6E37F1D023

---

## The Short Version

TextEdit did not actually "crash" in the normal sense. macOS **blocked it from opening** the instant it started.

It was launched from **Terminal** in a way that macOS does not allow for its built-in system apps, so the security system shut it down before TextEdit ran a single line of its own code. This is a **launch rule issue, not a broken app, not a damaged file, and not a virus.** Your Mac and TextEdit are both healthy.

**The fix:** open TextEdit the normal way (Dock, Launchpad, Spotlight, Finder) or, from Terminal, use the `open` command instead of running the app's file directly:

```bash
open -a TextEdit
```

---

## What the Report Is Telling Us

| Report line | What it means in plain English |
| --- | --- |
| `Exception Type: EXC_CRASH (SIGKILL (Code Signature Invalid))` | macOS force-quit the app for a security reason. "Code Signature Invalid" is the general category, not proof the app is damaged. |
| `Termination Reason: Namespace CODESIGNING, Code 4, Launch Constraint Violation` | **This is the real reason.** macOS has rules about *who* is allowed to start each built-in app and *how*. Those rules were broken, so the app was stopped. |
| `Responsible Process: Terminal` and `Coalition: com.apple.Terminal` | TextEdit was started from the Terminal app, not by clicking it. |
| `Parent Process: Exited process [5466]` | Whatever command or script launched TextEdit quit right away, leaving TextEdit with no proper "parent." That is a classic sign it was started directly by a command or script. |
| `Launch Time 15:59:55.0678` vs `Date/Time 15:59:55.1178` | It was shut down about **one twentieth of a second** after launch. It never got a chance to open a window. |
| `Thread 0 Crashed:` (empty) and all registers at `0x0` | No TextEdit code ran at all. It was stopped while macOS was still loading it. |
| `System Integrity Protection: enabled` and `roots_installed: 0` | Your Mac's core security is ON and no system files have been swapped or modified. Good news. |
| `developerMode: 1` | Developer Mode is turned on, which is normal if you use developer or AI tools in Terminal. It is not the cause. |
| `Error Formulating Crash Report: dyld_process_snapshot_get_shared_cache failed` | The app died so early that macOS could not even finish writing a detailed report. It is a side effect, not a separate problem. |

---

## Why This Happens

Starting around macOS Ventura, Apple added **Launch Constraints** to its built-in apps (TextEdit, Notes, Calculator, and friends). Each app comes with rules that say things like "only launch me through the normal system launcher."

When something in Terminal runs the app's inner program file directly, for example:

```text
/System/Applications/TextEdit.app/Contents/MacOS/TextEdit
```

macOS sees that the app is being started the "wrong" way, treats it as a possible security risk, and kills it immediately. Since the command that started it had already exited, there was nothing left to report back to, which matches exactly what this report shows.

**Common things that trigger this:**

1. Typing or pasting the full path to TextEdit's inner program file in Terminal.
2. A script, shortcut, or automation that launches TextEdit that way and then quits.
3. An AI assistant or developer tool running in Terminal (like a desktop automation tool) that tried to open a file in TextEdit by calling the program file directly.
4. Launching it with extra settings attached, such as `sudo` or special `DYLD_` environment variables.

---

## How to Fix It

### Step 1: Open TextEdit the normal way

Click it in the Dock, Launchpad, or search "TextEdit" in Spotlight (Command + Space). If it opens fine, you are all set. Nothing is broken.

### Step 2: If you want to open it from Terminal, use `open`

Open TextEdit by itself:

```bash
open -a TextEdit
```

Open a specific file in TextEdit:

```bash
open -e ~/Desktop/notes.txt
```

The `open` command hands the request to macOS so the app launches the approved way.

### Step 3: Fix the script or tool that caused it

If this came from a script, shortcut, or AI or automation tool, find the line that runs `.../TextEdit.app/Contents/MacOS/TextEdit` and replace it with `open -a TextEdit` (or `open -e "<file>"`).

### Step 4 (only if it keeps happening): Quick health check

These steps are just for peace of mind. Based on this report, they should not be needed.

1. Restart your Mac.
2. Confirm TextEdit's signature is valid (it should print nothing or say "valid on disk"):

   ```bash
   codesign --verify --deep --strict --verbose=2 /System/Applications/TextEdit.app
   ```

3. Check for macOS updates in **System Settings > General > Software Update**.

---

## Bottom Line

| Question | Answer |
| --- | --- |
| Is my Mac damaged? | No. System security is on and nothing has been modified. |
| Is TextEdit broken? | No. It was blocked, not broken. |
| Did I lose any work? | No. TextEdit never opened, so no document was involved. |
| Is this a virus or hack? | No. This is macOS security doing its job correctly. |
| What do I do? | Launch TextEdit normally, or use `open -a TextEdit` in Terminal. |

---

## Technical Appendix

For anyone who wants the deep details:

- **Process:** TextEdit [PID 5471], ARM-64 native, not translated (no Rosetta)
- **Parent PID:** 5466 (exited before the crash was recorded)
- **Responsible PID:** 5463 (Terminal)
- **Termination:** namespace `CODESIGNING`, code `4`, flags `66`, indicator "Launch Constraint Violation"
- **Code signing:** ID `com.apple.TextEdit`, validation category `1` (platform binary), Code Signing Monitor `2`
- **Lifetime:** `procStartAbsTime` 358692700699 to `procExitAbsTime` 358692724565, about 1 millisecond of runtime, all spent inside the system loader (`dyld`)
- **Loaded images at death:** only TextEdit's main binary (not yet named) and `/usr/lib/dyld`; no app frameworks loaded
- **External modification:** zero `task_for_pid`, `thread_create`, or `thread_set_state` calls, so no other process tampered with TextEdit
- **System uptime:** about 3 hours 53 minutes; last wake about 65 minutes before the crash
- **Power:** plugged in and charging (not a power or battery issue)
