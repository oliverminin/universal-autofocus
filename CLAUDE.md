# AutoFocus Microscope (Pengjie Wang Lab, UIUC)

Autofocus for finding 2D material flakes: a stepper-motor "claw" turns the microscope's fine-focus knob
while a Canon camera's live view is scored for sharpness. Written up from the claude.ai project on 2026-12-10.
Check the code before trusting any detail here.
Setup, git sync with both repos and the first-session steps are in HANDOVER.md.

## How to work with me
- I'm Oliver. Plain, structured text. One step at a time when we're at the hardware.
- Give exact copy-paste Command Prompt commands with real folder paths (Windows).
- Remember rig details instead of re-asking.
- Never present simulator results as hardware results. Never invent or smooth data.
- Ask before running anything that moves the claw or the XY stage.
- Lab rule since 2026-10-21: any NEW GUI is an HTML/web interface. Existing Tkinter GUIs can stay.

## People
Pengjie Wang (PI). Lily (main grad student, reviews my work). Chris and Nicholas (autofocus group chat).

## Rig
- Camera: Canon EOS R100, through `CanonControl.py` (EDSDK, HTTP on 127.0.0.1:5556: /score, /scores,
  /gray_frame, /shoot).
- Claw: belt drive on the fine-focus knob (NOT the camera lens; the old README is wrong on this).
  M5Stack Atom Lite + DRV8825, COM4, 115200 baud. Commands `:MOTOR:MOVE n`, `:MOTOR:DELAY us`,
  `:MOTOR:EN 0|1`, `*IDN?`. Firmware: `stepper_autofocus_firmware.ino`.
- XY stage: `motor.py` (32-bit Python + MCC6DLL.dll) also names COM4. Check Device Manager if both are used.
- Lab PC: `mrl-dvh-16`, the machine connected to the rig. Account WangLabAdmin, code in `Desktop\autoscan-claw`.

## Run (lab PC, from Desktop\autoscan-claw)
```
python CanonControl.py                     (own window; leave it running)
python universal_autofocus_v1.py check     (camera + claw check)
python universal_autofocus_v1.py           (GUI with live view and scores)
python universal_autofocus_v1.py show      (learned values)
python universal_autofocus_v1.py demo      (simulator, no hardware)
```
- Turn the camera's "Auto power off" OFF. A sleeping camera freezes the score.
- Only one program can hold the camera, and only one can hold the claw's serial port.
- Don't press the GUI/CanonControl Capture button during an autofocus. Hovering it half-presses the shutter.
- A `v2` (v1 plus per-run logging, made by `make_v2.py`) was set up on 2026-11-12 and `autofocus_gui.py`
  was edited to import it. Check which one is actually in use.

## Code map
- `universal_autofocus_v1.py`: current algorithm, one file, any microscope. Needs a FocusDrive and a
  FrameSource. Score = variance of Laplacian on a log scale; zig-zag sweep, then closed-loop finish.
- `autofocus_gui.py`: control window.
- `autofocus_v5_continuous.py`: previous algorithm. `autofocus.py`: oldest, still used by `auto_scan.py`.
- `auto_scan.py`, `find_edge.py`, `scan_db.py`, `motor.py`: full XY scan.
- ML / DeepFocus-style work (`af_*`, `df_*`, `ml_*`) is kept SEPARATE from this repo, in its own folder and repo.
  See ML_HANDOVER.md. Don't add it here.

## Status (as of early December 2026)
- Universal autofocus: sharp 5/5 by eye on the real rig, about 11 s. First logged v2 run (2026-11-12):
  11.2 s, score 18.80 -> 85.90.
- DeepFocus-style (classical score, no neural net): first lab test 2026-10-25, within ~1 step from
  46-120 steps away, 12-15 steps short from 250. Recalibrate after any camera restart or lighting change.
- CNN model: tested on synthetic data only. Needs focus stacks from 6+ slides (`af_deepfocus/ML_PLAN.md`).
- Poster: was missing more runs, the rig photo (needs supervisor OK) and the results box.

## Known issues
- Badly defocused start (no flake outline visible) can fail. v5 fix is untested on hardware. Parked.
- Stored knob play has read 200 and ~370 steps against an assumed 60. Check the calibration JSON.
- Real knob travel is unmeasured (`AF_MAX_TRAVEL` in v5).

## Repo and sync
- This repo (github.com/oliverminin/universal-autofocus) is the project repo, kept in sync between
  the lab PC `mrl-dvh-16` and anywhere else I work. It started as the single-file universal autofocus
  and also exists at wanglabq/universal-autofocus.
- The lab PC is where hardware runs and where the newest code and calibration live.
  Before a lab session: `git pull`. After: commit and `git push`.
- Don't edit the same file in two places without pushing first.
- Kept out of git on purpose (see .gitignore): `*_calibration.json` (learned per rig), `camera_config.ini`
  (machine paths), recorded stacks, run data, scan databases.
- github.com/oliverminin/AutoFocus is my copy of the lab's wanglabq/autosearch, shared with Nicholas.
  Its `main` was last updated 2026-04-24 and lacks the newer autofocus work.
