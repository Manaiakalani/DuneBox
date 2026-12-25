# AGENTS.md

## What this is

DuneBox: a Windows C++ / OpenFrameworks AR sandbox — Kinect depth camera + projector over a box of sand, with a GPU shallow-water solver. Derived from Magic-Sand and SARndbox. **Windows (MSVC) is the only supported platform.**

## Build (from source)

This repo ships **no IDE project files**. You generate them:

1. Install OpenFrameworks 0.12.0 (VS release).
2. Clone this repo into `openFrameworks/apps/myApps/Magic-Sand` — **keep the folder name `Magic-Sand`** so the binary is `Magic-Sand.exe`.
3. Install community addons into `openFrameworks/addons/`: `ofxCv`, `ofxParagraph`, `ofxModal`, and the thomwolf fork of `ofxDatGui` (see `addons.make`; `ofxKinect`, `ofxOpenCv`, `ofxXmlSettings` ship with OF).
4. Run OpenFrameworks' projectGenerator to import the folder, then build the generated `Magic-Sand.sln` as **x64 Release**.

`.github/workflows/build.yml` is the reference for exact addon pins, build flags, and shader validation (`glslang-tools`); it builds and releases Windows artifacts (`DuneBox-windows-x64`).

## Running

- No build tools needed: double-click `run.bat` — it fast-forwards the checkout, then fetches/updates the pre-built release exe and launches it. Requires the VC++ x64 redistributable (`0xC0000135` / `STATUS_DLL_NOT_FOUND` on launch means it's missing).
- `Install Desktop Shortcut.cmd` adds a desktop icon (safe to re-run).
- Works without a Kinect (procedural test-terrain fallback). Press `w` to toggle water.

## Pitfalls

- **Git LFS**: reference map imagery under `bin/data/` is stored with Git LFS — run `git lfs install` before cloning, or you get pointer stubs.
- The Kinect v2 SDK lives in `third_party/` (`KinectSDK-v2.0_1409`).
- Can run alongside the Python `DuneBox-sandcam` app, but only one process may open a Kinect v2; sandcam's "Share this sensor with DuneBox" bridge is the supported path (see `run.bat` notes).
- Don't add generated VS/sln files to the repo; CI regenerates them via projectGenerator.
