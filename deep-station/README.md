# Deep Station: a first-person shooter in a canvas Power App

**Status: M0, playable** (2026-12-21). One test level, solution 1.0.0.7, played in Power Apps in a desktop
browser and in the Android app. The spike measurements (tick rate, frame rate, input latency) are not recorded
yet; see [the checklist](#m0-spike-checklist).

![The view in the local test harness](docs/media/m0-harness.png)

- [docs/01-game-spec.md](docs/01-game-spec.md): the specification, the Power Fx ↔ code component contract, the
  build plan, and the implementation status (section 19)
- [docs/02-platform-decision.md](docs/02-platform-decision.md): why a code-component view, and the options
  that were turned down

## What's in the game

An original first-person shooter in the early-1990s style. A deep-crust mining station's maintenance machines
turned hostile after the drill broke into something below, and you are the station's last safety officer.

M0 is one test level ([levels/m0-test.txt](levels/m0-test.txt), 28 x 16 cells): seven doors, an exit, a pipe
wrench and a rivet pistol, a medkit, rivets, and twelve drones. A drone wakes when it sees you, when it's hit,
or when you fire within ten cells, then chases you and shoots. The planned v1 is four levels with access-chip
doors, more weapons and enemies, and a boss (spec section 6.5).

## How it runs inside canvas constraints

- **The game is Power Fx.** Every rule runs on one Timer (`tmrGame`, 50 ms): movement and collision, doors,
  hitscan, line of sight, damage and enemy AI. Each tick is a short chain of `UpdateContext` steps (input,
  player, weapon, enemies, commit), each reading the one before, with scalars rather than tables, which is
  what kept the Frogger tick fast. Drones check line of sight on every fourth tick, staggered by slot.
- **One code component, only for what canvas can't do.** Canvas can't draw a 320 x 200 view (64,000 pixels)
  30+ times a second, can't read held keys, and can't lock the mouse. The PCF control `RaycastView` does those
  three things, plus sound (synthesized with Web Audio) timed to the picture.
- **The component holds no game state.** Power Fx sends it one packed `Frame` text per tick; the view draws
  every animation frame and interpolates positions between ticks. It reports input back as outputs (a held-key
  bitmask, the yaw, press counters), notifying at most 30 times a second, and the tick reads them. So the
  whole game can be read, tuned and debugged in Studio.
- **Status bar, messages and menus are standard canvas controls.**
- **The app is generated.** `tools/gen_app.py` and `tools/game_logic.py` write `canvas/Src/*.pa.yaml`; levels
  are text files read by `tools/levels.py`; textures and sprites are drawn in code in
  `pcf/RaycastView/src/`. The number of enemy slots is a build setting (default 12).

## How it was built

Deep Station was written by [Claude Code](https://claude.com/claude-code), Anthropic's coding agent: the
spec, the platform decision, the `RaycastView` component in TypeScript, the Python that generates the app,
the level format, a test harness and the offline build. The first build came out of one cloud session on
2026-11-06, which had no access to a Power Platform environment. So the loop ran through files: `build.sh`
produced a solution zip, the author imported it from a browser, did the steps that need a person in Studio
(registering the code component once, Save, Publish, one export), and sent back what Studio reported.

The harness in `pcf/harness/` let the view be tested without Power Apps: headless Chromium, a mock PCF host
and a JavaScript stand-in for the tick, with screenshots. It can't run Power Fx, so the rest was found by
playing. A play-test on 2026-12-21 turned up four problems: door presses that were ignored, no clear way to
tell which key opens a door, drones drawn above the crosshair, and shots that didn't register. Claude Code
fixed each one in a local session, rebuilt the solution and imported it with `pac` (1.0.0.4 to 1.0.0.7).
Spec section 19 has the details.

## Install it in your own environment

You need a Dataverse environment where you can import solutions (Environment Maker or System Administrator),
with **Power Apps component framework for canvas apps** turned on (Power Platform admin center > Manage >
Environments > your environment > Settings > Product > Features).

1. On GitHub, open `deep-station/release/DeepStation_unmanaged.zip` and choose **Download raw file**.
2. In [make.powerapps.com](https://make.powerapps.com), pick your environment, then **Solutions > Import
   solution**, choose the zip, **Import**. This adds the **DeepStation** solution with the `RaycastView`
   component and an app called **Deep Station M0**, and creates the publisher `Workbench` (prefix `wrk`) if
   it's missing. On a phone, switch the browser to **Desktop site** first.
3. Open **Deep Station M0** for edit in Studio once, then **Save** and **Publish**. An app packed from YAML is
   validated when Studio first opens it.
4. Play it in a desktop browser, or in the **Power Apps** mobile app in landscape.

So far it has been installed only in the environment it was built in. If Studio reports "Unknown Code
Component", see [Changing the component's properties](#changing-the-components-properties-pa2401), and
please open an issue.

## Controls

- **Keyboard and mouse:** click the view first. WASD moves, the mouse or ←/→ turns (with pointer lock where
  the browser allows it; otherwise drag to turn), Shift runs, click or Ctrl fires, **Space** or **E** opens
  doors, 1 and 2 switch between wrench and pistol, Esc pauses.
- **Touch:** the controls appear on the first touch. The left thumb moves (push far to run), a drag on the
  right side turns, and the **FIRE** and **USE** buttons sit bottom right.
- Doors also open when you walk into them, and the line under the view names the key when a door or the exit
  is ahead.

## M0 spike checklist

Play in **Preview** or the published player with **DIAG** on, and note (spec section 16):

| Risk | Where to read it | Target |
|---|---|---|
| R1 tick rate | status bar `tps`, at SLOTS 4 / 8 / 12 | ≥ 15 |
| R2 frame arrival | overlay `tick gap med / p95` | ≤ 60 / 120 ms |
| R3 input round trip | overlay `input->tick->view` | ≤ 150 ms |
| R4 render | overlay `fps` | ≥ 50 desktop |
| R5 pointer lock | overlay `lock on / refused (drag mode)` | works, or drag turning is acceptable |
| R6 animation and listeners | the view moves at all in player, Studio, Teams | works in player |

## Build

### In the cloud or on Linux

Needs Node, Python 3, the .NET 10 SDK and `pac`; no access to an environment.

```bash
cd deep-station
./build.sh                  # -> release/DeepStation_unmanaged.zip (component + app)
ENEMY_SLOTS=8 ./build.sh    # fewer enemy slots
BOOTSTRAP=1 ./build.sh      # -> release/DeepStation_bootstrap.zip (the app without the component)
```

### On Windows, pushing into a live Studio session (PowerShell 7)

Prerequisites: Node 18+, Python 3, `pac` 2.11+ signed in to your environment, the .NET SDK for `dnx`, and
the app open in Studio with coauthoring on.

```powershell
cd deep-station
.\build.ps1                                  # npm build of the component + regenerate canvas\Src
.\build.ps1 -PushPcf                         # import RaycastView into the DeepStation solution (wrk prefix)
.\build.ps1 -Push -AppId <app guid from the Studio URL> -LoginHint <your maker account>
.\build.ps1 -Push -AppId <guid> -EnemySlots 8      # rebuild with fewer slots
```

`-Push` compiles the YAML into the live session and prints App Checker errors. Studio can't compile YAML that
references a code component the app doesn't know yet, so after `-PushPcf`, once: **Insert > Get more
components > Code**, pick **RaycastView**, and add it to the app (delete the instance Studio drops on the
screen; the YAML adds its own).

### Local test, no Power Apps needed

```bash
cd pcf
npm ci && npm run build
node harness/build-harness.mjs      # bundles the harness, writes the level JSON
node harness/run-harness.mjs        # headless Chromium: walks, opens a door, fires, saves screenshots to harness/dist
node harness/run-touch.mjs          # Pixel 7 landscape emulation: stick, swipe turn, FIRE
```

The harness tests the view and the contract. It doesn't run Power Fx.

### Changing the component's properties (PA2401)

A YAML-packed app can't introduce a new code component (PA2401 "Unknown Code Component"): the msapp must
already carry Studio's own record of it, which lives in `canvas/base`. If the manifest's properties change,
redo that record:

1. Build and import `release/DeepStation_bootstrap.zip`. Its Deep Station M0 has no 3D view and opens in
   Studio.
2. In Studio: **Insert > Get more components > Code** tab, pick **RaycastView**, **Import**. Then
   **Insert > Code components > RaycastView** and drop one on the screen. **Save**.
3. **Solutions > DeepStation > Export solution > Unmanaged**.
4. Unzip the app's `.msapp` from the export (under `CanvasApps/`) over `canvas/base/msapp`, leaving out
   `Src/`, and run `./build.sh`.

## Notes that bite

- **Read each component output once per tick.** The view can notify between the tick's `UpdateContext`
  steps, so a second read of a press counter (`UseSeq`, `WeaponSeq`) marks presses as seen without acting on
  them. The tick reads them in its first step and commits those values.
- **Fire presses latch in the view** until a frame shows the shot, for at most 12 ticks. The tick sees the
  fire bit only when it reads `Keys`, so a short click or a press during the cooldown was lost.
- **The app runs the bundle embedded in its msapp** (`canvas/base/msapp/Resources/Controls/`), so a change to
  the view's code alone ships by refreshing that copy. The manifest version stays 0.1.0.
- **Bump `<Version>`** in `solution/src/Other/Solution.xml` above the version in the environment, or the
  import won't replace it.

## Layout

```
docs/                     the spec, the platform decision, screenshots
levels/m0-test.txt        the spike level: 28 x 16, 7 doors, 12 drones
pcf/                      the RaycastView code component (TypeScript, pcf-scripts)
  RaycastView/            ControlManifest.Input.xml, index.ts, src/ (renderer, input, audio, art)
  harness/                local test page: mock PCF host + JavaScript stand-in for the tick
tools/gen_app.py          emits canvas/Src/*.pa.yaml (generated; do not hand-edit)
tools/game_logic.py       the Power Fx: helper functions, tick, Frame formula, start
tools/levels.py           levels/*.txt -> map, lights, doors, things
tools/mcp-canvas.js       stdio client for the Canvas Authoring MCP server (from frogger/)
canvas/base/              msapp scaffolding from a Studio export, with the component's record and bundle
solution/                 the DeepStation solution (SolutionPackager layout, DeepStation.cdsproj)
release/                  the importable zips (committed)
```

Not affiliated with id Software, ZeniMax, or Bethesda. All maps, art, sound, and text are original; textures
and sprites are drawn procedurally in `pcf/RaycastView/src/`.
