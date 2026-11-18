# Testing and Performance

This page collects practical findings from `motor_ai_suites`, not a promise of
complete backend conformance. The sample guide was reviewed on 2026-11-19;
measurements retain their original dates and workloads. The 2026-10-06/07 observations used the local engine
working tree, including uncommitted GL4/D3D11 changes, and cannot be reproduced
from a commit ID alone. The 2026-10-12 comparison records its own revisions and setup.
The 2026-10-06 source review used HEAD `1624355` plus local edits; engine code was
not changed for this documentation.

## Choosing a sample

Files are under `motor_ai_suites/suite_graphics`. Each larger sample has an
adjacent Markdown page describing controls, CLI switches and test limitations.

| Sample | Primary purpose |
| --- | --- |
| `00_triangle.cpp` | Minimal rendering/application entry point |
| `01_window_lifecycle.cpp` | Window lifecycle regression |
| `02_dynamic_geometry.cpp` | Geometry changes during application execution |
| `03_shared_scene.cpp` | Shared shader/geometry, sparse varset IDs, dynamic sets and window reopening |
| `04_reconfigure.cpp` | Configure again versus release/configure; texture-variable changes |
| `05_scene_benchmark.cpp` | Direct versus scene/light workloads and scaling measurements |
| `06_vertex_pulling.cpp` | Conventional vertex data versus array-based pulling |
| `07_vertex_pulling_field.cpp` | Two array bindings and thousands of procedurally animated cubes |
| `08_render_to_texture.cpp` | Offscreen color/depth, postprocessing, resize and state restoration |
| `15_village` | Benchmark a complete scene with shadows, particles and postprocessing; one or two windows. |
| `27_frustum_intersections` | Two views share one visible list. Inspect OBJ culling visually or compare flat and hierarchical culling in stress mode. |
| `28_scene_bounds` | Windowless regression for transform updates and propagation of child bounds to parent groups. |
| `29_camera_fit_shadow_mapping` | Fit the directional-light camera to scene bounds; CPU fit checks and a separate visual Sponza shadow-map demo (not GI). |
| `30_audio_onset`, `32_wire_bloom`, `33_graph_viewer` | CPU checks for audio/graph logic are separate from the interactive visualizations. |

These tests intentionally contain more lifecycle bookkeeping than a minimal
application. Smoke phases, per-backend counters and failure timeouts are test
infrastructure, not required boilerplate for every Motor application.

## What a successful test proves

Keep the following kinds of evidence separate:

- Build success: the C++ application and its engine dependencies compile.
- Resource readiness: backend configuration/compilation reports completion and success.
- Smoke completion: the requested command/lifecycle sequence progressed without
  an observed crash or timeout and satisfied its counters.
- Empty Motor memory dump: no allocations tracked by that manager remain at shutdown.
- Visual verification: the inspected image has the expected orientation, contents
  and occlusion for that specific case.
- Benchmark timing: measured application frame cadence and CPU callback durations.

A recorded draw is not proof of correct pixels. An empty dump does not establish
zero driver/VRAM leaks, correct ownership in all paths or absence of runtime
allocation churn. `on_frame_done` is not a GPU fence. These distinctions matter:
the RTT smoke succeeded while visual inspection exposed incorrect D3D11 occlusion.

## Useful regression patterns

### Sparse IDs and dynamic creation

The shared-scene test creates variable sets `0, 2, 3`, leaves a hole at `1`, and
draws in order `3, 0, 2`. It supports creating sets before configuration and after
shader readiness. Public varset IDs must not be used as packed backend-array
indices. A separate indirection is needed if the backend stores sets densely.

### Reconfigure and texture selection

The reconfigure test switches between two procedural checkerboards using sets
`0` and `2`, drawing `2` first. Texture-variable changes do not reconfigure the
shader. Other phases deliberately reconfigure all resources, or release them
before configuring again. This separates texture selection from resource creation
and catches ID-to-array mistakes in texture update paths.

### Render-target orientation and depth

The RTT test writes red/green top corners, blue/yellow bottom corners and a white
top bar into its offscreen image. The post shader samples that image through
`rt_texture`. A flipped image is therefore distinguishable from a scene transform
error. The nearer orange cube is submitted first, so later objects cannot hide
an inactive depth test by accidentally drawing in the correct painter's order.

