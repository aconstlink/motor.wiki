# Graphics System

Motor separates application-side graphics descriptions from backend resources and
their execution. This page covers rendering, variable updates, lifecycle and
multi-window use together. Originally reviewed against `7df14a7` (2026-10-01).
Refined on 2026-10-06 against `1624355` and the local AI-suite working tree,
including uncommitted backend changes. Dated observations are kept in
[Testing and Performance](Testing-and-Performance).

## Objects, frontend and backend

The application creates objects such as geometry, MSL shaders, textures and render
states. These are not direct OpenGL handles. A frontend records operations for its
associated backend; the backend realizes and uses the corresponding API resources.

```text
Application objects and values
          |
          v
Frontend: recorded graphics operations
          |
          v
Backend: API resources and rendering
```

Constructing a graphics object and configuring it for a backend are distinct
steps. This allows preparation before rendering and avoids requiring every
application-side construction call to execute in a graphics context.

## Lifecycle

| Operation | Purpose |
| --- | --- |
| Construct | Describe the application-side object and its data. |
| Configure | Establish its backend representation. |
| Update | Synchronize supported changes with the backend. |
| Render | Draw using the configured resources and selected data. |
| Release | Tear down backend resources; ownership handling depends on overload. |

Recording a call does not imply that the backend has already executed it. Maintain
the required lifetime of objects and values until their queued use has completed.
The backend ID identifies backend-specific realization, rather than a scene node
having to know window IDs.

Dynamic geometry links and variable sets have dedicated update paths. Do not
assume that changing an application-side object automatically rebuilds every
backend association without the corresponding synchronization operation.

## Application callbacks

`on_graphics` is the common graphics preparation callback before per-window
rendering. `on_render` receives the window ID, its frontend and render data.
Common changes can be prepared once, while backend-specific operations are
issued through the appropriate frontend. `on_event` exposes window events; it is
not a required place to initialize geometry or shader variables.

This callback fragment assumes `_geometry` and `_shader` have already been built,
and the shader's variable set at index zero has been populated:

```cpp
void_t on_first_frame( window_id_t const,
    motor::graphics::gen4::frontend_ptr_t fe,
    render_data_in_t ) noexcept override
{
    fe->configure<motor::graphics::geometry_object_t>( &_geometry ) ;
    fe->configure<motor::graphics::msl_object_t>( _shader ) ;
}

void_t on_render( window_id_t const,
    motor::graphics::gen4::frontend_ptr_t fe,
    render_data_in_t ) noexcept override
{
    auto const status = fe->decode( _shader ) ;
    if( status.first != motor::graphics::object_state::ready ) return ;
    if( status.second != motor::graphics::result::ok ) return ;

    motor::graphics::gen4::backend_t::render_detail_t detail ;
    detail.varset = 0 ;
    fe->render( _shader, detail ) ;
}

void_t on_last_frame( window_id_t const,
    motor::graphics::gen4::frontend_ptr_t fe,
    render_data_in_t ) noexcept override
{
    fe->release<motor::graphics::msl_object_t>( _shader ) ;
    fe->release<motor::graphics::geometry_object_t>( &_geometry ) ;
}
```

This version borrows the objects. Their owner releases CPU-side ownership only
after all outstanding backend uses are finished. It demonstrates initialization
order, not a guarantee that asynchronous shader compilation always completes
immediately. Compilation-dependent applications must observe readiness/results.
This small fragment skips drawing on failure; a real application should report
the failed resource and provide a retry or shutdown path. Pipelines with more
resources must check their relevant dependencies too.

The carrier takes the release path *instead of* calling `on_render` and
`on_tool` for a closing window. For the multi-window order and shutdown
semantics see [Application Layer](Application-Layer).

The complete `motor_ai_suites/suite_graphics/00_triangle.cpp` contains geometry,
MSL, window setup and lifecycle handling. The callback above is an API fragment,
not a standalone application.

## Shaders and variable sets

An `msl_object` associates shader code, geometry links and variable sets. The
application selects the appropriate geometry/variable-set indices for a draw.
MSL generators supply backend-specific shader source; the application does not
need to maintain a separate GLSL/HLSL version for this path.

