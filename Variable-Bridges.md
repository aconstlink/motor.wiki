# Variable Bridges

Bridges connect the [Wire System](Wire-System) to graphics variable sets without
requiring the application to write one transfer function for every variable.
Reviewed against Motor `7df14a7` (2026-10-01).

## Two directions

| Bridge | Data direction | Operation |
| --- | --- | --- |
| `wire_variable_input_bridge` | Input slots to graphics variables | `pull_data()` |
| `wire_variable_output_bridge` | Graphics variables to output slots | `pull_data()` |
| Output bridge publication | Output slots to connected inputs | `exchange()` |

An output bridge pull does not itself publish to receivers. A receiver's input
slot changing also does not itself write the target graphics variable. These
explicit steps let the application control when values become visible.

## Example: transfer a graphics value to another set

This example follows the tested bridge-to-bridge path in
`motor_ai_suites/suite_wire/01_wire_bridges.cpp`. No graphics backend is required.

```cpp
#include <motor/graphics/variable/wire_variable_input_bridge.hpp>
#include <motor/graphics/variable/wire_variable_output_bridge.hpp>

void bridge_example( motor::core::types::void_t )
{
    using namespace motor::graphics ;
    auto base = motor::shared( variable_set_t() ) ;
    auto target = motor::shared( variable_set_t() ) ;
    auto * source_value = base->data_variable<float>( "intensity" ) ;
    auto * target_value = target->data_variable<float>( "intensity" ) ;
    source_value->set( 1.0f ) ;
    target_value->set( 0.0f ) ;

    wire_variable_output_bridge_t output( motor::move( base ) ) ;
    wire_variable_input_bridge_t input( motor::move( target ) ) ;
    auto * out = output.borrow_outputs()
        .borrow_by_cast<motor::wire::output_slot<float>>( "intensity" ) ;
    auto * in = input.borrow_inputs()
        .borrow_by_cast<motor::wire::input_slot<float>>( "intensity" ) ;

    if( out == nullptr || in == nullptr ) return ;
    if( !in->connect( motor::share( out ) ) ) return ;

    source_value->set( 4.0f ) ;
    output.pull_data() ;
    output.exchange() ;
    input.pull_data() ;
    // target_value->get() is now 4.0f.
}
```

Each bridge retains a reference to its variable set and clears its bindings and
slots during destruction. The raw variable pointers in the example are borrowed;
they are used only while their owning sets remain alive. Values are copied across
the connection. The two variable sets do not share individual variable objects.

## Creating and rebuilding bindings

Constructing a bridge with a variable set creates its bindings. Use
`update_bindings()` after changing the set's supported variables, or pass a new
owned set reference to `update_bindings(...)` to replace the source/target set.

The direction matters when rebinding the same name and type:

- Output bridge: the graphics variable supplies the output slot value.
- Input bridge: the existing input slot supplies the graphics variable value.

Existing same-type slots retain their connections. A type change replaces the
slot and disconnects its old connections; reconnect compatible endpoints and
reacquire borrowed slot pointers afterward. Do not keep borrowed graphics-variable
pointers after their former variable set has been released.

The input bridge can also create supported graphics variables from pre-existing
input slots. The output bridge does not perform that reverse creation step.
Binding discovery covers the supported types explicitly listed in the bridge
implementation; it is not arbitrary C++ object reflection.

Rebinding is not a general promise to prune every obsolete name. In the reviewed
implementation, an output slot absent from a replacement set can remain in its
sheet. Use explicit `clear()` when intentionally discarding the complete bridge
and its connections. Input-side cleanup must also be understood alongside its
slot-to-variable creation step.

## Frame ordering

For a base-to-render-set transfer, the intended order is:

1. Update the base graphics variables.
2. Pull and publish through the output bridge.
3. Pull receiving input bridges into their graphics variable sets.
4. Apply view/light-specific overrides for the render use.
5. Keep values stable for the renderer's required lifetime.

Bridges handle value transfer, not render-thread snapshots or frame synchronization.
Avoid a later base transfer overwriting values deliberately set by a render visitor.

## Related pages and source

- [Graphics System](Graphics-System): variable sets and asynchronous consumption.
- [Scene Graph](Scene-Graph): `msl_component` and render data integration.
- Source: `graphics/variable/wire_variable_input_bridge.hpp`,
  `graphics/variable/wire_variable_output_bridge.hpp` and `variable_set.hpp`.
