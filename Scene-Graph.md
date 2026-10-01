# Scene Graph

The scene graph combines domain objects, components and traversal into a usable
application-level structure. It coordinates lower-level libraries rather than
requiring those libraries to depend on the scene graph. Reviewed against Motor
`7df14a7` (2026-10-01).

## Nodes and components

`node` stores a parent link and components. Leaf nodes have no child collection;
groups manage child nodes. The group base exposes child management to derived
classes, rather than serving as a directly constructible generic root in examples.

Components give a node its capabilities: transformation, camera, light, shader,
render settings or application-specific behavior. The current `add_component<T>`
rejects an existing component matching `T` through its runtime type check. Do not
assume arbitrary duplicates of one component type are accepted.

For an existing node, component attachment and lookup look like this:

```cpp
#include <motor/scene/component/trafo3d_component.h>
#include <motor/scene/node/node.h>

void add_transform( motor::scene::node_ptr_t node )
{
    node->add_component(
        motor::shared( motor::scene::trafo3d_component_t() ) ) ;
    auto * transform = node->borrow_component<motor::scene::trafo3d_component_t>() ;
    // transform is borrowed; the node retains the component reference.
    (void) transform ;
}
```

`add_component` consumes the supplied reference, including releasing a rejected
duplicate. Components receive attachment/detachment lifecycle callbacks. Borrowed
component pointers are not independently owning handles and must not survive
removal without another lifetime guarantee.

## Component slots

`icomponent` supplies protected helpers to create input and output slots and retain
their references. Derived components expose the relevant slots through sheets.
The base destructor disconnects its registered slots before releasing them.

Slots are the connection interface; the component still owns the rules for
synchronizing them with its domain data. A camera component can adapt an existing
camera object without introducing Wire dependencies into the camera class itself.

`sync_inputs()` and `sync_outputs()` are virtual hooks accessed through the visitor
sync interface. The current `variable_update_visitor` calls `sync_inputs()` on each
component. It does not also perform an output-sync pass automatically.

## Update ordering

An application using animation-driven local transforms needs an explicit order:

1. Execute value-producing controllers and publish their output slots.
2. Synchronize component inputs into domain data.
3. Compute hierarchical transformations.
4. Collect/use cameras and lights with current transforms.
5. Prepare render variables and issue rendering operations.

This is a dependency order, not a claim that one built-in scheduler performs every
step automatically. The application/pipeline chooses the required traversals.

The following fragment runs the existing input-sync and transformation visitors
on an already constructed scene:

```cpp
#include <motor/scene/node/node.h>
#include <motor/scene/visitor/variable_update_visitor.h>
#include <motor/scene/visitor/trafo_visitor.h>

void update_scene( motor::scene::node_ptr_t root )
{
    motor::scene::variable_update_visitor_t variables ;
    motor::scene::trafo_visitor_t transforms ;
    motor::scene::node::traverser traversal( root ) ;
    traversal.apply( &variables ) ;
    traversal.apply( &transforms ) ;
}
```

This page's snippets are source-checked API fragments, not complete standalone
applications or separately compiled wiki examples.

## Local and computed transformations

The transform component distinguishes its local frame, effective local transform
and computed world transform. Input synchronization currently combines the local
frame with changed transformation-slot data. The transformation visitor then
computes `parent_world * effective_local` using a traversal stack.

The same visitor updates attached cameras and supplies world transforms to MSL
components, including entries held by an MSL-set component. These updates need
current component input data; running them first would use stale values.

## Rendering integration

The detailed resource lifecycle lives on [Graphics System](Graphics-System).
Scene components and visitors organize it:

- `msl_component` connects a shader object, geometry selection and variable data.
- `msl_set_component` groups MSL components for different render purposes.
- `render_settings_component` carries scene-level render-state choices.
- `camera_component` and `light_component` bring their domain objects into the tree.
- Graphics visitors initialize, update, render or release the relevant resources.

An MSL component contains a base `render_data_set`; the current class also contains
additional sets intended for separate render uses. A `render_data_set` groups its
graphics variable set, binding pointers and input bridge.

This extension is still in progress at the reviewed revision. In particular,
`msl_component::update_bindings(render_id)` does not yet implement the indicated
base-to-subset transfer. The intended use of separate view/light data must not be
mistaken for a finished automatic propagation pipeline.

## Tree structure versus Wire execution

The scene tree describes structural relationships and inherited transformations.
Wire connections describe value flow; Wire execution dependencies describe when
controllers may run. A connection can update a component without making that
connection a parent/child relationship in the tree.

Keeping these roles distinct allows domain classes to remain usable independently
of the scene graph. It also means the application must establish execution order
and avoid concurrent scene mutation during unsafe traversal periods.

## Related pages and source

- [Wire System](Wire-System)
- [Variable Bridges](Variable-Bridges)
- [Graphics System](Graphics-System)
- Source: `scene/node/node.h`, `scene/node/group.h`, `scene/component/icomponent.h`,
  `scene/component/trafo3d_component.*`, `scene/component/graphics/msl_component.*`,
  `scene/component/graphics/render_data_set.hpp` and `scene/visitor/`.