For a compatible shader variable named `color`, the application-side setup is:

```cpp
auto variables = motor::shared( motor::graphics::variable_set_t() ) ;
auto * color = variables->data_variable<motor::math::vec4f_t>( "color" ) ;
color->set( motor::math::vec4f_t( 1.0f, 0.6f, 0.2f, 1.0f ) ) ;
shader->add_variable_set( motor::move( variables ) ) ;
```

`shader` denotes the already owned MSL object. `color` is borrowed from the set;
keep it only for the set/variable's valid lifetime. Later updates call `color->set`
at the appropriate synchronized preparation point. This changes application-side
data, not an immediate `glUniform` call. See [Variable Bridges](Variable-Bridges)
for connecting these values to Wire.

### IDs and multiple draws

Keep the ID returned by `add_variable_set` and pass it as `detail.varset`.
It is a public selection ID, not the position of a packed backend array. Dropped
sets can leave holes, and dynamically added sets may first be drawn in a different
order from their IDs. The shared-scene regression deliberately uses IDs `0, 2, 3`
and draw order `3, 0, 2`.

One shared MSL object can therefore render the same geometry with several sets
of per-object values. Sharing the shader does not require duplicating its source
or compiling one MSL object per object. Distinct cameras or lights may require
distinct sets while the corresponding commands are outstanding.

Texture variables also select resources by name. In the reconfigure sample,
changing a texture variable between two configured checkerboard images does
not require recompiling the shader or reconfiguring the MSL object. Resource
creation, texture selection and shader-source changes are different operations.

## Scene-side multi-pass data

For multi-pass rendering, motor separates the reusable shader and geometry from
the values needed by each draw. An `msl_set_component` selects an `msl_component`
by pass ID, for example the component for a light pass. That component references
an `msl_object` and maintains a base `render_data_set` plus temporary sub-sets in
`_sub_sets[render_id]`.

The following example uses one camera and two lights. Both visitor traversals
select the same light-pass component and geometry, but use separate render data
sets. This describes the scene-side implementation reviewed on 2026-10-29.

```mermaid
flowchart TD
    SET["msl_set_component"] -->|"Pass ID selects"| COMP

    subgraph COMP["msl_component for the light pass"]
        BASE["Base render_data_set<br/>Material values, world transform, inputs"]
        OUT["wire_variable_output_bridge"]
        S1["render_data_set for render_id 1<br/>Input bridge + bindings + variable set A"]
        S2["render_data_set for render_id 2<br/>Input bridge + bindings + variable set B"]

        BASE -->|"Read base values"| OUT
        OUT -->|"Copy values"| S1
        OUT -->|"Copy values"| S2
    end

    COMP -->|"References"| MSL["graphics::msl_object<br/>Contains a render_object"]

    V1["Visitor traversal 1<br/>Camera K + light L1"]
    V2["Visitor traversal 2<br/>Camera K + light L2"]
    V1 -->|"Set camera and light values"| S1
    V2 -->|"Set camera and light values"| S2

    S1 -->|"Graphics variable-set ID A"| D1["Draw 1<br/>msl + geometry + set A"]
    S2 -->|"Graphics variable-set ID B"| D2["Draw 2<br/>msl + geometry + set B"]
    MSL --> D1
    MSL --> D2
```

### Three different IDs

| ID | Selects | Scope |
| --- | --- | --- |
| Pass ID | The `msl_component` to use, such as a light or depth pass. | Entries of an `msl_set_component`. |
| `render_id` | A temporary `render_data_set` for a particular traversal. | `_sub_sets` of each selected `msl_component`. |
| Graphics variable-set ID | The actual variable set passed to the draw as `detail.varset`. | The variable-set pool of the referenced `msl_object` / internal `render_object`. |

These IDs are not interchangeable. A visitor can carry the same `render_id`
across the scene, while each component resolves it to its own graphics
variable-set ID. The render ID is not a persistent light identity: it identifies
the data slot used for that traversal. Draws requiring different camera or light
values must use separate slots while those values are still needed.

### Preparing each light draw

1. `render_update(render_id, camera)` refreshes the base bindings and pulls base
   values into the output bridge.
