# Motor Wiki

Architecture, usage and design notes for the Motor engine.

## Start Here

- [Application Layer](Application-Layer): callbacks, shared updates, window
  lifecycle, per-window rendering and tools.
- [Memory Management](Memory-Management): explicit ownership, borrowing, sharing,
  transfer, asynchronous lifetimes and memory tracking. Updated 2026-10-01.
- [Wire System](Wire-System): typed slots, value propagation and execution flow.
- [Variable Bridges](Variable-Bridges): transfer graphics values through Wire.
- [Graphics System](Graphics-System): rendering lifecycle, variables, states,
  asynchronous execution and multiple windows/backends on one page.
- [Scene Graph](Scene-Graph): nodes, components, synchronization and visitors.

The pages above were reviewed against Motor `7df14a7` on 2026-10-01. Examples are
small usage fragments; implementation-in-progress is identified explicitly.

## Other Topics

These pages are existing notes and have not yet been reviewed for the current API:

- [Motor Shading Language](Motor-Shading-Language)
- [Format Layer](Format-Layer)
- [Platform Layer](Platform-Layer)
- [Thoughts and Ideas](Thoughts-and-Ideas)
