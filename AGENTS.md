# AGENTS.md

## Fork context — read this first

This repository is a **personal fork** of [endynamoo/tsushimavr](https://github.com/endynamoo/tsushimavr)
(fork: [phoennx/tsushimavr](https://github.com/phoennx/tsushimavr)). The owner of this fork
plans to add and modify features, test them locally on their own PC, and possibly send some
of them upstream as pull requests.

Remotes:

- `origin` → `https://github.com/phoennx/tsushimavr.git` (the fork, push here)
- `upstream` → `https://github.com/endynamoo/tsushimavr.git` (the original project, never push)

### Branching workflow (mandatory)

```
upstream/main ──┬── features/<name-a> ──┐
                ├── features/<name-b> ──┼──► all-features  (tested on the owner's PC)
                └── features/<name-c> ──┘
                         │
                         └──► (optional) PR to endynamoo/tsushimavr:main
```

1. **One branch per change, under `features/`.** Every modification, however small, gets its
   own branch named `features/<short-kebab-name>` (e.g. `features/left-hand-mode`,
   `features/fix-bow-haptics`). Never commit feature work directly to `main` or
   `all-features`.
2. **Start feature branches from `upstream/main`** so each one stays clean and can become an
   upstream PR without unrelated commits (this file included):
   ```bash
   git fetch upstream
   git switch -c features/<name> upstream/main
   ```
3. **Merge every feature into `all-features`.** `all-features` is the integration branch that
   groups all features together; it is the branch the owner builds and tests on their PC.
   ```bash
   git switch all-features
   git merge --no-ff features/<name>
   git push origin all-features
   ```
   If `all-features` does not exist yet, create it from the fork's `main`:
   `git switch -c all-features origin/main && git push -u origin all-features`.
4. **Resolve conflicts in `all-features`, not in the feature branch**, unless the conflict
   reveals a real bug in the feature. Feature branches must stay independent of each other.
5. **Pull requests to upstream** are opened from a single `features/<name>` branch to
   `endynamoo/tsushimavr:main` — never from `all-features` or `main`. Only open one when the
   owner asks for it.
6. **Fork `main`** = `upstream/main` + fork-only files such as this `AGENTS.md`. Keep it in
   sync with upstream (`git fetch upstream && git merge upstream/main`) and merge it into
   `all-features` when upstream moves.
7. Push branches to `origin` only. Never push to `upstream`, never force-push `all-features`.

## Project overview

Tsushima VR is a VR mod for *Ghost of Tsushima DIRECTOR'S CUT* (PC, single-player, offline).
It is built as an ASI plugin (`tsushimavr.asi`) loaded by Ultimate ASI Loader (`d3d12.dll`),
hooks D3D12 rendering, drives an OpenXR session for stereo/head tracking, and adds full-body
IK and motion-controller combat (sword, bow, gadgets, horse).

- Language: C++23 (MSVC), HLSL shaders, Python/PowerShell/Bash tooling
- Build: CMake 3.25+, Visual Studio 2022+ with the C++/D3D12 workload, Windows 10/11 x64
- Dependencies: OpenXR loader (fetched by CMake `FetchContent`), `externals/ViGEmClient`,
  `externals/safetyhook` (vendored)
- Pinned game build: see `docs/RE-NOTES.md` and `src/core/GameBuild.*`

Key docs: `CONTRIBUTING.md` (authoritative rules), `docs/ARCHITECTURE.md`,
`docs/CYBERPUNK-PARITY-PLAN.md` (plan), `docs/STATUS.md`, `docs/RE-NOTES.md`,
`docs/SIGNATURES.md`, `docs/RELEASE.md`, `docs/LAUNCHER-SETTINGS.md`.

## Repository layout

```
src/common/     logging, ini, small utilities (no engine knowledge)
src/loader/     ASI entry point
src/platform/   D3D12 hooks, command recording, resource tracking, page guard, crash guard
src/xr/         OpenXR head tracking, HUD layer, input mapping, ViGEm gamepad
src/game/       Ghost of Tsushima bindings: camera, proxy body/pose/input, combat, bow, horse
src/core/       game-build check, signatures, mod switches
src/render/     frame capture, pose trace, highlight/sparks/gadget mesh rendering
src/debug/      debug tools
src/launcher/   TsushimaVR.exe launcher
shaders/        HLSL compiled by the tsv_shaders target
tests/          offline self-tests (one executable each, no game needed)
tools/          dev scripts: deploy, release, RE helpers (Python), Ghidra, debug
res/            default tsushimavr.ini
docs/           design docs, RE notes, plans
```

## Setup and build

Run from the repository root (PowerShell or Git Bash):

```powershell
cmake -S . -B build -G "Visual Studio 18 2026" -A x64   # or "Visual Studio 17 2022"
cmake --build build --config Release --parallel
```

Outputs in `build/bin/`: `tsushimavr.asi`, `tsushimavr.ini`, `TsushimaVR.exe` (launcher),
the uninstaller scripts, and every `*_selftest.exe`.

## Testing

All self-tests are standalone executables; each must exit with code 0. Run them all:

```bash
for t in build/bin/*_selftest.exe; do "$t" > /dev/null || echo "FAILED: $t"; done
```

- The list required by `CONTRIBUTING.md` / `tools/deploy.sh` must stay green before any merge
  into `all-features`.
- `signatures_selftest` also checks every signature against the game exe if found (Steam
  default folder, `TSUSHIMAVR_GAME_EXE`, or a path argument).
- A new feature with testable logic gets a `tests/<name>_selftest.cpp` and an
  `add_executable(...)` entry in `CMakeLists.txt`, following the existing ones.
- In-game checks: `tsushimavr.log` beside the game exe should contain
  `proxypose: selftest overall=PASS`, `proxyinput: self-test PASSED`, and the melee/bow
  selftest lines.

## Testing `all-features` on the owner's PC

```bash
git switch all-features && git pull
cmake --build build --config Release --parallel
tools/deploy.sh            # Git Bash; runs self-tests, backs up, installs. Game must be closed.
tools/restart_game.sh      # closes the game, deploys, relaunches (unsaved progress is lost)
```

For a clean player-like package of the integration branch:

```powershell
powershell -ExecutionPolicy Bypass -File tools\dev_release.ps1 -Ref origin/all-features
```

## Code style

- C++23 as configured by CMake; no exceptions across the D3D12/OpenXR boundary.
- Engine knowledge stays in `src/game/`; `src/platform/` publishes events, not policy.
- One owner per camera/pose value; do not stack offsets in several hooks.
- Hot paths: no per-frame file I/O, no unbounded scans, no unthrottled logging.
- Reuse helpers (`common/`, `platform/MemoryScan`, `ProxyPose`) instead of copying them.
- Comments explain *why* and cite build offsets/measurements, not *what*.
- Game offsets: module-relative only; add new ones to `tools/signature_targets.txt` and
  regenerate with `tools/make_signatures.py` (needs `pefile`, `capstone`, `numpy`).
- Any write to game memory is opt-in (flag or validated state) with a restore path.

## Hard rules

- Single-player, offline only. No online/Legends support, no anti-cheat or platform-check
  circumvention, no networking.
- Never commit game assets (meshes, textures, audio, archives, saves, dumps) — see `.gitignore`.
- GPL projects (OFXR-Bridge, 3Dmigoto, VRto3D) are reference only; do not copy their code.
- Never commit secrets or machine-specific files.

## Commits and pull requests

- One logical change per feature branch / PR; keep the mono (non-stereo) path working.
- Update `CHANGELOG.md` under `[Unreleased]` in the same commit as the change.
- New player-facing settings go in `docs/LAUNCHER-SETTINGS.md` and `res/tsushimavr.ini`.
- Update the relevant doc in `docs/` when behaviour or an offset changes.
- Upstream PRs must include evidence: build output, self-test results, log excerpts, and for
  VR changes what the headset showed. Contributions are MIT-licensed.
- Do not include fork-only files (like this `AGENTS.md`) in upstream PRs — basing feature
  branches on `upstream/main` takes care of that.
