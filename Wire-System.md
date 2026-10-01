# Wire System

Wire connects typed values and provides nodes for executable work. It can be used
without graphics or the scene graph. Reviewed against Motor `7df14a7` (2026-10-01).

## Values and connections

An `output_slot<T>` supplies a value to connected `input_slot<T>` objects. One
output can feed several inputs; an input has one source. Connection checks reject
incompatible slot types at runtime. This is not an implicit numeric conversion
system: use an explicit processing node when conversion or mixing is required.

Setting a value and distributing it are separate operations:

| Operation | Effect |
| --- | --- |
| Output `set_value(value)` | Changes the output and marks it changed. |
| Output `exchange()` | Propagates a pending changed value to connected inputs. |
| Output `set_and_exchange(value)` | Sets and propagates in one call. |
| Input `get_value()` | Reads the stored input value. |
| Input `has_changed()` | Inspects the change flag without resetting it. |
| Input `get_value_and_reset()` | Reads the value and clears the input change flag. |

Connecting an input also receives the output's current value. A later output
`set_value()` alone does not update that input. Each input has its own change flag.

## Example: one source, two receivers

This function illustrates the operations exercised by `suite_wire/00_wire_slots.cpp`
in motor_ai_suites. It is a focused example, not a complete application.

```cpp
#include <motor/wire/slot/input_slot.h>
#include <motor/wire/slot/output_slot.h>

void wire_example( motor::core::types::void_t )
{
    using input_t = motor::wire::input_slot<float> ;
    using output_t = motor::wire::output_slot<float> ;

    auto source = motor::shared( output_t( 1.0f ) ) ;
    auto a = motor::shared( input_t( 0.0f ) ) ;
    auto b = motor::shared( input_t( 0.0f ) ) ;

    a->connect( motor::share( source ) ) ;
    b->connect( motor::share( source ) ) ;
    // Both inputs now contain 1.0f.

    source->set_value( 2.0f ) ;
    // Inputs still contain 1.0f.
    source->exchange() ;
    // Both inputs now contain 2.0f.

    output_t::release( motor::move( source ) ) ;
    input_t::release( motor::move( a ) ) ;
    input_t::release( motor::move( b ) ) ;
}
```

Connections retain references. Use the slot-specific release functions to
disconnect before releasing the owner's reference. A generic reference decrement
alone is not a substitute for disconnecting a connected slot. Disconnecting does
not reset an input's last stored value.

## Slot sheets

Sheets group slots for discovery and connection. Named sheets allow lookup by
name, while callers can retain borrowed slot pointers for repeated access.
`borrow_by_cast<input_slot<T>>(name)` combines lookup with a checked cast.

`get_or_add(name, slot)` returns an owning reference. For an existing name and
matching dynamic type it preserves the existing slot. A different type replaces
and disconnects the old slot. Any borrowed pointer to the old slot must then be
reacquired. `borrow_or_add` has a borrowed-return contract instead.

Named slots provide convenient runtime discovery; they also carry name/storage
overhead. Wire nodes have slot-sheet policies so the representation need not be
the same for every use case.

## Data flow and execution flow

A slot connection specifies where a value goes. It does not, by itself, schedule
the computation producing that value.

Wire's `inode` associates executable work with a task and exposes `then(...)` for
execution dependencies. The concrete `node<slot_policy>` adds slot access. This
lets a controller evaluate data and publish its results as part of an explicitly
scheduled graph.

For example, animation tracks may produce translation, rotation and scale before
a transformation composer combines them. The composer must run after its required
producers, and consumers must run after publication. Dependency-independent work
can be scheduled concurrently, provided it does not race on shared mutable data.

A scene-tree parent relationship and a Wire execution dependency serve different
purposes. Neither should be assumed to establish the other automatically.

## Related pages and source

- [Variable Bridges](Variable-Bridges): connect slots to graphics variables.
- [Scene Graph](Scene-Graph): component synchronization and traversal.
- [Memory Management](Memory-Management): borrowed versus owned references.
- Source: `wire/slot/input_slot.h`, `wire/slot/output_slot.h`,
  `wire/slot/sheet.hpp`, `wire/node/node.h` and `wire/node/slot_sheet_policies.hpp`.