## More recent coverage and measurements

All paths below are relative to `motor_ai_suites`. These are previously recorded
results or commands to reproduce a check, not new measurements from the wiki review.

- **Reference renderers (2026-10-15):** Direct GL, bgfx/GL, bgfx/D3D11, Cinder and raylib produced identical first-frame RGB captures for the specified 100-object workload at 1280x720. The 11 reference CTests passed. The short timing runs were functional checks, not a framework ranking. See `suite_reference/VALIDATION.md`.
- **Village with two windows (2026-10-19):** Both windows must submit a complete scene before sampling. 347 recorded draws per window means 694 per application frame in dual mode, not twice the frame rate. The measured interval is CPU-side `on_frame_done` cadence. See `docs/VILLAGE_UPDATE_WAIT.md` for one-/two-window runs and CPU accounting.
- **Backend resource lifetime (2026-10-20):** `02_dynamic_geometry --smoke --geometry-lifecycle` reconfigures geometry while the shader remains configured, then unlinks, releases and reattaches geometry. Recorded GL4 and dual-backend checks completed with empty Motor dumps; this is lifecycle evidence, not pixel validation. See `docs/results/geometry-lifecycle-2026-10-20/summary.md`.
- **GL4 render cache (2026-10-24):** On the i7-6700 / RTX 2060, 5,000 direct cube draws went from 16.19 to 7.27 ms median frame interval, while Village went from 3.67 to 3.70 ms (no stable gain). Same-machine Release A/B, three runs per variant, not GPU timings. See `docs/D3D11_ASYNC_RENDERING.md` for revisions, p95s and limitations. Do not compare these figures directly with the older raylib table below.

### Reproducing bounds and culling checks

From a configured Release build with tests enabled and the corresponding targets built:

```powershell
ctest --test-dir build -C Release -R "scene_bounds_bubble_up|graphics_culling_stress_cpu|graphics_shadow_camera_fit_cpu" --output-on-failure
```

For an interactive comparison, run `27_frustum_intersections --stress --objects 10000 --gl-only --no-vsync`.
Pause the camera, disable debug bounds, and compare no culling, per-object AABBs
and hierarchical AABBs on the same pose. Both views use the same visible IDs:
6,086 retained cubes means 12,172 cube draw commands **per window across both
views**, excluding debug/UI. It is not a GPU draw count or an FPS guarantee.
With animation enabled, the transform/bounds visitor traverses the graph
again; static-scene culling time does not measure that work. The CPU-only check
compares visible IDs without drawing. See `suite_graphics/27_frustum_intersections.md`.

## D3D11 state restoration (observed 2026-10-06)

**Historical finding; not re-tested on current Motor:** GL4 restores depth after the nested background
state in `08_render_to_texture`; D3D11 instead renders the cubes without correct
occlusion. `--still` makes the comparison reproducible. `--explicit-state`, or
the corresponding checkbox, reapplies the cube state and yields correct D3D11
occlusion in the inspected original-mode image.

The inspected D3D11 `handle_render_state(size_t, size_t)` removes a stack entry
into `old`, replaces its state description with the restore delta and passes it
to the popped-state handler. That handler binds `old.depth_stencil_state`, still
the removed entry's API object. In this test that is the depth-disabled state,
not the underlying scene state. The blend/rasterizer branches use the same style
of removed-entry handles and warrant review; separate pixel regressions for those
were not performed.

See `platform/graphics/d3d/d3d11.cpp`, the popped depth-state branch near line 1615
and its caller near line 1773 in the inspected tree. Line numbers may change.
The explicit-state switch is a diagnostic reference, not a fix for general stack
restoration. Marker orientation was correct on both backends. All resize/effect
combinations were not individually verified visually.

## Benchmark method

`05_scene_benchmark` measures frame intervals between `on_graphics` calls plus
CPU-side sync, transform and render-preparation durations. Frame intervals include
backend synchronization, scheduling and presentation effects. They are NOT GPU
timestamp measurements or a direct measure of shader cost.

