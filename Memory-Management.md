# Memory Management

Motor uses explicit reference-counted ownership for managed objects. The goal is
to make lifetime decisions visible: borrowing an object, adding another owner,
transferring ownership, and giving up ownership are different operations.

This page describes the implementation reviewed at Motor revision `7df14a7`
(2026-10-01). It replaces the older examples involving unique/moved pointer aliases.

## Why ownership is explicit

Many runtime relationships do not need another owning reference. A component can
borrow data from its owner, for example, when that owner guarantees the data's
lifetime. Borrowing avoids reference-count bookkeeping and the associated memory
manager access. It does not allocate another object or extend its lifetime.

Motor deliberately asks the programmer to decide when another owner is needed.
The tradeoff is responsibility: owned references must be released or transferred,
and borrowed pointers must not outlive the lifetime guaranteed by their owner.
Reference counting does not synchronize access to the object's contents.

Local cleanup guards are compatible with this approach. They automate a known
cleanup obligation; they do not decide whether a runtime relationship needs ownership.

## Operations

| Operation | Meaning |
| --- | --- |
| `motor::shared( T(...) )` | Create a managed object with one owning reference. |
| `motor::share( pointer )` | Acquire an additional owning reference to an existing managed object. |
| Borrow a raw pointer | Access an object without acquiring ownership. |
| `motor::move( pointer )` | Transfer an existing reference; the named source pointer becomes null. |
| `motor::release( motor::move( pointer ) )` | Give up the transferred reference; the final release destroys the object. |

`shared` creates an object; `share` shares an existing object. Neither operation
means a deep copy of the object is made when sharing an existing reference.

The raw-pointer type alone cannot prove ownership. Owning members also store raw
managed pointers internally. Function contracts and the explicit operations above
establish the role of a particular pointer.

## The ownership tag is not RAII

`motor::core::mtr_safe<T>` tags an ownership-bearing argument or return value.
Despite its name, it is not an automatically releasing smart pointer:

- Its destructor does not release the reference.
- Copying the wrapper does not increment the reference count.
- Moving the wrapper transfers the pointer and clears the source wrapper.
- Converting it to a raw pointer does not create another owning reference.

Do not copy a wrapper and treat both copies as independent owners. Use
`motor::share()` when another owner is required, and `motor::move()` when the
existing reference should be transferred.

Prefer explicit transfer when storing an incoming reference. Do not overwrite an
already owned pointer without first handling the reference it currently owns.

## Borrow, share and release

This example uses a simple value only to illustrate ownership. Each managed
reference is released exactly once; the borrowed pointer is never released.

```cpp
#include <motor/memory/global.h>

void example( motor::core::types::void_t )
{
    auto owner = motor::shared( 42 ) ;
    auto * borrowed = owner.mtr() ;
    auto second_owner = motor::share( owner ) ;

    *borrowed = 7 ;
    motor::release( motor::move( owner ) ) ;

    // second_owner still keeps the object alive.
    *borrowed = 9 ;
    motor::release( motor::move( second_owner ) ) ;

    // borrowed is now invalid; clearing it does not release anything.
    borrowed = nullptr ;
}
```

For a member that retains a reference, the essential pattern is:

```cpp
// Entry contract: incoming carries one reference for this recipient.
void set_resource( motor::core::mtr_safe<resource> incoming )
{
    motor::release( motor::move( _resource ) ) ;
    _resource = motor::move( incoming ) ;
}
```

Here `resource` and `_resource` are illustrative application types and members.
The caller uses `share` to remain an owner, or `move` to give up its reference.
The recipient must eventually release the stored reference.

Do not interpret a non-null return from a low-level release operation as renewed
ownership. Other owners may keep the object alive, but the released reference is
gone. Also, releasing an lvalue wrapper does not necessarily clear that wrapper;
the explicit `release(move(...))` form avoids leaving that source alias populated.

## Borrowing across asynchronous work

A borrow must remain valid for the entire use, not merely until a function returns.
If a queued command uses the object later, an owner must keep it alive until that
command has finished or been safely cancelled.

There are two separate concerns for graphics resources:

1. Releasing the backend resource.
2. Releasing the CPU-side managed graphics object.

The owning frontend overload expresses their sequencing:

```cpp
fe->release( motor::move( shader ) ) ;
```

On its normal execution path, the frontend calls the backend and then releases
the transferred managed reference. This differs from the borrowed overload,
where the caller retains the CPU object's lifetime responsibility.

This expression is not a GPU-completion fence. Backend completion, queued command
cancellation and failed submission require their respective lifecycle contracts.
In particular, do not infer that every failure/cancellation path releases a
transferred reference merely because the parameter uses `mtr_safe`.

For shared multi-window resources, do not move the only application reference away
while another window still needs it. Arrange ownership and release per actual use.

## Guards for local cleanup

Importers often have multiple early returns. A `motor::mtr_release_guard<T>` can
take responsibility for one reference and release it at scope exit:

```cpp
auto value = motor::shared( 42 ) ;
motor::mtr_release_guard<int> cleanup( motor::move( value ) ) ;
// Every exit from this scope releases the guard's reference.
```

Do not also manually release the reference adopted by the guard.

## Memory tracking and tests

The memory manager tracks Motor allocations and can report remaining allocations
through `motor::memory::global_t::dump_to_std()`. Managed objects use reference
counting; raw allocations and allocations through Motor's container allocator are
tracked without becoming individually reference-counted objects.

For a meaningful final dump:

1. Finish or cancel outstanding asynchronous work safely.
2. Destroy application objects and local containers.
3. Shut down the engine subsystems used by the application.
4. Dump memory after tracked owners have gone out of scope.

Static tracked objects may still be alive at this point. Distinguish their expected
lifetime from leaked application references. Logging after logger shutdown can
also initialize the logger again.

Tests can make remaining tracked memory fail the process:

```cpp
bool const clean = motor::memory::global_t::dump_to_std() == 0 ;
return clean ? 0 : 1 ;
```

A clean dump is not a proof of correct ownership. It does not cover untracked
allocations, unexecuted paths, use-after-free, or a wrongly released borrow that
happens to compensate for a missing release elsewhere. Combine the dump with
behavioral tests for lifetime changes, disconnection, replacement and cancellation.

## Implementation references

In the Motor source repository:

- `base/mtr_ownership.hpp`: ownership tag and transfer helpers.
- `memory/global.h`: managed allocation, sharing, release and release guard.
- `memory/manager/manager.h`: allocation tracking interface.
- `graphics/frontend/gen4/frontend.hpp`: borrowed and owning release overloads.

The memory manager supports the explicit ownership model, but does not replace
the contracts between the objects using it.
