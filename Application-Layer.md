# Application Layer

The application layer connects application code to Motor's platform carrier,
windows, graphics frontends, input devices, audio and tools. Derive from
`motor::application::app` and override the callbacks needed by the application.
The default callbacks are empty; a sample does not need to implement every hook.

Callback declarations and dispatch checked on 2026-11-19 against the
`motor_suites/motor` checkout (`application/app.h` and `application/app.cpp`).
For test evidence see [Testing and Performance](Testing-and-Performance).

## Application and Carrier

The application contains user state and behavior. The platform carrier runs the
application lifecycle and supplies the platform services. Applications normally
create a carrier through `motor::platform::global_t::create_carrier(...)` and
run it with `exec()`.

This separation keeps the application independent of the native window loop.
It does not require a scene graph: an application can use graphics objects
directly, or let a [Scene Graph](Scene-Graph) organize that work.

## Callback Responsibilities

| Callback | Responsibility |
| --- | --- |
| `on_init` | Initialize application state and request windows. |
| `on_event` | React to window messages, identified by window ID. |
| `on_device` | Process input devices and the `mouse_over_ui` indication. |
| `on_update` | Advance application state using the update timestep. |
| `on_audio` | Issue audio work through the provided audio frontend. |
| `on_profile` | Respond to the profiling update hook. |
| `on_graphics` | Prepare graphics data shared by all windows. |
| `on_first_frame` | Configure resources for this window's frontend before its first normal draw. |
| `on_render` | Record draws for one window, including its first normal frame, never its closing frame. |
| `on_tool` | Build the per-window ImGui interface. Return `true` to render it. |
| `on_last_frame` | Queue per-backend releases instead of drawing the closing window. |
| `on_frame_done` | Finish the application's graphics callback round. |
| `on_shutdown` | Clean up application-owned state during shutdown. |

`on_logic`, `on_physics` and `on_network` are also declared in the interface,
but the inspected `carrier_update` implementation does not invoke them. Their
presence in the header should not be interpreted as an active update phase.

## Update and Render Order

The current carrier update processes window messages, device input, application
updates, audio and profiling before attempting the graphics round. Individual
phases have their own readiness or timing conditions.

The graphics round has this order:

```text
on_graphics                         once, shared preparation
    for each window entering a Gen4 frame:
        if closing: on_last_frame   no draw or tools for this window
        otherwise:
            on_first_frame          first normal frame only
            on_render               also runs immediately after on_first_frame
            on_tool                 when tool processing is available
on_frame_done                       once, after the window loop
```

The application invokes these callbacks sequentially. Backend execution is
asynchronous; `on_render` records commands rather than completing GPU rendering
inside the callback. `on_frame_done` is therefore not a backend or GPU fence.

The current render readiness check waits until all tracked windows have a
frontend that can enter a frame. This is not an independent per-window update
loop: a window that is not ready can delay the shared graphics round.

`on_update` uses an interval and accumulated residual time. It can run multiple
times during one carrier update to catch up. Do not assume a one-to-one relation
between updates and rendered frames. The timing structures expose seconds,
milliseconds and microseconds through `sec_dt`, `milli_dt` and `micro_dt`.

## Shared Work Versus Window Work

Use `on_graphics` for work that should happen once before rendering all windows:
evaluating animation, synchronizing scene components, or updating common values.
Use `on_render` for work that depends on the supplied frontend or window, such
as backend configuration, render targets, viewport and camera-specific draws.

In particular, do not advance a shared animation once inside every `on_render`:
opening a second window would then advance it twice per graphics round.

The window ID identifies the destination at the application level. The frontend
selects the backend used by that destination. The same application can render
shared scene data through different backends without duplicating its simulation.
Backend resources still require configuration for each backend that uses them.

## Creating Windows

The following fragment belongs inside an application callback such as `on_init`:

```cpp
{
    motor::application::window_info_t info ;
    info.window_name = "Motor sample" ;
    info.x = 100 ;
    info.y = 100 ;
    info.w = 1280 ;
    info.h = 720 ;
    info.gen = motor::application::graphics_generation::gen4_gl4 ;

    auto const wid = this->create_window( info ) ;
    this->send_window_message( wid, []( auto & window )
    {
        window.send_message( motor::application::show_message( { true } ) ) ;
        window.send_message( motor::application::vsync_message_t( { true } ) ) ;
    } ) ;
}
```