The direct path removes the scene graph and lights, but also changes variable-set
count and update behavior. It is a lower-level baseline, not an isolated visitor
benchmark. The grid keeps objects visible as their count grows; pixel cost is
not constant per object. See the sample's own documentation for the workload.

Example from the AI-suite root:

```powershell
cmake --build build --config Release --target 05_scene_benchmark --parallel 4
./suite_graphics/run_scene_benchmark.ps1 -Backends d3d -RenderPath direct -Lights 0 -Objects 1000,5000 -Warmup 120 -Frames 300
./suite_graphics/run_scene_benchmark.ps1 -Backends d3d -RenderPath scene -Lights 2 -Objects 1000 -Warmup 120 -Frames 300
```

The runner writes environment metadata, stdout/stderr and CSV into timestamped
`build/benchmark-results` folders. Run cases sequentially, keep other workloads
quiet and repeat measurements before attributing a small difference to a change.

### D3D11 indirection follow-up (2026-10-06)

Release measurements on the existing i7-6700 / RTX 2060 machine; median application
frame intervals in milliseconds, one run per case:

| Workload | Earlier run | 2026-10-06 follow-up |
| --- | ---: | ---: |
| Direct, 1000 objects, no lights | 8.99 | 10.09 |
| Direct, 5000 objects, no lights | 194.97 | 191.41 |
| Scene, 1000 objects, two lights | 59.53 | 61.72 |

The follow-up used 120 warmup and 300 measured frames. The earlier 5000-object
case used 30 warmup frames; the other earlier cases used 120. These are historical
single runs under desktop conditions, not a controlled before/after experiment.
They do not demonstrate a clear performance improvement or regression.

Follow-up logs: `20261006-212321-417` (direct) and `20261006-212502-972` (scene).
All three runs completed with exit 0 and empty Motor memory dumps. Sparse-set
tests in eager/dynamic mode and the D3D11 reconfigure/texture smoke also passed
their lifecycle checks; no new pixel comparison was performed for that review.

At this stage, ID lookup used direct indirection, but the inspected D3D11 update and draw
paths still scan the complete constant-buffer arrays and filter by varset ID.
Texture paths also retain full scans. Thus direct ID lookup alone does not remove
the work that grows with draws times stored sets. This is a code-level scaling
observation, not a measured attribution of every millisecond.

A focused next optimization identified in that review was to retain per-set ranges for the VS/GS/PS constant
buffer arrays and relevant texture arrays, then visit only those ranges during
update/bind/unbind. Keep shader stages separate and handle empty ranges. Do not
assume the dense variable-set index is also a constant-buffer index: a set may
contribute zero, one or several buffers per stage.

### D3D11 constant-buffer ranges (2026-10-07)

The updated backend stores separate `[begin, end)` constant-buffer ranges for
each variable-set ID and shader stage. Data update and constant-buffer
bind/unbind now visit the selected set's ranges instead of scanning all sets.
The two pixel-stage accesses identified during review were corrected to use
`_cbuffers_ps` before rebuilding and measuring. Texture scans are a separate path;
this change does not imply that all variable-related searches were removed.

The Release benchmark was rebuilt with the current local engine edits. Tests ran
sequentially on the same i7-6700 / RTX 2060 machine (driver 32.0.15.9621), with
120 warmup frames, 300 measured frames and two fresh-process runs per case.
The table reports the minimum and maximum of the two **per-run frame medians**,
not individual-frame minima/maxima or confidence intervals. All values are ms.

| Workload | D3D11 | OpenGL4 |
| --- | ---: | ---: |
| Direct, 1000 objects, no lights | 3.708 - 3.799 | 8.701 - 9.807 |
| Direct, 5000 objects, no lights | 27.866 - 28.135 | 34.905 - 39.484 |
| Scene, 1000 objects, two lights | 15.949 - 15.995 | 18.867 - 20.611 |
| Scene, 5000 objects, two lights | 63.656 - 70.296 | 98.451 - 99.575 |

The direct cases use one variable set and one draw per object. The scene cases
use three sets per object (base plus two derived sets) and two draws per object.
Thus the largest scene case has 15000 variable sets and 10000 expected draw
submissions per frame. No instancing is used in this benchmark.

