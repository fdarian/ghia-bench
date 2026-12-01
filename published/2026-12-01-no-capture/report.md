# ghia-bench report

## Environment

- Run started 2026-12-01T16:41:21.747Z; apps electron, ghia, ghia-aot, gpui; 10 startup launches and 5 sessions per app.
- macOS 27.2.1 (26B131), Apple M5 Pro (15 cores), 24 GiB RAM.
- Scroll bars (System Settings): unset (Automatic).
- Main display 1920 x 1080 pt, scale 1, 75 Hz.
- Load average (1/5/15 min) at start: 3.13 / 3.74 / 4.04.
- Ghia 88dab41ab51743e11bc25b42d362ccdebc29e392, zed 4bada16ee36f9424f93271b5822aecc81a460f7e, @ghia/native 0.14.0, @ghia/solid 0.14.0, from https://github.com/fdarian/ghia.git; built with Bun 1.4.5+a7733435c.
- Ghia (bun AOT) 88dab41ab51743e11bc25b42d362ccdebc29e392, zed 4bada16ee36f9424f93271b5822aecc81a460f7e, @ghia/native 0.14.0, @ghia/solid 0.14.0, from https://github.com/fdarian/ghia.git; built with Bun 1.4.6-canary.1+eb0ed8adb, AOT on.
- GPUI app: upstream gpui from https://github.com/zed-industries/zed at 654efae441bc8eb117d0042bb28cd7cf3570bdc9, rustc 1.100.0 (0ef1bc386 2026-11-09).
- Electron 45.2.2, Chromium 156.0.8078.80.
- Bun 1.4.5.
- Bundles built (from the stamps in the bundles): Electron 2026-11-26T17:31:27.695Z at bench 5ac2c27; Ghia 2026-12-01T16:30:12.011Z at bench 5490fcf (dirty); Ghia (bun AOT) 2026-12-01T16:30:00.791Z at bench 0875e8d (dirty); GPUI 2026-11-27T02:59:23.048Z at bench 5ac2c27 (dirty).
- Frame capture: off (--capture off). Input: on (post-event and Accessibility granted).
- Electron: 261.4 MiB bundle, executable `Mailbox-Electron` 0.0 MiB; largest code files: Contents/Frameworks/Electron Framework.framework/Versions/A/Electron Framework 196.9 MiB; Contents/Frameworks/Electron Framework.framework/Versions/A/Libraries/libvk_swiftshader.dylib 15.7 MiB; Contents/Frameworks/Electron Framework.framework/Versions/A/Libraries/libffmpeg.dylib 2.2 MiB.
- Ghia: 141.8 MiB bundle, executable `Mailbox-Ghia` 132.3 MiB; largest code files: Contents/MacOS/Mailbox-Ghia 132.3 MiB.
- Ghia (bun AOT): 116.4 MiB bundle, executable `Mailbox-GhiaAOT` 106.9 MiB; largest code files: Contents/MacOS/Mailbox-GhiaAOT 106.9 MiB.
- GPUI: 16.4 MiB bundle, executable `Mailbox-GPUI` 7.0 MiB; largest code files: Contents/MacOS/Mailbox-GPUI 7.0 MiB.

## Summary