2. If the sub-set does not exist yet, `ensure_render_data` allocates a graphics
   variable set, initializes it from the base set and establishes its bindings.
   `connect_output_to_input` connects matching base output and sub-set input slots.
3. The sub-set input bridge runs `exchange_and_push()` to transfer the base values
   into its shader variables. The component then writes the camera values for this
   traversal and returns the graphics variable-set ID.
4. `light_pass_render_visitor` writes the current light's color, intensity and
   transformed direction or position, followed by any shadow data.
5. The visitor records a draw with the shared `msl_object`, the component's
   geometry-link ID and the returned variable-set ID.

The order matters: transfer base values first, then write the camera/light values
specific to this draw. Another camera uses another render data slot in the same
way; it does not require another copy of the shader merely to change its values.
Different shader logic can still be selected through a different pass component.

### Ownership and rebuilding

Each sub-set has a **full graphics variable set**, not a variable-set view and
not borrowed variable pointers into the base set. The bridges copy values. The
scene `render_data_set` and the internal `render_object` hold shared references
to that same sub-set's graphics variable set.

Sub-sets are temporary, reusable implementation data rather than permanent
application-owned material sets. On a successful compilation-listener update,
the component drops and clears the existing sub-sets, refreshes the base bindings
and output bridge, and rebuilds the required sub-sets on later traversals.

This keeps the multi-pass grouping in the scene layer while using the existing
graphics draw interface: one msl object, one geometry selection and one
variable-set selection per draw. Render targets, blending and pass order remain
the surrounding pipeline's responsibility.

See [Scene Graph](Scene-Graph) for visitor orchestration and
[Variable Bridges](Variable-Bridges) for typed value transfer. Implementation:
`scene/component/graphics/msl_component.*`,
`scene/component/graphics/render_data_set.hpp` and
`scene/visitor/graphics/light_pass_render_visitor.cpp`.

## Frame-wise data lifetime

The application prepares a frame rather than explicitly submitting an independent
snapshot after every draw. If multiple recorded draws need different values, those
values must remain independently available until consumption. Repeatedly changing
one variable set does not establish distinct immutable values for earlier draws.

The current implementation must not be described as having a complete immutable
frame snapshot: backends still retain/use variable sets. Respect the existing
synchronization and keep data stable while consumed. Moving all required values
into backend-owned frame snapshots is a possible later implementation change,
not a requirement already satisfied by recording a render call.

## Render states and targets

Backend frame defaults establish render states at the start of a frame. A separate
state object is needed when the application wants different settings, not merely
because a draw occurs. Geometry winding and depth values must match those defaults.

Explicit state objects can be configured and selected with frontend push/pop
operations. Shadow, production and debug rendering can need different viewport,
culling, depth and blend settings. A default clear should not be assumed to match
every offscreen target or multipass workflow.

### Multiple state sets in one object

A `state_object` is already a collection of state sets. `add_render_state_set`
appends a set; the second argument of `frontend::push` selects its zero-based
index and defaults to zero:

```cpp
motor::graphics::state_object_t states( "pass_states" ) ;
states.add_render_state_set( scene_states ) ; // index 0
states.add_render_state_set( post_states ) ;  // index 1

fe->configure<motor::graphics::state_object_t>( &states ) ;
// After successful configuration:
fe->push( &states, 1 ) ;
// Record draws using the selected state.
fe->pop( motor::graphics::gen4::backend::pop_type::render_state ) ;
```

`scene_states` and `post_states` are populated `render_state_sets_t` values.
The object must outlive its queued uses; this is a fragment, not a complete scope
or ownership example. GL4 and D3D11 both select the requested entry. Entries are
not executed sequentially and selecting a state set does not select a shader.