Compared with the 2026-10-06 D3D11 measurements above:

- Direct, 5000 objects: 191.408 ms to approximately 28 ms, about 6.8x lower
  median frame interval when expressed as the old/new ratio.
- Scene, 1000 objects and two lights: 61.717 ms to approximately 16 ms,
  an old/new ratio of about 3.9x.

The improvement is substantial and consistent across the two new repetitions.
However, this is a historical comparison under desktop conditions, not an
isolated A/B test of only the range change. It does not establish GPU time or
attribute the entire improvement to one code change. GL4 results remain roughly
in the range of the previous post-indirection measurements.

All 16 runs completed successfully with empty Motor memory-manager dumps and
empty stderr files. GL4 still logged the known `wglMakeCurrent(00)` shutdown
diagnostic. No new visual/pixel verification was performed during these runs.
No engine source was changed by the benchmark run.

Full CSV data, including p95 and CPU callback timings, plus stdout/stderr and
environment metadata are retained under `motor_ai_suites/build/benchmark-results`:

- `20261007-100608-553/results.csv`: direct path, both backends, two repetitions.
- `20261007-100741-225/results.csv`: scene/two-light path, both backends, two repetitions.

Commands used after the Release build:

```powershell
./suite_graphics/run_scene_benchmark.ps1 -RenderPath direct -Lights 0 -Objects 1000,5000 -Backends d3d,gl -Warmup 120 -Frames 300 -Repeats 2
./suite_graphics/run_scene_benchmark.ps1 -RenderPath scene -Lights 2 -Objects 1000,5000 -Backends d3d,gl -Warmup 120 -Frames 300 -Repeats 2
```

## Framework comparison

### Native raylib comparison (2026-10-12)

The AI suite now includes an optional native `00_raylib_benchmark` executable,
linked directly to raylib/GLFW in the main solution. Enable `MOTOR_AI_BUILD_RAYLIB`.
There are no nested external-framework builds or utility launchers.

The comparison uses `05_scene_benchmark --backend gl --path direct --lights 0`:
one unlit indexed draw per cube, no instancing, scene visitors or postprocessing.
Raylib uses the same Motor transform math. Two raylib variants distinguish a
combined MVP uniform from three separate world/view/projection uniforms.

Windows x64 Release, i7-6700 / RTX 2060, driver 32.0.15.9621. Motor revision:
`cc4c402daf10b05404c1e158f15beb2449447330`; raylib revision:
`fdc8b37391b52fdc8cc62af37d02235c9ec59daa`. All windows were checked for 1280x720
client size and 144 DPI. The benchmark targets use PerMonitor DPI manifests;
the runner corrects outer-window size at startup when needed.

27 sequential runs: three variants, three object counts, three fresh-process
repeats; 180 warmup and 600 measured intervals each. Variant order rotates between
repetitions. Values below are medians of three run medians in milliseconds:

| Objects / draws | Motor GL4 | Raylib: three matrices | Raylib: MVP |
| --- | ---: | ---: | ---: |
| 100 | 2.174 | 0.713 | 0.806 |
| 1000 | 10.315 | 3.942 | 4.150 |
| 5000 | 46.840 | 22.599 | 20.586 |

**Important: Motor's GL4 baseline includes an unconditional per-frame glFinish.**
The Windows raylib path does not. These are application frame-start intervals,
not equal GPU-completion policies or GPU timestamp measurements. The later
finish-on/off experiment is separate; this table remains the original baseline.

Desktop/browser load remained present. At 5000 objects, Motor's run medians ranged
from 45.153 to 59.711 ms; raylib's three-matrix variant ranged from 21.049 to
22.603 ms. This supports a workload-specific gap, not a general engine ranking.
Motor's transform updates alone took about 0.019 / 0.209 / 1.122 ms. Its frontend
recording timings are not comparable to raylib's API-execution/presentation phase.

All runs exited with code 0. The nine Motor runs had empty memory-manager dumps;
the known WGL shutdown diagnostic remained. The two raylib variants produced
identical separately captured first-frame images. Draw counts were inferred from
the application loops, not independently verified by a GPU capture.