| Metric | Electron | Ghia | Ghia (bun AOT) | GPUI |
| --- | ---: | ---: | ---: | ---: |
| **Samples** |  |  |  |  |
| Startup launches kept | 9 | 9 | 9 | 9 |
| Sessions (window active and uncovered / total) | 5 / 5 | 5 / 5 | 5 / 5 | 5 / 5 |
| **Startup** |  |  |  |  |
| Window visible (ms) | 293 [278–442] | 240 [228–287] | 228 [217–286] | 201 [183–248] |
| Content ready (ms) | – | – | – | – |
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
| App frames (a region changed) | – | – | – | – |
| Capture delivery (frames/s, changed or not) | – | – | – | – |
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
| App frames between first and last input (list changed) | – | – | – | – |
| App frame rate (fps, higher is better) | – | – | – | – |
| App frame interval p50 / p95 / p99 (ms, pooled) | – | – | – | – |
| Long frames (> 20 ms) | – | – | – | – |
| First-input latency (ms) | – | – | – | – |
| Capture delivery (frames/s, changed or not) | – | – | – | – |
| **Hover (2 s down, 2 s up, 120 moves/s)** |  |  |  |  |
| CPU (% of one core) | 12.5 [11.8–13.5] | 6.67 [6.09–7.67] | 6.36 [5.91–7.23] | 4.93 [4.39–5.54] |
| CPU time (ms) | 502 [474–551] | 268 [244–308] | 255 [237–290] | 198 [176–222] |
| GPU (% of one GPU) | 0.24 [0.21–0.25] | 0.27 [0.26–0.44] | 0.44 [0.29–1.60] | 0.51 [0.45–0.53] |
| GPU time (ms) | 9.74 [8.55–9.92] | 10.9 [10.3–17.7] | 17.6 [11.5–64.2] | 20.6 [18.0–21.4] |
| Instructions (millions) | 1040 [1037–1074] | 535 [506–574] | 518 [516–529] | 516 [502–526] |
| Cycles (millions) | 1009 [890–2124] | 464 [356–1277] | 445 [364–1193] | 337 [319–655] |
| Energy (mJ) | 256 [229–696] | 92.1 [60.7–420] | 83.7 [75.0–371] | 69.4 [65.0–199] |
| Wakeups (per s) | 234 [232–239] | 32.6 [29.3–32.9] | 25.7 [22.2–27.2] | 107 [103–107] |
| App frames between first and last input (list changed) | – | – | – | – |
| App frame rate (fps, higher is better) | – | – | – | – |
| App frame interval p50 / p95 / p99 (ms, pooled) | – | – | – | – |
| Long frames (> 20 ms) | – | – | – | – |
| First-row-change latency (ms) | – | – | – | – |
| Row-change latency p50 / p95 (ms, pooled per row crossing) | – | – | – | – |
| Row crossings with no visible change | – | – | – | – |
| Capture delivery (frames/s, changed or not) | – | – | – | – |
| **Type ("quarterly report", then 16 backspaces, 150 ms per key)** |  |  |  |  |
| CPU (% of one core) | 10.4 [9.35–13.1] | 8.36 [7.13–9.64] | 5.67 [5.37–5.91] | 4.54 [4.17–4.59] |
| CPU time (ms) | 486 [438–613] | 392 [334–456] | 266 [251–277] | 213 [195–215] |
| GPU (% of one GPU) | 0.41 [0.38–0.42] | 0.56 [0.47–0.59] | 0.58 [0.50–0.60] | 0.58 [0.57–0.61] |
| GPU time (ms) | 19.1 [17.9–19.7] | 26.5 [21.9–27.5] | 27.0 [23.4–28.4] | 27.0 [26.6–28.7] |
| Instructions (millions) | 1487 [1390–1803] | 1502 [1398–1687] | 952 [910–1026] | 898 [881–919] |
| Cycles (millions) | 1263 [1092–2190] | 1067 [893–1852] | 598 [564–1059] | 486 [403–550] |
| Energy (mJ) | 497 [417–997] | 465 [363–909] | 233 [191–424] | 176 [123–232] |
| Wakeups (per s) | 190 [179–193] | 56.5 [56.3–60.0] | 32.4 [32.0–33.5] | 48.6 [47.7–50.1] |
| Echo latency p50 / p95 (ms, pooled per key) | – | – | – | – |
| Echo: keys with no visible change | – | – | – | – |
| Result latency p50 / p95 (ms, pooled per key) | – | – | – | – |
| Result: keys with no visible change | – | – | – | – |
| Capture delivery (frames/s, changed or not) | – | – | – | – |
| **Navigate (30 x ArrowDown, 120 ms per key)** |  |  |  |  |
| CPU (% of one core) | 10.8 [10.0–10.9] | 8.79 [7.11–9.04] | 7.14 [6.04–7.66] | 6.04 [5.54–6.42] |
| CPU time (ms) | 380 [355–384] | 309 [253–318] | 251 [212–269] | 212 [195–226] |
| GPU (% of one GPU) | 0.62 [0.58–0.64] | 0.75 [0.61–0.75] | 0.76 [0.56–1.32] | 0.86 [0.85–1.71] |
| GPU time (ms) | 22.0 [20.4–22.5] | 26.5 [21.4–26.8] | 26.8 [19.6–46.3] | 30.3 [29.8–60.1] |
| Instructions (millions) | 1249 [1179–1278] | 984 [949–1123] | 803 [780–844] | 856 [849–871] |
| Cycles (millions) | 834 [804–1526] | 668 [623–1239] | 523 [488–882] | 401 [378–458] |
| Energy (mJ) | 236 [196–562] | 175 [163–524] | 136 [120–360] | 97.9 [85.1–157] |
| Wakeups (per s) | 209 [207–215] | 59.4 [53.8–62.3] | 38.4 [31.5–39.8] | 60.9 [58.3–67.1] |
| Detail latency p50 / p95 (ms, pooled per key) | – | – | – | – |
| Detail: keys with no visible change | – | – | – | – |
| Capture delivery (frames/s, changed or not) | – | – | – | – |
| **After workload** |  |  |  |  |
| Footprint after workload (MiB) | 173 [159–173] | 139 [135–142] | 134 [126–138] | 144 [143–164] |
| **Size** |  |  |  |  |
| App bundle (MiB, du -sk) | 261 | 142 | 116 | 16.4 |
| Main executable (MiB) | 0.03 | 132 | 107 | 6.96 |

