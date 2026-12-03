# ghia-bench

One app, "Mailbox" (a 10,000-message mail client with a virtualized list, a live search filter and a detail pane), implemented nine ways to one pixel spec: Electron, [Ghia](https://github.com/fdarian/ghia), the same Ghia app compiled ahead of time by Bun (`bun build --compile --aot`), a React 19 twin of the Ghia app on `@ghia/react` (Base UI, StyleX and the React Compiler, written like a production React app), [gpuix](https://github.com/remorses/gpuix) (the upstream project Ghia forks, as published on npm), raw GPUI, native SwiftUI, [NSH](https://nsh.dev) (Longbridge's Rust UI framework, TSX on its bundled QuickJS engine) and [MyGo](https://github.com/egoist/mygo) (its native `ui` package) ([SPEC.md](./SPEC.md)). An external harness launches the packaged builds and measures them identically; the apps carry no benchmark code.

## Results

<!-- results:start -->

2026-12-01. Apple M5 Pro, 24 GiB RAM, macOS 27.2.1 (26B131), 1920 x 1080 pt display at 75 Hz, scroll bars: automatic (unset), load average 3.13 / 3.74 / 4.04. Ghia 88dab41 (zed 4bada16, Bun 1.4.5+a7733435c), Ghia AOT 88dab41 (zed 4bada16, Bun 1.4.6-canary.1+eb0ed8adb, AOT), gpui 654efae, Electron 45.2.2 (Chromium 156.0.8078.80), Bun 1.4.5.

Frame capture: off (--capture off). Input: on (post-event and Accessibility granted).

| Metric | Electron | Ghia | Ghia (bun AOT) | GPUI |
| --- | ---: | ---: | ---: | ---: |
| **Samples** |  |  |  |  |
| Startup launches kept | 9 | 9 | 9 | 9 |
| Sessions (window active and uncovered / total) | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 |
| **Startup** |  |  |  |  |
| Window visible (ms) | 293 [278–442] | 240 [228–287] | 228 [217–286] | 201 [183–248] |
| Footprint at launch + 1 s (MiB) | 163 [155–165] | 102 [102–103] | 93.8 [93.7–94.4] | 154 [153–155] |
| **Idle (10 s)** |  |  |  |  |
| CPU (% of one core) | 0.98 [0.80–1.37] | 0.79 [0.52–0.94] | 0.29 [0.18–0.34] | 0.70 [0.65–1.02] |
| CPU time (ms) | 98.5 [80.2–137] | 79.1 [52.5–93.6] | 29.4 [18.0–33.9] | 70.2 [64.9–102] |
| GPU (% of one GPU) | 0 | 0 | 0 | 0.17 [0.13–0.19] |
| GPU time (ms) | 0 | 0 | 0 | 16.8 [13.3–19.1] |
| Instructions (millions) | 147 [132–225] | 133 [124–164] | 73.6 [56.2–88.0] | 211 [196–271] |
| Cycles (millions) | 185 [153–226] | 196 [107–317] | 74.9 [36.8–123] | 134 [112–183] |
| Energy (mJ) | 36.1 [24.4–54.0] | 41.5 [16.9–87.2] | 17.8 [6.79–45.7] | 30.0 [25.1–43.5] |
| Wakeups (per s) | 70.2 [68.9–71.0] | 11.0 [10.4–13.3] | 3.50 [2.70–8.49] | 14.9 [14.8–15.4] |
| Footprint after idle (MiB) | 137 [136–137] | 97.8 [92.8–99.1] | 91.3 [87.8–91.8] | 134 [132–154] |
| **Scroll (3 s down, 3 s up, 120 events/s)** |  |  |  |  |
| CPU (% of one core) | 33.7 [31.8–35.7] | 26.4 [22.0–26.8] | 22.4 [18.6–24.9] | 24.3 [19.2–26.3] |
| CPU time (ms) | 2024 [1913–2147] | 1585 [1330–1609] | 1349 [1118–1494] | 1461 [1153–1583] |
| GPU (% of one GPU) | 3.30 [3.09–3.75] | 4.81 [2.29–5.03] | 4.73 [2.34–9.38] | 4.14 [3.23–5.42] |
| GPU time (ms) | 199 [186–226] | 289 [139–302] | 284 [141–564] | 249 [194–326] |
| Instructions (millions) | 5438 [5432–5764] | 4600 [4524–4681] | 4211 [4102–4233] | 5775 [5762–5790] |
| Cycles (millions) | 4347 [4068–8194] | 2944 [2602–5503] | 3565 [2499–4707] | 3067 [2682–3517] |
| Energy (mJ) | 1223 [876–3308] | 747 [548–2335] | 1143 [505–1912] | 999 [631–1447] |
| Wakeups (per s) | 283 [277–287] | 108 [107–110] | 88.8 [80.0–90.0] | 79.0 [77.0–80.8] |
| **Hover (2 s down, 2 s up, 120 moves/s)** |  |  |  |  |
| CPU (% of one core) | 12.5 [11.8–13.5] | 6.67 [6.09–7.67] | 6.36 [5.91–7.23] | 4.93 [4.39–5.54] |
| CPU time (ms) | 502 [474–551] | 268 [244–308] | 255 [237–290] | 198 [176–222] |
| GPU (% of one GPU) | 0.24 [0.21–0.25] | 0.27 [0.26–0.44] | 0.44 [0.29–1.60] | 0.51 [0.45–0.53] |
| GPU time (ms) | 9.74 [8.55–9.92] | 10.9 [10.3–17.7] | 17.6 [11.5–64.2] | 20.6 [18.0–21.4] |
| Instructions (millions) | 1040 [1037–1074] | 535 [506–574] | 518 [516–529] | 516 [502–526] |
| Cycles (millions) | 1009 [890–2124] | 464 [356–1277] | 445 [364–1193] | 337 [319–655] |
| Energy (mJ) | 256 [229–696] | 92.1 [60.7–420] | 83.7 [75.0–371] | 69.4 [65.0–199] |
| Wakeups (per s) | 234 [232–239] | 32.6 [29.3–32.9] | 25.7 [22.2–27.2] | 107 [103–107] |
| **Type ("quarterly report", then 16 backspaces, 150 ms per key)** |  |  |  |  |
| CPU (% of one core) | 10.4 [9.35–13.1] | 8.36 [7.13–9.64] | 5.67 [5.37–5.91] | 4.54 [4.17–4.59] |
| CPU time (ms) | 486 [438–613] | 392 [334–456] | 266 [251–277] | 213 [195–215] |
| GPU (% of one GPU) | 0.41 [0.38–0.42] | 0.56 [0.47–0.59] | 0.58 [0.50–0.60] | 0.58 [0.57–0.61] |
| GPU time (ms) | 19.1 [17.9–19.7] | 26.5 [21.9–27.5] | 27.0 [23.4–28.4] | 27.0 [26.6–28.7] |
| Instructions (millions) | 1487 [1390–1803] | 1502 [1398–1687] | 952 [910–1026] | 898 [881–919] |
| Cycles (millions) | 1263 [1092–2190] | 1067 [893–1852] | 598 [564–1059] | 486 [403–550] |
| Energy (mJ) | 497 [417–997] | 465 [363–909] | 233 [191–424] | 176 [123–232] |
| Wakeups (per s) | 190 [179–193] | 56.5 [56.3–60.0] | 32.4 [32.0–33.5] | 48.6 [47.7–50.1] |
| **Navigate (30 x ArrowDown, 120 ms per key)** |  |  |  |  |
| CPU (% of one core) | 10.8 [10.0–10.9] | 8.79 [7.11–9.04] | 7.14 [6.04–7.66] | 6.04 [5.54–6.42] |
| CPU time (ms) | 380 [355–384] | 309 [253–318] | 251 [212–269] | 212 [195–226] |
| GPU (% of one GPU) | 0.62 [0.58–0.64] | 0.75 [0.61–0.75] | 0.76 [0.56–1.32] | 0.86 [0.85–1.71] |
| GPU time (ms) | 22.0 [20.4–22.5] | 26.5 [21.4–26.8] | 26.8 [19.6–46.3] | 30.3 [29.8–60.1] |
| Instructions (millions) | 1249 [1179–1278] | 984 [949–1123] | 803 [780–844] | 856 [849–871] |
| Cycles (millions) | 834 [804–1526] | 668 [623–1239] | 523 [488–882] | 401 [378–458] |
| Energy (mJ) | 236 [196–562] | 175 [163–524] | 136 [120–360] | 97.9 [85.1–157] |
| Wakeups (per s) | 209 [207–215] | 59.4 [53.8–62.3] | 38.4 [31.5–39.8] | 60.9 [58.3–67.1] |
| **After workload** |  |  |  |  |
| Footprint after workload (MiB) | 173 [159–173] | 139 [135–142] | 134 [126–138] | 144 [143–164] |
| **Size** |  |  |  |  |
| App bundle (MiB, du -sk) | 261 | 142 | 116 | 16.4 |
| Main executable (MiB) | 0.03 | 132 | 107 | 6.96 |

Left out because they have no data in this run: Content ready, App frames, Capture delivery, App frames between first and last input, App frame rate, App frame interval p50 / p95 / p99, Long frames, First-input latency, First-row-change latency, Row-change latency p50 / p95, Row crossings with no visible change, Echo latency p50 / p95, Echo: keys with no visible change, Result latency p50 / p95, Result: keys with no visible change, Detail latency p50 / p95, Detail: keys with no visible change. They need Screen Recording to capture frames of the app window; this run had capture off (--capture off). See the full report.

The per-process breakdown and the validity notes are in [published/2026-12-01-no-capture/report.md](./published/2026-12-01-no-capture/report.md).

<!-- results:end -->

These numbers are from a Mac Mini (M5 Pro), the baseline machine since 2026-12-01. The earlier M1 Pro numbers for Electron, Ghia, GPUI, SwiftUI and MyGo are in [published/2026-11-05-no-capture/](./published/2026-11-05-no-capture/). The other apps (Ghia React, Ghia Solid stack, GPUIX, SwiftUI, NSH, MyGo) are not yet re-run on the Mini. The Ghia and Ghia AOT columns differ in three ways, not only AOT: Ghia is built by `ghia build` with bytecode on Bun 1.4.5, and Ghia AOT is built without bytecode on Bun 1.4.6-canary.1+eb0ed8adb, because that canary rejects `compile.aot` together with `bytecode`. The load average in the header is the load at the start of the run (3.1); during the run the 1-minute load had a median of 6.1 and peaked at 21.9 on 15 cores because of other work on the machine, so wide ranges, such as Electron's scroll cycles and energy, are partly noise.

## Fairness rules

- **Idiomatic per framework.** Each app is written the way that framework's users would write it, to the same spec:

  | | UI | Virtualized list | Search input |
  | --- | --- | --- | --- |
  | Electron | Solid + Vite + CSS, default Electron settings | `@tanstack/solid-virtual` | DOM `<input>` |
  | Ghia | `@ghia/solid`, style objects | `<virtual-list>` | `<input>` |
  | Ghia (bun AOT) | the Ghia app, unchanged, compiled to machine code by a Bun with `--aot` | `<virtual-list>` | `<input>` |
  | Ghia (React) | React 19 on `@ghia/react`, Base UI 1.9.0 (`Input`, `Avatar`, `ScrollArea`, `Button`), StyleX (static CSS), React Compiler | `@tanstack/react-virtual` | Base UI `Input` |
  | GPUIX | `@gpuix/solid` 0.11.0 from npm (prebuilt native addon), style objects | `<virtual-list>` | `<input>` |
  | GPUI | Rust, upstream gpui (git, `zed-industries/zed` `main`), default features | `uniform_list` | a `TextInput` entity with `EntityInputHandler` |
  | SwiftUI | Swift 6, SwiftUI views, `@Observable` | `List` (NSTableView-backed, recycled rows) | `TextField` with `.onKeyPress` for ArrowUp/ArrowDown |
  | NSH | TSX on nsh 0.4.0 (QuickJS), native AppKit views, style objects | `List` (layer-backed, recycled rows) | `Input` (native `NSTextField`) |
  | MyGo | Go, MyGo's native `ui` package (pinned `977ea57`) | `ui.List` | `ui.TextInputBase` |

- **Shipped builds.** All nine run as release/production packaged `.app` bundles (Electron packaged with `--asar`, MyGo bundled by `go tool mygo build`, NSH by `nsh package --target macos`), launched the way a user launches an app: `NSWorkspace.openApplication`, not by spawning the binary.
- **Upstream gpui, not Ghia's.** The GPUI app depends on upstream gpui the way a GPUI author does: a git dependency on `https://github.com/zed-industries/zed`, branch `main`, at the commit `apps/gpui/Cargo.lock` pins (recorded in the GPUI build stamp, so in `env.json` and the report's environment block; refresh with `cargo update -p gpui` in `apps/gpui`, together with the channel in `apps/gpui/rust-toolchain.toml`, which follows upstream's). It uses no `[patch]`, and `gpui_platform` with the `font-kit` feature opens the window. Ghia is built on its own fork of gpui (`fdarian/zed`, pinned by `scripts/setup-ghia.sh`), so GPUI vs Ghia differs by both the fork's patches and Ghia's layer on top; it is not a pure framework-overhead comparison.
- **Measured externally and identically.** One harness, the same phases, the same input events and the same analysis for every app.
- **Rotated run order.** App order rotates every launch and round so drift in machine state does not favour one app.

## What is measured

| Metric | How |
| --- | --- |
| Startup: window visible | Time from just before launch until an on-screen, non-transparent window of the app's pid appears (`CGWindowListCopyWindowInfo`, polled every 1 ms) |
| Startup: content ready | Time until the first captured frame whose pixels match the spec's signature (sidebar, first-row avatar, detail text); needs Screen Recording |
| Memory | `phys_footprint` from `proc_pid_rusage`, summed over the app's process tree, at the end of idle and after the workload |
| Idle CPU, instructions, energy, wakeups | `proc_pid_rusage` diff over a 10 s idle phase, summed over the process tree; frames presented while idle |
| GPU time | Accumulated GPU time of the accelerator user clients (`IOAccelerator` children in IOKit, `AppUsage`) each process in the tree owns, as a diff over the phase. The app's own submissions only; WindowServer's compositing is not attributed to the app, same as CPU |
| Scroll and hover frame pacing | ScreenCaptureKit stream of the app window during 120 Hz wheel / pointer events: frames per second, interval p50/p95/p99, long frames |
| Typing latency | OS event post to the first captured frame where the region changed: echo (search input) and result (list or count line) per key |
| Navigation latency | Same method for ArrowDown, on the detail region |
| Bundle size | `du -sk` of the `.app` |

Input is posted to the app's pid with `CGEventPostToPid`, at positions derived from the real window frame; the events are tagged with the app's window (SkyLight `SLEventSetWindowLocation`, a private API) so they reach the views, scroll wheel included. The session phases and rounds are described under [Commands](#commands); the app contract is [SPEC.md](./SPEC.md).

## Setup

Prerequisites: macOS on Apple silicon, Xcode with the Metal toolchain (and Swift 6 for the SwiftUI app), [rustup](https://rustup.rs), [Go](https://go.dev) 1.27.3 or newer (MyGo), [Bun](https://bun.sh), pnpm and Node, and the [nsh](https://nsh.dev) CLI on `PATH` for the NSH app (`brew install longbridge/tap/nsh`). Ghia is cloned from GitHub at the pinned `GHIA_REV`, with its `zed` submodule fetched as a single blobless commit (still a few hundred MB). To use a local checkout instead, set `GHIA_SRC=/path/to/ghia`; it must contain the pinned `GHIA_REV` and its zed revision.

```
scripts/build-all.sh
```

From a fresh clone this builds the pinned Ghia (`scripts/setup-ghia.sh`), generates `data/messages.json`, builds the measurement helper and the status panel, then the ten apps into `dist/Mailbox-Electron.app`, `dist/Mailbox-Ghia.app`, `dist/Mailbox-GhiaAOT.app`, `dist/Mailbox-GhiaReact.app`, `dist/Mailbox-GhiaSolidStack.app`, `dist/Mailbox-GPUIX.app`, `dist/Mailbox-GPUI.app`, `dist/Mailbox-SwiftUI.app`, `dist/Mailbox-NSH.app` and `dist/Mailbox-MyGo.app`, and prints their sizes. It takes a long time (a release gpui build, twice, plus the Swift and Go builds).

<details>
<summary>Build notes</summary>

- Each step is also runnable alone: `scripts/setup-ghia.sh`, `bun run data`, `harness/helper/build.sh` (writes `harness/bin/benchhelper`), `harness/status/build.sh` (writes `harness/bin/benchstatus`, the progress panel), `apps/<electron|ghia|ghia-react|ghia-solid-stack|gpuix|gpui|swiftui|nsh|mygo>/build.sh` and `apps/ghia/build-aot.sh` (the Ghia app again, compiled by the canary Bun in `$BUN_AOT`, default `~/.bun-canary/bin/bun`; it needs `verbatimModuleSyntax` removed from `vendor/ghia/packages/{native,solid}/tsconfig.json`, see the script). Each app script installs its own dependencies from its lockfile.
- NSH: `apps/nsh/build.sh` needs `data/messages.json` and the `nsh` CLI on `PATH`. It runs `nsh check` and `nsh package . --target macos`, which uses a prebuilt runtime, so no Rust toolchain is needed; the script then renames the executable to `Mailbox-NSH` and copies `messages.json` into the bundle (see SPEC.md, NSH parity notes).
- Ghia (React): `apps/ghia-react/build.sh` needs the pinned Ghia built by `scripts/setup-ghia.sh` (it links `@ghia/react`, `@ghia/native`, `ghia`, vite and react from `vendor/ghia`). `ghia build` bundles the app through Vite with the React Compiler (`@rolldown/plugin-babel`) and StyleX (`@stylexjs/unplugin` extracts static CSS); the app imports an empty `src/app.css`, StyleX appends its extracted rules to it, and Ghia applies that CSS (since Ghia #92; see SPEC.md, Ghia (React) parity notes). `build.ts` only adds `messages.json` and the Info.plist.
- The harness has no dependencies to install.
- Optional env vars: `GHIA_SRC=/path/to/ghia` (local Ghia checkout, see above) and `GHIA_HEAVY=<wrapper>`, a command such as a lock script that the Ghia native build and the GPUI and MyGo builds are run through (`$GHIA_HEAVY cargo build --release`). Without it, or if it is not executable, they run directly. `setup-ghia.sh`, `apps/gpui/build.sh` and `apps/mygo/build.sh` honour both as applicable.
- A missing bundle is skipped by the harness unless you name it in `--apps`.
- Every build script ends by writing `Contents/Resources/bench-build.json` into its bundle (`harness/src/build-stamp.ts`, before the bundle is code-signed): the versions it was built from (Ghia: `@ghia/native` and `@ghia/solid` versions, Ghia and zed SHAs, whether the Ghia tree had uncommitted changes, where it was cloned from; Ghia (React): `@ghia/native`, `@ghia/react`, React, Base UI, StyleX and React Compiler versions plus the same Ghia tree state; GPUIX: the `@gpuix/solid`, `@gpuix/native` and `@gpuix/native-darwin-arm64` npm package versions; GPUI: gpui commit and rustc; SwiftUI: Swift, Xcode and SDK; NSH: the `nsh` version and commit from `nsh --version`, source `homebrew`; MyGo: Go and MyGo; Electron: Electron and Chromium), this repo's commit and the build time. `run` reads the stamps from the bundles it launches and stops if one is missing or unreadable (rebuild that app), so a bundle built on another machine records what it was built from, not what this checkout holds.

</details>

## Running

Permissions, for the terminal app you run the harness from (System Settings > Privacy & Security):

- **Screen Recording**: frame capture (content-ready time, idle frames, frame rate and latency).
- **Accessibility**: the `CGEventPostToPid` scroll, hover and keyboard input.

`check` and `run` stop with a non-zero exit when one is missing: they trigger the macOS permission dialogs (first time only) and name what is missing. `run` refuses to start without Screen Recording unless `--capture off` or `--allow-missing-permissions` is given. Grant the permission to the terminal app, then quit that terminal completely (not just the window) and reopen it: macOS applies a new grant only to newly started processes. Then rerun.

`--capture off` runs everything except the frame, latency and content-ready metrics (startup, idle, scroll, hover, typing and navigation input, memory) and needs only Accessibility. `run --allow-missing-permissions` runs anyway and says what it skipped: startup (window visible), idle CPU and memory are measured, the input phases are recorded as skipped, and frame metrics are absent.

Run from a **foreground terminal window** on the main display, started by you: a launch from a background or agent process does not make the app the active application, and a session whose window is not active or is covered by another window has its frame and latency metrics marked invalid. Keep the machine quiet while it runs: no clicks, no windows opening in front of the Mailbox window at screen (100, 100), plugged in, display awake, no other `Mailbox-*` app running (`run` refuses to start if one is).

### Commands

```
bun harness/src/bench.ts check
bun harness/src/bench.ts plan [--apps ...] [--fresh ghia,gpui|all]
bun harness/src/bench.ts run [--apps electron,ghia,ghia-aot,ghia-react,gpuix,gpui,swiftui,nsh,mygo] [--fresh ghia,gpui|all] [--tag name] [--rounds 5] [--launches 10] [--capture auto|on|off] [--allow-missing-permissions] [--status on|off] [--out <dir>]
bun harness/src/bench.ts report [<run dir>] [--include-invalid]
bun test harness/src
```

`harness/package.json` has the same as `bun run check|run|report|test` from `harness/`.

- `check` prints what is measurable right now and why not (permissions), the load average, the display and its refresh rate, any running `Mailbox-*` process, and which bundles exist in `dist/`. Run it first.
- `run` does `--launches` startup-only launches per app (the first is discarded: launch, wait for the window to stop moving, +1 s, quit), then `--rounds` full sessions per app (launch, settle 3 s, window check, idle 10 s, scroll, hover, type, navigate, settle 2 s, memory sample, quit). App order is rotated every launch and round. `--capture auto` captures frames only when Screen Recording is granted, `on` forces an attempt, `off` never captures and needs only Accessibility. Quitting is SIGTERM to the app's root pid, then SIGKILL of any still-running pid of the tree it sampled after 3 s; nothing else is ever signalled. Ctrl-C quits the app under test and stops. While it runs, `--status on` (the default) writes progress to `/tmp/ghia-bench-status.json` and opens the panel `harness/bin/benchstatus` (built by `harness/status/build.sh`) at the top right of the main display: "Hands off" with the current unit, units done and the estimated finish time, then Done or Stopped (click it to close; it quits itself after 30 minutes). Without the binary the run says so and carries on; `--status off` does neither. The run writes `report.md` at the end.
- `run` measures only what changed. Each app's version key (below) is worked out from its bundle's build stamp; an app with a clean stored run of the same key is re-used, not measured. `--fresh <apps>` (or `all`) measures them anyway. `plan` prints what a run would measure or re-use, and why, without running anything. `--out <dir>` is experiment mode: every app is measured into that one folder and the store is left alone, for A/B runs the key can't tell apart (an environment variable, a local patch).
- `report` regenerates `report.md` from `runs.jsonl` and `env.json`. With no folder it writes `results/comparison.md`: the newest clean run of every app on the newest run's machine setup, with a Sources table naming the version, key, run, date and load of each app's numbers. Sessions whose window was not active or was covered are left out of the frame and latency numbers; `--include-invalid` puts them back.

### Output (`results/`, gitignored), stored per app and version

```
results/<app>/<version>-<key>/version.json        what the key is made of
results/<app>/<version>-<key>/<run id>/env.json   that run's environment, with this app's bundle
results/<app>/<version>-<key>/<run id>/runs.jsonl this app's records
results/<app>/<version>-<key>/<run id>/report.md
results/comparison.md                             newest clean run of every app
```

A run that measures several apps interleaves them as before and writes one run folder under each, with the same run id (`env.json` `sitting` lists them). The key is a hash of:

- the **upstream versions** from the bundle's stamp (Electron and Chromium; the gpui commit and rustc; @gpuix packages; Swift, Xcode build and SDK; nsh; go and mygo; the Ghia and zed commits);
- the **app code**: the git tree of `apps/<app>/` the bundle was built from, uncommitted files and lockfiles included, recorded in the stamp at build time;
- the **measurement code**: the helper's Swift sources, `procs.ts`, `helper.ts`, `data/generate.ts`, and `SESSION_REVISION` in `harness/src/keys.ts`, which must be bumped by hand when `run.ts` changes how a session or launch is driven;
- the **machine setup**: chip, macOS build, display size, scale and refresh rate, the scroll-bar setting, and whether capture was on.

A build whose code can't be identified (a dirty Ghia tree, or a stamp from before code hashes with a dirty bench tree) is stored with a `-dirty` or plain label but never re-used. A run is re-used only when it is clean: it finished every launch and session, input ran, at most one session failed or lost focus, and its median load was under 10. The flat per-run folders from before 2026-11-10 were split into this layout; the originals are in `results/_flat/`.

- `env.json`: the permission probe, macOS, chip, RAM, display and refresh rate, load average, Bun version, each app's build stamp (below), bundle sizes (`du -sk`) and executable sizes, the run arguments, what capture and input were enabled and why, and any warnings.
- `runs.jsonl`: one JSON line per launch or session, appended as it finishes. Everything the helper printed is kept raw (mach-ns timestamps, rusage samples per process, every input, every captured frame with the regions that changed), plus load average before and after, the window check (`appActive`, `coveredFraction`, `coveredBy`), per-phase status (`ok`, `skipped` with the reason, or `error`) and how the app quit. All metrics are derived from it at report time, so analysis changes never need a re-run.
- `report.md`: environment, one summary table (median [min-max] per app; latency and interval cells pool all keys or frames), the Electron per-process memory and CPU breakdown, and a Validity section listing every skipped phase, invalid session, capture error and the reason.

Analysis lives in `harness/src/analysis.ts` (pure functions, unit-tested with synthetic frames and inputs).

## Reading the numbers

- **Memory double-counts shared pages for Electron.** `phys_footprint` is summed over the process tree, and Electron's processes share pages that are counted once per process. The report breaks Electron down per Chromium process type.
- **WindowServer compositing is not attributed to any app.** Its cost shows up in no app's CPU or energy numbers.
- **Capture is not free, but it is equal.** The ScreenCaptureKit stream runs only during the frame phases (scroll, hover, type, navigate), never during idle, and costs the same for all nine apps.
- **SwiftUI's type-phase cost is mostly `String.contains`.** About 85% of it is Swift's grapheme-aware, Foundation-backed `String.contains` in the filter, not SwiftUI rendering; the other languages' standard substring searches are byte-level, and the app keeps the idiomatic call.
- **SwiftUI's caret blink is free at idle.** It is a render-server animation (`NSTextInsertionIndicator`), so it costs the app nothing, while the other apps redraw the caret.
- **MyGo's high wakeup counts come from its runtime**, not from app code: Go callbacks on the pinned main thread and handoffs with its Metal presenter thread.
- **MyGo's scrollbar shows only while the pointer is over a scroll area** (its default), so keyboard scrolling shows none.
- **GPUIX's scrollbar thumbs are always visible** (6 px, black at 35%): gpuix 0.11.0 paints the thumb permanently once a colour is set, with no show-on-scroll or hide timer.
- **Scrollbar style follows System Settings > "Show scroll bars"** for Electron, Ghia, SwiftUI and NSH; `env.json` records the setting.
- **Results are machine-specific.** `env.json` records the chip, RAM, display, refresh rate, load average, and the versions each bundle was built from. Compare runs only within one machine and one display setup.
- **The apps are not pixel-identical.** The known differences (Electron's async data fetch before first paint, missing `letter-spacing` in Ghia and GPUI, Ghia's windowed `<virtual-list>`, Ghia (React)'s TanStack Virtual list, GPUIX's always-visible scrollbar thumbs and its window placement through libobjc, GPUI's chosen line heights, SwiftUI's line-height emulation, NSH's caret blink, MyGo's caret blink period) are listed under "Parity notes" in [SPEC.md](./SPEC.md).

## Layout

```
SPEC.md              app spec, the contract all apps meet
data/generate.ts     seeded generator -> data/messages.json (gitignored)
scripts/             setup-ghia.sh, build-all.sh
apps/electron/       Solid + Vite + Electron
apps/ghia/           @ghia/solid app (build.sh; build-aot.sh builds it again with Bun AOT)
apps/ghia-react/    React 19 on @ghia/react: Base UI, StyleX, React Compiler, TanStack Virtual
apps/ghia-solid-stack/  Solid on @ghia/solid built like ghia-react: same component tree, StyleX, TanStack Solid Virtual, ghia-base-ui (the ghia port of Base UI, npm package pinned to 0.2.0) for Avatar, Input, Button and ScrollArea
apps/gpuix/          @gpuix/solid app (npm 0.11.0)
apps/gpui/           Rust crate on gpui
apps/swiftui/        Swift package, native SwiftUI
apps/nsh/            TSX on nsh 0.4.0 (QuickJS), native AppKit views
apps/mygo/           Go module on MyGo's native ui package
harness/helper/      Swift CLI: launch timing, process metrics, input, frame capture
harness/status/      Swift AppKit panel: progress of a run (what is running, what is left)
harness/src/         Bun orchestrator: rounds, stats, report
dist/                packaged apps (gitignored)
results/             per-app, per-version output (gitignored)
```