On a supported platform, another window can request `gen4_d3d11` instead.
Window creation is queued; requesting a window is not equivalent to having a
fully initialized backend immediately. Windows can also be requested at runtime.

## Window Events

`on_event` receives a window ID and a `window_message_listener::state_vector`.
Check the corresponding change flag before interpreting a message, for example
`resize_changed`, `create_changed` or `close_changed`. Other messages include
visibility, fullscreen, vsync, cursor, mouse entry/exit and screen information.

These are window lifecycle and state notifications, not shader compilation
notifications. A created window does not imply that an asynchronously configured
shader is ready to render.

Calling `close()` requests application shutdown. Closing one window and closing
the entire application are separate decisions; an application may choose to
call `close()` in response to a particular window's close event.

## First Frame, Last Frame and Ownership

`on_first_frame`, `on_render` and `on_last_frame` take the same three arguments:
window ID, Gen4 frontend pointer and `render_data_in_t`. Render data contains
only `sec_dt`, `micro_dt` and `milli_dt`. To migrate an old sample, move its
graphics setup and teardown branches out of `on_render` into the respective
overrides; leave only draw work in `on_render`. This change does **not** apply
to audio: `audio_data::first_frame` still exists.

A close takes precedence even if the window never drew a normal frame. Do not
assume first-frame setup completed when releasing window-specific state.
Returning from the last-frame hook does not mean queued releases have executed.
See the [three overrides in the graphics example](Graphics-System#application-callbacks).

When a window closes, the application layer defers its removal to allow a final
render callback. During carrier shutdown it waits for render-engine command
processing to become available for cleanup before calling `on_shutdown` once.
Do not interpret this as a general guarantee of GPU completion or as a substitute
for the resource lifetime contract of individual frontend calls.

If several windows share a graphics object, releasing one backend's resource
must not prematurely destroy the application object still used by another
window. Keep the distinction between borrowed backend release and ownership
transfer explicit. See [Graphics System](Graphics-System) and
[Memory Management](Memory-Management) for the details.

Likewise, the callback order does not turn mutable variable sets into immutable
frame snapshots. Preserve their lifetime and respect the current asynchronous
data-access contract while backend work is pending.

## Runtime Changes Across Windows

A one-shot UI flag must not be consumed by the first `on_render` when every
backend needs the operation. For example, changing the dimensions of a shared
framebuffer requires configuring the new dimensions on each active backend.

The render-to-texture sample uses this pattern:

1. The UI stores the requested resolution, without mutating resources immediately.
2. `on_graphics` applies the accepted change once and advances an application revision.
3. Each window records which revision it has submitted for configuration.
4. Resource readiness is checked through that window's frontend before drawing.

The revision records application intent; it is not a substitute for backend
readiness or a completion fence. Do not change borrowed resource descriptions
again while pending commands still need them. The sample waits for the previous
configuration revision to settle and uses the application's frame synchronization.

On window reopening, reset the per-window bookkeeping. Existing CPU-side objects
can be reused, but a newly created backend still requires configuration. Keep
window-created notifications, resource-ready states and draw submissions distinct.

## Tools and Input

`on_tool` receives both the graphics frontend and the window's ImGui integration.
The application layer establishes the ImGui execution context around the
callback and renders its result when the callback returns `true`.

Tool processing follows `on_render` for that window. A UI edit therefore does
not precede the shared `on_graphics` phase of that same round. For predictable
behavior, store the requested change in application state and apply it at the
appropriate next update phase.

`on_device` exposes the mouse and keyboard devices together with
`mouse_over_ui`, allowing application input handling to account for the tool UI.

## Source References

Paths are relative to the Motor repository:

- `application/app.h`: callback interface, timing data and window API.
- `application/app.cpp`: callback scheduling, window queues and shutdown.
- `application/window/window_info.h`: window creation options.
- `application/window/window_message_listener.h`: window state messages.
- `platform/global.h`: platform carrier creation.

The `motor_ai_suites` repository contains direct-graphics examples:

- `suite_graphics/00_triangle.cpp`: basic application setup.
- `suite_graphics/03_shared_scene.cpp`: shared objects and secondary-window reopening.
- `suite_graphics/04_reconfigure.cpp`: explicit resource lifecycle states and UI requests.
- `suite_graphics/08_render_to_texture.cpp`: shared target revisions and multiple passes.

The fragment above was checked against the source API; it is not a standalone
application. See [Testing and Performance](Testing-and-Performance) for the scope
and limitations of these tests.
