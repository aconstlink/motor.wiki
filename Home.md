# Motor Wiki

Architecture, usage and design notes for the Motor engine. 

The wiki is largely AI generated text. At some point it really gets it but at others it is writing a little bit too much and too much about the unimportant detail. I have to streamline more.

Anyways. I am reading all the docs myself before posting it and I find it helpful, although the text is really not very nicely formatted. I am working on that too.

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
- [Motor Shading Language](Motor-Shading-Language): shader syntax, semantic
  bindings, libraries, texture access, vertex pulling, compilation and scene integration.
- [Testing and Performance](Testing-and-Performance): practical sample guide,
  benchmark interpretation and dated regression findings.

Application, Graphics and selected MSL sections were refined on 2026-10-06 using
the local `1624355`-based working tree, including uncommitted backend changes.
The MSL foundation was reviewed against `072952a`; the other architecture pages
retain their 2026-10-01 review against `7df14a7`. Examples are usage fragments,
not standalone programs. Proposed APIs and dated test observations are kept
distinct from the implemented API.

## Other Topics

These pages are existing notes and have not yet been reviewed for the current API:

- [Format Layer](Format-Layer)
- [Platform Layer](Platform-Layer)
- [Thoughts and Ideas](Thoughts-and-Ideas)