Reproduce from the AI-suite root after building both Release executables:

```powershell
./suite_raylib/run_comparison.ps1 -BuildDirectory ./build -Objects 100,1000,5000 -Warmup 180 -Frames 600 -Repeats 3
```

Full results, run ranges, raw CSV and environment/executable hashes are in
`motor_ai_suites/suite_raylib/RESULTS.md` and `suite_raylib/results/2026-10-12*`.
Earlier multi-framework measurements remain archived separately; do not mix their
different adapters, DPI setup and measurement conditions into this series.

### GL4 frame-end synchronization

The original `gl4_backend::pimpl::end_frame` in `platform/graphics/gl/gl4.cpp`
called `glFlush`, then `glFinish`, then popped its state and notified the support
thread. GL4 now omits only `glFinish`; `glFlush` and the remaining sequence stay.
The Windows carrier swaps buffers afterwards. ES3 retains its flush/finish pair.

`glFinish` waits on the calling thread for earlier commands in that context to
complete, limiting overlap between CPU submission and GPU execution across frames.
`glFlush` does not wait for completion. Normal rendering should not need a blanket
GPU drain every frame. See [Khronos synchronization](https://wikis.khronos.org/opengl/Synchronization).

The follow-up compares a saved finish-on runtime with the rebuilt finish-off
runtime. Reconfigure/release, repeated support-thread shader compilation,
transform feedback, RTT and window close/reopen smoke tests passed. This is not
pixel validation or proof that every shared-context race is excluded. Where
completion is genuinely required, use an explicit scoped mechanism such as
[GL sync objects](https://wikis.khronos.org/opengl/Sync_Object).

This does not remove the CPU-side borrowed-resource lifetime contract.
`render_engine::execute_frame` hands its command storage back before `render_end`.
The frontend's `fence` is a command-list/cancellation callback, not a GPU fence.
Do not treat either as proof of GPU completion. Also audit cross-context resource
handoffs separately; a frame-end finish is not a general shared-context protocol.

The source change is one deleted GL4 call. The full A/B report, saved measurements,
reproduction steps and regression limits are in `motor_ai_suites/suite_raylib/GLFINISH.md`.

36 sequential A/B/raylib runs, using the same workload and settings as above.
Only `motor_platform.dll` differed between Motor runtimes; benchmark EXEs and
other saved DLLs were identical. Medians of three run medians, milliseconds:

| Objects / draws | Motor finish on | Motor finish off | Raylib: three matrices | Raylib: MVP |
| --- | ---: | ---: | ---: | ---: |
| 100 | 2.053 | 1.881 | 0.771 | 0.922 |
| 1000 | 10.424 | 9.632 | 4.809 | 4.005 |
| 5000 | 44.585 | 44.899 | 20.686 | 19.558 |

Finish-off intervals were 8.4% / 7.6% lower at 100 / 1000 objects; at 5000 they
were effectively unchanged (+0.7%). Run ranges overlap, so these are descriptive
results, not guaranteed speedups. At 5000, finish-on ranged from 44.168-47.934 ms
and finish-off from 41.245-49.301 ms. Desktop load was not isolated. The raylib gap
remains; glFinish alone does not explain it. GPU timing and CPU backend profiling
are still needed. Variable-set snapshotting/CPU synchronization were not changed.

36/36 benchmark runs and 7/7 lifecycle smoke runs exited with code 0; Motor's
memory dumps were empty. Smoke coverage includes GL-only window close/reopen
(`01_window_lifecycle --smoke --gl-only`), shared scenes, repeated shader compilation,
reconfigure/release, RTT resize and transform feedback. No automated pixel validation
or Linux/NUC rerun was performed. WGL teardown diagnostics remained; dual-backend
tests also logged D3D11 GetClientRect failures during closure without failing.

## Related pages

- [Application Layer](Application-Layer): callback order and window lifetime.
- [Graphics System](Graphics-System): resources, state-set selection and pass order.
- [Motor Shading Language](Motor-Shading-Language): bindings and cross-backend shader source.
- [Memory Management](Memory-Management): ownership and the scope of diagnostics.
