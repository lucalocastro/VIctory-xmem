# Diagnostics and development

[Back to README](../README.md)

Build the diagnostics profile with:

```sh
PROFILE=diag ./build.sh
```

| Setting | Effect |
|---|---|
| `VICTORY_PAGE_SAMPLE=1`, `VICTORY_LOOP_PROBE=<shader hash prefix>` | Samples pages visited by a selected BVH traversal shader (diagnostics build) |
| `VICTORY_RT_STAMPS=1` | GPU dispatch timings for comparing runs (diagnostics build) |
| `VICTORY_RECORD`, `VICTORY_RECORD_FRAMES` | Diagnostics capture |
| `VICTORY_SHADER_OPT=63` or `191` | `63`: default shader optimization passes. `191`: adds the experimental pass |
| `VICTORY_NATIVE_GRAPHICS=1` | Native pipeline variants |
| `VICTORY_FIDELITYFX_FRAMEGEN_DEBUG=7` | Frame-generation overlay bits, summed: 1 tear lines, 2 reset indicators, 4 debug view, 16 pacing lines (proxy only) |

### Performance analysis

```sh
tools/session-fps.sh [log] [min-draws]
```

Replace or omit the bracketed arguments. The tool summarizes in-world
`stats: frame` samples: average, median, min, max, preparation time and copy
time.

- Compare runs with fixed paging settings, at the same save, output size and
  refresh rate.
- The residency log gives the last pass duration and the number of pages demoted
  after a CPU access within two seconds of promotion.
- BVH page samples locate shader accesses and report residency at readback.
- Present timing reports successful render presents, generated frames and
  optional display timestamps. One timestamp sample can cover several display
  presents.
- At 60 Hz with one generated frame per rendered frame, the target render
  interval is about 33.3 ms.
- With `VICTORY_FIDELITYFX_FRAMEGEN_DIRECT=1`, the `stats: fg_direct` log line
  counts presents and shows where real frames landed.

### Test CPU-aware RAM-to-VRAM promotion

This experimental branch builds on [#303](https://github.com/lobomfz/VIctory-xmem/pull/303).
When eligible pages outnumber available promotion slots, the alternative gives
less weight to pages recently touched or read back by the CPU. The question is
whether this avoids transfers that the page mover soon reverses and whether
that helps frame time on your system.

Build once in a VIctory checkout already configured with patched RADV and Wine.
Use that executable for every run.

```sh
git fetch https://github.com/lucalocastro/VIctory-xmem.git experiment/page-ranking-outcomes
git switch --detach FETCH_HEAD
PROFILE=diag ./build.sh
export EXE="$PWD/target/x86_64-pc-windows-msvc/diag/victory.exe"
```

Warm up once. Reload the same save and drive the same route for about three
minutes each time. Keep resolution, RT, driver and paging budget fixed. The
helper below writes a separate log for each session, including failed runs.

```sh
rank_run() {
  mkdir -p local/run
  ./run.sh play VICTORY_PAGES=1 VICTORY_FIDELITYFX_FRAMEGEN=0 VICTORY_LOG=info \
    LSFGVK_PROFILE= LSFG_PROCESS= VICTORY_POOL_ACCESS=0 VICTORY_POOL_ACCESS_RANK="$1" \
    >"local/run/ranking-$2.log" 2>&1
}
rank_run shadow shadow
grep 'page ranking outcomes' local/run/ranking-shadow.log | tail -1
```

Shadow uses the usual promotion order. In passes where slots ran short it
tracks successful hot-page promotions in two groups. Divide `deferred_quick` by
`deferred_promoted` for the pages the alternative would have left in RAM.
Divide `kept_quick` by `kept_promoted` for pages both policies chose. A quick
return is a successful CPU-triggered demotion within two seconds of promotion.
The cumulative counters include only completed two-second windows. A zero
denominator means no sample for that group. A higher deferred rate suggests
the ranking identifies short-lived promotions. The benefit of the pages that
would take their place requires a run with ranking enabled.

For frame timing, run the usual order (A) and the alternative order (B) on the
same build. Running the second pair in reverse order helps reduce warm-up bias.

```sh
rank_run 0 A1
rank_run 1 B1
rank_run 1 B2
rank_run 0 A2
for label in A1 B1 B2 A2; do
  echo "$label"
  bash tools/session-fps.sh "local/run/ranking-$label.log"
done
```

Share the shadow counters, the four summaries, GPU/VRAM, CPU, driver, RT,
resolution and any stutter, rendering errors or crashes. Keep the four logs
for checking the residency lines (pages promoted and quick returns).
The frame summaries use five-second averages. If you also record individual
frame times, include the 99th percentile for each run. Use A and B to compare
frame times since shadow performs extra bookkeeping.

### Native graphics and shader passes

With `VICTORY_NATIVE_GRAPHICS=1`, native `0x1c8` pipelines cache variants by
target format, depth, sample count and topology. The NGG translator accepts
fixed procedural triangles with 3 vertices, 1 primitive and connectivity 0,1,2.

Shader cache keys include `VICTORY_SHADER_OPT`. When comparing `63` with `191`,
use the same capture with warm pipelines and check both the image and the GPU
frame time.

### Compare an Xbox frame with a VIctory recording

Compare a completed `VICTORY_RECORD` capture with Xbox frame PNGs:

```sh
victory replay compare-xbox capture-1 xbox-frames --out comparison
```

- Match game build, scene, camera, output dimensions, SDR color space and frame
  order.
- Supply one opaque 8-bit RGB PNG per recorded present, or a directory with
  `frame-1.png` to `frame-N.png`.
- **The report directory must be new.** Open `comparison/index.html` to see each
  Xbox reference, recorded VIctory image and difference mask.
- By default any RGB difference counts. `--threshold 3` highlights pixels where
  any channel differs by more than 3.
- The replay traces up to six regional peak differences per frame. Click an image
  for coordinates, or probe exact pixels on a new run with
  `--pixel 640,360 --pixel 900,500`.
- Probes observe the presented texture and show the last observed change. Use
  `replay --pixel` to follow a final copy back to an intermediate texture.
  Writes of identical values are not observable.
- Image comparison works from the PNGs even when GPU replay is unavailable.
