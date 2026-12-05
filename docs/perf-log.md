# Performance log

[Back to README](../README.md)

Record every performance change here so runs stay comparable and failed ideas
are not retried. One entry per change; keep the numbers, not just the verdict.

## Protocol

1. Fix the environment: same Mesa, kernel, Wine, vkd3d-proton, GPU, GPU power
   profile, output size, preset, RT/FG state and save.
2. Warm up 60-120 s so paging and caches settle, then measure.
3. Do one cold-cache run for compile stutter, discard it, and use warm runs for
   steady-state numbers.
4. Repeat at least 5 runs per config; report mean, standard deviation and range.
5. Change one thing at a time and alternate A/B runs to control for thermals.
6. On any RT change, capture reference screenshots and diff against the baseline
   (FSR and frame generation off) before calling it a win.

## Entry template

```
Date/commit:
Hardware: GPU, CPU, RAM, kernel, Mesa, Wine, vkd3d-proton
Scene / profile / resolution / preset:
Env flags:
Runs: N, cache state
fps mean +- sd | p95 | p99 | 1% low | frames >100ms
GPU busy | VRAM | GTT | AS memory | thrash count | fallback shaders
Image diff vs baseline: pass/fail (link to captures)
Notes / verdict:
```

## Where the numbers come from

- `tools/session-fps.sh [log] [min-draws]` summarizes in-world `stats: frame`
  samples (average, median, min, max, preparation and copy time).
- `tools/bench-comprehensive.sh` runs the preset configs in one pass.
- The residency log gives the last paging pass duration and the count of pages
  demoted after a CPU access within two seconds of promotion; treat that second
  number as the thrash metric.
- `VICTORY_RT_STAMPS=1` and `VICTORY_PAGE_SAMPLE=1` (diagnostics build) add
  dispatch timings and BVH page samples; see [Diagnostics](DIAGNOSTICS.md).

## Log

<!-- Append newest entries at the top. -->

### 2026-12-05: skip idle lane wakes; a day of measurements on Zen 2 + RDNA 4

```
Date/commit: this branch (lane change); measurements on b581f7e and on 49f5f9e
Hardware: RX 9070 XT (16 GB, Resizable BAR), Ryzen 9 3900X, 62 GB RAM,
          kernel 7.3.4, Mesa 26.3.1 (patched), GE-Proton11-3, vkd3d-proton 71cae09
Scene / profile / resolution / preset: free driving in the city, series-x,
          1920x1080 output, FSR 4 balanced, high
Env flags: VICTORY_PAGE_ADAPTIVE=1 unless noted; GPU power profile auto
Runs: 1 to 3 per config, warm caches, 1-11 min each (not the 5-run protocol)
fps: rendered frames per second from `stats: frame`, averaged per draw-count bin
Image diff vs baseline: none; texture problems are what the player saw
```

Single sessions of free driving, so differences under ~2 fps are within the
route-to-route noise (two sessions with the same flags differed by 2.8 fps).

**The change: lane wakes only when someone waits** (`queue/behind.rs`).
Every condvar notify is a system call under Wine (`RtlWakeAddressAll`), and the
lane notified on every push and every step whether anyone waited or not. It now
counts the threads waiting on `moved` and whether the line's thread sleeps on
`work`, under the same lock as the state they wait on, and skips the notify
otherwise. New `sender` counters: `wakes`, `wakes_skipped`, `looks`,
`looks_timed_out`.
- ~310 of ~315 notifies per frame skipped; the 1 ms poll never timed out.
- `victory-submit`: 83% to 38% of a core (perf, 20 s while driving). The 83%
  was measured with `VKD3D_CONFIG=no_staggered_submit` (below), the 38% without.
- fps unchanged by draw bin (the thread was not the bound), no new warnings.
- `queue::behind` tests pass under Wine.

**Measured on the way, for the next person:**
- `VICTORY_PAGE_ADAPTIVE=1`: residency passes median 13.9 / p90 41.8 / max
  84.3 ms became 4.7 / 10.0 / 19.5 ms (`VICTORY_TIMELINE`); fps 21.7 to 24.8
  (3.5-5.5k draws) and 18.2 to 22.4 (5.5-7.5k). Off again on 49f5f9e: 7.5k+
  draws 18.4 with it, 15.2 without. Worth considering as a default.
- `CopyPageMappings`: 95% of its cost is vkd3d's LockCommandQueue drain in
  `Host::queue_drained` (815 of 858 ms over 5 captures, up to 40 ms each).
  Skipping it cut the cost by 87% and raised 7.5k+ fps from 16.3 to 19.2, but
  some textures turned black for a few frames: the drain is needed. Not shipped.
- `VICTORY_PARTS_ONE_CALL=1`: no gain.
- `VKD3D_CONFIG=no_staggered_submit`: vkd3d's main queue thread was blocked 69%
  of the time in `drm_syncobj` CPU waits (several D3D12 queues share one
  VkQueue); the flag removed those waits but gave no fps gain.
- `VICTORY_LATE_FENCE=1`: trees and houses showed wrong colours on b581f7e;
  gone with it off. A 1.5 min retest on 49f5f9e showed none: inconclusive.
- Black textures on trees and houses remained with every flag above off, on
  b581f7e. Not retested for long on 49f5f9e, which has the neutral-texture fix.
- Where the frame goes, heavy scenes: in `VICTORY_TIMELINE` frame chains
  (15 frames), 27 of 37.5 ms are the title's own code on its threads, ~0.6 ms
  the card, ~1.5 ms our submission. perf: 10.5 of 24 hardware threads busy;
  title threads use 5.1 cores, 74% title code, 9% ours; the busiest title
  thread is at ~65% of a core, the rest of the time they wait on each other.
  Our share on title threads: Opus ~14% of the audio thread, descriptor
  mirroring ~1.3% of each of 5 threads; neither thread is saturated, so moving
  them would not raise fps. The card stays at a low clock because it waits.
- Frame generation `1` (proxy swap chain) against `4` (ML, always direct, needs
  `./setup.sh win11`): 5.5-7.5k draws 20.7 to 26.2 / 25.0 fps, 7.5k+ 18.4 to
  25.7 / 25.4 fps (two sessions). The proxy's `AMD FSR Present` and `Interpo`
  threads spin on QueryPerformanceCounter, ~1.4 cores. `1` with
  `VICTORY_FIDELITYFX_FRAMEGEN_DIRECT=1` looked similar to `4` in one short
  session: the gain may come from leaving the proxy rather than from ML.
- `VICTORY_LOD_SCALE=0.3`, `VICTORY_SMALL_CULL=5`, `VICTORY_WORLD_DIST_SCALE=0.6`
  on top of high: 20% fewer draws, fps within the noise (25.5 against 26.7 and
  23.9). The cost in dense areas is not the distant objects.
- Car radio crackles on the Windows 11 prefix with frame generation `1` direct
  and `4` alike; less on 49f5f9e (Opus buffer reuse). Not isolated further.