- Every metric is lower is better unless marked. Cells are median [min–max] over sessions (or startup launches); latency, interval and p50 / p95 cells pool every key or frame across valid sessions. – means no data; the reason is under Validity.
- Startup is measured from the mach time just before the launch call. Window visible = first poll that sees an on-screen window of the pid; content ready = first captured frame matching the Mailbox signature. The first startup launch per app is discarded.
- CPU, instructions, cycles, energy and wakeups are rusage deltas summed over the app's whole process tree during the phase. Processes that first appear during a phase count from zero.
- GPU time is the accumulated GPU time of the accelerator user clients each process in the tree owns (the IOKit registry source of Activity Monitor's GPU column), as a delta over the phase. It counts the app's own submissions; WindowServer's compositing is not attributed to the app, same as CPU. – means the run predates GPU sampling.
- The capture delivers a frame per display refresh whether or not the app drew, so every frame metric counts only app frames: frames in which the phase's target region changed (idle: any content region; scroll and hover: the list; type: search, list or count; navigate: the detail pane). The title bar is ignored. The search caret's blink repaints the search region, so an idle app with a blinking caret shows a few frames.
- Capture delivery rows count every delivered frame, changed or not. When it is below 0.9 x the refresh rate during an input phase, the app's frame rate and latencies cannot be better than the capture: see Validity.
- Scroll first-input latency = first input post to the first frame in which the list changed. Hover moves change the list only when the pointer enters another 72 pt row, so first-row-change latency runs from the first input that crosses into a new row, and every crossing gets its own latency.
- Echo latency = first frame after a keyDown in which the search box changed; result latency = first frame in which the list or the count changed; only frames before the next keyDown count, otherwise the key has no visible change. Detail latency (navigate) uses the detail pane the same way. Long frames are intervals over 1.5 x the refresh interval.

## Electron per-process breakdown

| Process group | Footprint after idle (MiB) | Footprint after workload (MiB) | CPU % idle | CPU % scroll | CPU % hover | CPU % type | CPU % navigate | GPU % idle | GPU % scroll | GPU % hover | GPU % type | GPU % navigate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| main | 45.2 [43.3–45.2] | 46.9 [44.3–47.0] | 0.17 [0.09–0.21] | 5.81 [5.62–6.29] | 7.21 [6.82–7.83] | 2.38 [2.07–2.84] | 1.61 [1.53–1.67] | 0 | 0 | 0 | 0 | 0 |
| renderer | 60.3 [60.0–60.6] | 76.0 [66.3–76.8] | 0.24 [0.20–0.46] | 17.3 [15.1–18.5] | 3.37 [3.21–3.80] | 5.29 [4.81–7.29] | 5.87 [5.09–6.06] | 0 | 0 | 0 | 0 | 0 |
| gpu | 24.7 [24.4–25.0] | 42.4 [42.0–42.7] | 0.55 [0.50–0.69] | 10.7 [10.3–11.2] | 1.91 [1.78–1.92] | 2.49 [2.46–2.94] | 3.28 [3.18–3.45] | 0 | 3.30 [3.09–3.75] | 0.24 [0.21–0.25] | 0.41 [0.38–0.42] | 0.62 [0.58–0.64] |
| network | 6.99 [6.86–7.03] | 6.99 [6.86–7.03] | 0.01 [0.00–0.01] | 0 [0–0.01] | 0 [0–0.01] | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| other | – | – | – | – | – | – | – | – | – | – | – | – |
| total | 137 [136–137] | 173 [159–173] | 0.98 [0.80–1.37] | 33.7 [31.8–35.7] | 12.5 [11.8–13.5] | 10.4 [9.35–13.1] | 10.8 [10.0–10.9] | 0 | 3.30 [3.09–3.75] | 0.24 [0.21–0.25] | 0.41 [0.38–0.42] | 0.62 [0.58–0.64] |

Median [min–max] across sessions. Groups: main = the root pid; renderer, GPU and network come from the Chromium `--type` on the process command line (a plain `Helper` runs both GPU and network), other = any other utility or unclassified process. A group that did not exist in a session is left out of that median; footprints are `phys_footprint`, which can double-count shared pages across processes.

## Validity

- Frame capture was OFF: --capture off.
- Input phases ran: post-event and Accessibility granted.

### Skipped phases

None.

### Content-ready not measured

| App | Launches | Reason |
| --- | --- | --- |
| Electron | 9 / 9 | capture off |
| Ghia | 9 / 9 | capture off |
| Ghia (bun AOT) | 9 / 9 | capture off |
| GPUI | 9 / 9 | capture off |

### Sessions with invalid frame and latency metrics (excluded from the numbers above)

None.

CPU, instruction, energy, wakeup and memory metrics of those sessions are still used.

### Capture delivery

No frames were captured.

### Capture errors reported by the helper

None.

### Phase errors

None.

### Helper warnings (stderr of successful phases)

None.

### Other step errors

None.

### Other notes

- 0 of 60 quits needed SIGKILL on a straggler; 0 root processes ignored SIGTERM for 3 s.
- 1-minute load average around runs: median 6.1, max 21.9 (15 cores).