State sets describe changes: `do_change` determines which categories override
the surrounding state, while `ss.do_activate` enables/disables the corresponding
feature. A nested fullscreen pass may disable depth and leave the outer viewport
unchanged. `pop` is intended to restore the surrounding state without repeating
its clear operation. The current D3D11 restoration issue is documented under
[Testing and Performance](Testing-and-Performance#d3d11-state-restoration).

The tested path creates all entries before `configure`. Do not assume that
appending an entry afterward automatically extends the backend's stored list.

Framebuffer objects provide offscreen targets for pipelines such as shadow maps,
HDR, bloom, tone mapping and AA. Their ordering and shader logic remain the
pipeline's responsibility; possessing framebuffer support does not automatically
enable these effects.

### Render to texture

Framebuffer construction, before per-backend configuration:

```cpp
motor::graphics::framebuffer_object_t framebuffer( "scene_target" ) ;
framebuffer.set_target( motor::graphics::color_target_type::rgba_uint_8 )
    .set_target( motor::graphics::depth_stencil_target_type::depth32 )
    .resize( 640, 480 ) ;

// In the post shader's variable set:
variables->texture_variable( "u_scene" )->set( "scene_target.0" ) ;
```

The color attachment is addressed by `<framebuffer-name>.0`; the depth attachment
uses `<framebuffer-name>.depth`. The post shader samples the color attachment with
`rt_texture`, not an additional application-side UV flip. Configure the target
before the MSL object that references its attachments.

For already configured objects, the pass order is:

```cpp
fe->use( &framebuffer ) ;
fe->push( &scene_states ) ; // target viewport, clear and depth state
fe->render( scene_shader, scene_detail ) ;
fe->pop( motor::graphics::gen4::backend::pop_type::render_state ) ;
fe->unuse( motor::graphics::gen4::backend::unuse_type::framebuffer ) ;

fe->push( &post_states ) ; // depth disabled, no clear
fe->render( post_shader, post_detail ) ;
fe->pop( motor::graphics::gen4::backend::pop_type::render_state ) ;
```

Here `scene_states`/`post_states` denote state objects, and the detail values are
`backend_t::render_detail_t`. Balance state pushes/pops and restore the window
target before presenting. Do not sample an attachment while writing that same
attachment in the same pass.

The RTT sample reconfigures the shared framebuffer for three fixed resolutions
while retaining the texture name and shaders. Each backend receives that change.
The smoke test exercises the command/resource path; visual correctness after
every resize is a separate check.

### Camera values

Use `motor::gfx::generic_camera_t` to build view/projection matrices rather than
duplicating camera math in applications:

```cpp
camera.make_orthographic( 6.4f, 4.8f, 0.1f, 10.0f ) ;
camera.look_at( motor::math::vec3f_t( 0.0f, 0.0f, 8.0f ),
    motor::math::vec3f_t( 0.0f, 1.0f, 0.0f ), motor::math::vec3f_t( 0.0f ) ) ;
variables->data_variable<motor::math::mat4f_t>( "u_view" )->set( camera.get_view_matrix() ) ;
variables->data_variable<motor::math::mat4f_t>( "u_proj" )->set( camera.get_proj_matrix() ) ;
```

For multiple cameras, retain the appropriate values per view. The same scene can
share geometry and shaders without sharing camera-specific mutable data. Some
tests supply an ordinary `u_view_projection` variable computed on the CPU; this
is not a built-in combined-matrix binding. See [MSL](Motor-Shading-Language).

## Multiple windows and backends

An application can use the same application-side descriptions with different
frontends, for example GL4 and D3D11 windows. Each backend requires its own resource
configuration. Opening another window does not mean its backend is already ready
because another window rendered the object successfully.

Prepare common data once where appropriate; use per-view/per-render values when
cameras or lights differ. Keep shared objects alive until every backend has
finished using them. For the final owning reference, the frontend also provides:

```cpp
fe->release( motor::move( shader ) ) ;
```

On normal command execution this releases the backend resource and then the
transferred managed reference. It is not a GPU fence, nor a reason to move away
the last owner while another window still needs it. Cancellation and rejected
operations require explicit lifecycle handling. See [Memory Management](Memory-Management).

## Related pages and source

- [Scene Graph](Scene-Graph): components and visitors coordinate these operations.
- [Variable Bridges](Variable-Bridges): typed value transfer.
- [Motor Shading Language](Motor-Shading-Language): existing language notes.
- [Testing and Performance](Testing-and-Performance): sample selection, measured
  behavior, regression findings and limits of smoke tests.
- Source: `application/app.h`, `graphics/frontend/gen4/frontend.hpp`,
  `graphics/object/msl_object.*`, `graphics/object/render_object.*` and backend code.
