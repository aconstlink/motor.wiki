# Testing and Performance

This page collects practical findings from `motor_ai_suites`, not a promise of
complete backend conformance. Observations below are dated 2026-10-06 and used
the local engine working tree, including uncommitted GL4/D3D11 changes. They
cannot be reproduced from a commit ID alone. The later source review used HEAD
`1624355` plus local edits; engine code was not changed for this documentation.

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

## D3D11 state restoration

**Observed, not fixed by the test:** GL4 restores depth after the nested background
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

### D3D11 indirection follow-up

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

The ID lookup now uses direct indirection, but the inspected D3D11 update and draw
paths still scan the complete constant-buffer arrays and filter by varset ID.
Texture paths also retain full scans. Thus direct ID lookup alone does not remove
the work that grows with draws times stored sets. This is a code-level scaling
observation, not a measured attribution of every millisecond.

A focused next optimization is to retain per-set ranges for the VS/GS/PS constant
buffer arrays and relevant texture arrays, then visit only those ranges during
update/bind/unbind. Keep shader stages separate and handle empty ranges. Do not
assume the dense variable-set index is also a constant-buffer index: a set may
contribute zero, one or several buffers per stage.

## Related pages

- [Application Layer](Application-Layer): callback order and window lifetime.
- [Graphics System](Graphics-System): resources, state-set selection and pass order.
- [Motor Shading Language](Motor-Shading-Language): bindings and cross-backend shader source.
- [Memory Management](Memory-Management): ownership and the scope of diagnostics.
