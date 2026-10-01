# Graphics System

Motor separates application-side graphics descriptions from backend resources and
their execution. This page covers rendering, variable updates, lifecycle and
multi-window use together. Reviewed against `7df14a7` (2026-10-01).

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
void_t on_render( window_id_t const,
    motor::graphics::gen4::frontend_ptr_t fe,
    render_data_in_t data ) noexcept override
{
    if( data.first_frame )
    {
        fe->configure( &_geometry ) ;
        fe->configure( _shader ) ;
    }
    if( data.last_frame )
    {
        fe->release( _shader ) ;
        fe->release( &_geometry ) ;
        return ;
    }

    motor::graphics::gen4::backend_t::render_detail_t detail ;
    detail.varset = 0 ;
    fe->render( _shader, detail ) ;
}
```

This version borrows the objects. Their owner releases CPU-side ownership only
after all outstanding backend uses are finished. It demonstrates initialization
order, not a guarantee that asynchronous shader compilation always completes
immediately. Compilation-dependent applications must observe readiness/results.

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

Framebuffer objects provide offscreen targets for pipelines such as shadow maps,
HDR, bloom, tone mapping and AA. Their ordering and shader logic remain the
pipeline's responsibility; possessing framebuffer support does not automatically
enable these effects.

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
- Source: `application/app.h`, `graphics/frontend/gen4/frontend.hpp`,
  `graphics/object/msl_object.*`, `graphics/object/render_object.*` and backend code.
