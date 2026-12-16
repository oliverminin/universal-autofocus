# Handover: running the autofocus project from Claude Code on two machines

Written 2026-12-16 from the claude.ai project "AutoFocus Microscope". Read CLAUDE.md first (facts about the rig
and how I like to work). This file is about moving the work and keeping both machines and both repos in sync.
Things I could not check are marked UNVERIFIED. Verify before relying on them.

## 1. Target setup

The machine-learning work (DeepFocus-style and CNN) is deliberately NOT part of this repo. It has its own handover,
ML_HANDOVER.md, and its own folder and repo (`autofocus-ml`, proposed). This repo is only the universal autofocus,
the rig code and the docs for them.

```
        laptop (edit, simulate, plan)                 mrl-dvh-16 (the rig: camera, claw, XY stage)
        Claude Code  <--- git --->  github.com/oliverminin/universal-autofocus  <--- git ---> Claude Code
                                   \                                                         /
                                    +----> github.com/wanglabq/universal-autofocus (lab copy)
```

- One working folder per machine, one git history.
- `origin` = oliverminin/universal-autofocus (mine, pulled from). `lab` = wanglabq/universal-autofocus (pushed to).
- Only mrl-dvh-16 runs hardware. The laptop can run the simulator (`python universal_autofocus_v1.py demo`).
- What stays per machine and never goes through git: calibration JSONs, `camera_config.ini`, recorded stacks,
  run CSVs, scan databases, Canon/stage DLLs (see .gitignore).

## 2. State on 2026-12-16

- oliverminin/universal-autofocus `main`: the single file `universal_autofocus_v1.py`, README, .gitignore,
  CLAUDE.md, this file.
- wanglabq/universal-autofocus: private. Could not be read from claude.ai, so its contents are UNVERIFIED and it
  is probably behind. Expect to reconcile it (step 3.6).
- oliverminin/AutoFocus: separate, shared with Nicholas, `main` last updated 2026-04-24. Not part of this plan.
- The complete current code exists only on mrl-dvh-16 in `Desktop\autoscan-claw`. It has not been backed up or
  put in git yet. Nothing here has been done on mrl-dvh-16.
- Older notes, plans and lab logs live in the claude.ai project "AutoFocus Microscope" under `claude/`
  (package map, v5 notes, ML_PLAN, lab logs, deepfocus code). They are not in git yet.

## 3. Moving to git, in order (on mrl-dvh-16, one step at a time)

1. Back up: `xcopy "C:\Users\WangLabAdmin\Desktop\autoscan-claw" "C:\Users\WangLabAdmin\Desktop\autoscan-claw-backup" /E /I`
2. Check what is there. `dir` the folder. Find out which autofocus file `autofocus_gui.py` imports (v1 or v2) and
   whether `af_deepfocus` is a subfolder or flat. Do not guess.
3. Connect the folder to the repo without losing local files:
   ```
   cd C:\Users\WangLabAdmin\Desktop\autoscan-claw
   git init
   git remote add origin https://github.com/oliverminin/universal-autofocus.git
   git fetch origin
   git checkout -b main
   git reset origin/main
   ```
   `git reset` (mixed, no `--hard`) keeps every local file and only points history at the remote. Then `git status`.
4. Look at `git status` together before committing. Add the code, firmware, docs. Make sure no `*_calibration.json`,
   `camera_config.ini`, `stacks/`, `*.db`, `*.dll` show up as to-be-committed.
5. Commit, `git push origin main`.
6. Add the lab repo and compare before pushing: `git remote add lab https://github.com/wanglabq/universal-autofocus.git`,
   `git fetch lab`, `git log --oneline lab/main`. If lab has commits origin lacks, merge them first.
   Then `git push lab main`.
7. Shortcut for both: `git config alias.pushall "!git push origin main && git push lab main"`, then `git pushall`.

## 4. Daily routine

- Start of any session on either machine: `git pull origin main`.
- End of session: commit, `git pushall`.
- If a pull complains about local changes, stop and ask Claude Code to explain. Do not use `--force` or
  `reset --hard`.
- Edit the same file on both machines only after pushing from the first.
- A lab push can be rejected if someone else changed the lab repo. Then `git fetch lab`, merge, push again.

## 5. Setting up each machine

- Claude Code: the Claude desktop app has a Code tab that includes it (sign in, Code tab, choose the folder).
  Or the command line on Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`. Git for Windows is
  optional but gives Claude Code a bash shell.
- Laptop: `git clone https://github.com/oliverminin/universal-autofocus.git`, then `pip install -r requirements.txt`
  (if present). Laptop OS UNVERIFIED. No camera or claw, so only simulation and edits.
- GitHub login on mrl-dvh-16 is a shared lab Windows account (WangLabAdmin). Do not leave my personal GitHub
  signed in there. Sign in only to push and sign out after, or push from the laptop instead. Do not store tokens
  in files in the folder.
- Python on the lab PC: 3.14 (from .pyc names). `motor.py` needs a separate 32-bit Python (see old README).

## 6. Rules for Claude Code in this repo

- Never move the claw or the XY stage without asking me and without me present at the rig.
- Never present simulator numbers as hardware numbers.
- Don't commit calibration files, camera config, run data, DLLs or anything with machine paths.
- Don't run `git push --force`, `git reset --hard` or delete files outside this repo.
- One step at a time at the hardware, with exact Command Prompt commands (Windows).

## 7. Decisions still open

- Does the lab repo get CLAUDE.md and this file, or only the code? Both contain the lab PC name and account.
- Make oliverminin/universal-autofocus private? It is public now.
- Canon's EDSDK.dll and the stage's MCC6DLL.dll are vendor files. They are ignored in git here. Check the lab's
  license before ever committing them to a public repo. The lab already keeps its own copy in AutoFocus.
- Should the older notes in the claude.ai project be exported into `docs/`? Recommended.
- Which repo is the source of truth if they ever disagree? Proposed: mine (`origin`).
- Folder layout: currently flat, as on the lab PC. Reorganizing (src/, docs/, tools/) can wait until after
  the first push so nothing breaks the lab's paths.

## 8. First prompt for Claude Code on mrl-dvh-16

```
Read CLAUDE.md and HANDOVER.md. Don't edit or run anything yet. Look at this
folder and tell me: which autofocus file autofocus_gui.py imports, whether git
is set up here, which files in this folder are not yet in the repo, and which
of them must not be committed. Then propose the next step from HANDOVER.md
section 3.
```
