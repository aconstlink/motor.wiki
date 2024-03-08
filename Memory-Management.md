# Synopsis
In the older engine verzerrt, a raw pointer approach was used. There the ownership decision was not always clear. natus used a shared pointer approach but how it is actually accessed and manages data has some performance implications and also the associated implicit memory management issues using shared pointers references.

motor now introduces an explicit memory management model where the programmer is responsible for managing ownership with some help from the memory system though. The system introduces `managed pointers`. Those behave as raw pointers but are internally managed by introducing an internal entry to its address along with a ref count.

Due to my programming experience, very often it is just enough to know that a datum is managed if it is passed to another system where that system can then just use that pointer as a raw pointer without having to care about the ownership making this engines explicit model very efficient.

I think the power of C/C++ programs is to have that ability of detailed information. That is where pointers are released and created. With implicit memory management, shared pointers are released and its data is destroyed unknowingly to the programmer, for example in destructors that are not even written in code. I consider this a messy programming behavior for low level programs and libraries. In our case, i.e. programming a game engine, it should always be clear where resources are allocated and released and this explicit model just gives you this insight into the program.

# Managed Data
Internally every specially heap allocated object is managed by introducing a ref count to it. Every pointer, which is unique, references an entry within a table within the memory manager where the data is stored. Only memory management related functions will access that table for object management.

## Types
There ~are two~ is one type~s~ of managed pointer~s~
- shared
- ~unique~

A shared managed pointer means, the user needs to take additional ownership.  
A unique manager pointer means, the user must take over the ownership.  
Alas there is no way I am ever using a unique pointer. Every managed pointer is share-able and can have multiple owners.

The statements from above are boiling down to only one type that signifies that a shared pointer is required:
`core::mtr_safe< my_class_t > safe_ptr ;`

That type is not intended for pointer replacement but for function parameter and return value tagging for a safe pointer requirement. So if confronted with this type it signifies that it is already copied for the caller. So the caller needs to release the passed pointer.

## How to create

The following code snippet will create a managed pointer. A unique pointer is returned, so the user
needs to take ownership.

`my_class_mtr_t mtr = motor::memory::global_t::create< my_class >() ;`
`my_class_mtr_t mtr = motor::memory::create_ptr< my_class >() ;`
`my_class_mtr_t mtr = motor::memory::share( other_mtr ) ;`
`my_class_mtr_t mtr = motor::memory::shared( my_class_t() ) ;`

## How to release

The following snippet will release a single reference to the object. 

`ptr = motor::memory::release_ptr( ptr ) ;`

If the returned pointer is not `nullptr` the object is still referenced by some other entity. It is not safe to use the returned pointer though.

## How to copy

If the object need to further pass additional ownership to some other entity, the pointer needs to be copied.

`auto * other = motor::memory::copy_ptr( ptr ) ;`

Internally, the pointer now owns an object with an incremented ref count.

Signify safe usage:

`motor::core::mtr_safe< my_class_t > some_funk( void_t ) `
`{`
    `return motor::memory::shared( my_class_t() ) ;`
`}`

`void_t some_funk( motor::core::mtr_safe< my_class_t > sptr ) `
`{`
    `// store somewhere ...`
    `my_class_t * ptr = sptr ;`
    `// ... or release after usage`
    `motor::memory::release_ptr( sptr ) ;`
    `// after the release the pointer is unsafe and can not be`
    `// used anymore. `
`}`

## Give away ownership

If some entity created a managed pointer but wants to pass on ownership without releasing the object, the pointer can be marked unique.

``` c
// will set so that ptr == nullptr
some_mtr_t ptr = ... ;
auto * other = motor::move( ptr ) ;
// ...
// will do nothing
motor::memory::global_t::release( ptr ) ; 
```

# Distinguish meaning

Within a program a programmer can distinguish among the kind of pointer that is expected.

## Express your thoughts about managed pointers
First of all we need to be able to express a managed pointer through specific type names. Within motor the user can use special macros from the core library that will introduce different pointer types

```c
#include <motor/core/macros/typedef.h>

class my_class
{
// ...
} ;
motor_typedef( my_class ) ;
```

The macro `motor_typedef( my_class )` introduces some pointer types that can be used by the programmer to differentiate among all the intended usage. For managed pointers there will be introduced the following:

``` c
my_class_mtr_t // managed pointer by value
my_class_mtr_ref_t // managed pointer by reference
my_class_mtr_rref_t // managed pointer by rvalue
my_class_mtr_moved_t // manged pointer by rvalue
```

Those types can be used to state some purpose of a called function: 

```c
// pass by value
// will take ownership of the pointer
void_t some_func( my_class_mtr_t ptr ) 
{
    auto * new_owner = motor::memory::copy_ptr( ptr ) ;
}

// usage
{
    auto * ptr = motor::memory::global_t::create<my_class>() ;
    
    // will take ownership
    some_func( ptr ) ; 

    // caller is responsible for release
    // ptr will not be deleted from memory
    motor::memroy::global_t::release( ptr ) ;
}
```

```c
// pass by reference
// will not take ownership of the pointer
void_t some_func( my_class_mtr_ref_t ptr ) 
{
    ptr->so_something() ;
}

// usage
{
    auto * ptr = motor::memory::global_t::create<my_class>() ;
    
    // will not take ownership, but will use ptr
    // do not release ptr yet!
    some_func( ptr ) ; 

    // caller is responsible for release
    motor::memroy::global_t::release( ptr ) ;
}
```

```c
// pass by rvalue
// will take over ownership of the pointer
void_t some_func( my_class_mtr_moved_t ptr ) 
{
    // at some point in program flow
    motor::memory::release( ptr ) ;
}

// usage
{
    auto * ptr = motor::memory::global_t::create<my_class>() ;
    
    // will take over ownership
    // ptr will be set so ptr == nullptr
    some_func( motor::move_ptr(ptr) ) ; 

    // caller gave away ownership, so nothing happens
    // ptr == nullptr
    motor::memroy::global_t::release( ptr ) ;
}
```
Those examples illustrates that there is no direct distinction between shared and unique pointers. With this model, the user needs to carefully check the arguments of the functions on how those are used due to type difference. This is the kind of explicit contract the user of the managed pointer system needs to commit to.

Manged pointers are mostly used for single objects. Using array like vector or other stl containers, the user can use the allocator class for memory management.

## Return managed pointers from a function

Yet there is no way to signal that a pointer needs to be taken over. For example, the function
```c
my_class_mtr_t create( void_t ) 
{
    return motor::memeory::global_t::create<my_class>() ;
}
```
specifies a `*_mtr_t` which would mean, that the pointer taker needs to copy the pointer but the function `create` actually leaves the ownership to the caller. Unfortunately, we can not use an rvalue ref like `*_mtr_rref_t` here, because that would mean to return a reference of a local object. 

A possibility would be to return the pointer using a tagging class template like:

```c
unique_ptr< my_class > create( void_t ) ...
// or
moved_ptr< my_class > create( void_t ) ...
```
So that would just signal to the caller, that the function leaves the ownership to the caller. The caller is required to take the ownership and do not copy the managed pointer.

The usage would look like this

```c
my_class_mtr_t stored_mtr= create() ;
// ... program goes on
// release the pointer, I took it from create()...
motor::memory::release_ptr( stored_mtr ) ;
```
# Non-Managed Data
Non-managed data is still tracked in the memory manager, but does not do ref counting. So those are referenced by pure raw pointers.

## Alloctors
In order to be able to use stl containers with the memory manager, there exist a memory allocator. Usually stl containers are used as objects and not as pointers, those objects do not need managed data except the memory itself, which is tracked through the allocator.

At the moment, there only exist one allocator which can be used like so:
```c
#include <motor/memory/allocator.hpp>

namespace my_ns
{
    template< typename T >
    using vector = std::vector< T, motor::memory::allocator<T> > ;
}

// usage
{
    // memory is taken from the memory manager
    // through the allocator
    my_ns::vector< my_class > some_data ;
}
```

You can even state a purpose of allocation/usage like so:

```c
// usage
{
    // memory is taken from the memory manager
    // through the allocator with some purpose text
    my_ns::vector< my_class > some_data( 
        my_ns::vector< my_class >::allocator_type("I use this vector for some goodies.") ) ;
}
```

# Gotchas

## static data
If static data is used within a program, its associated memory will not be released until the program ends.
This is particularly bad if you dump the memory manager like so:
```c
motor::memory::dump_to_std() ;
```
This command will print the memory info of the engine to std out. If you do this at the end of the program, you will still get all the static data allocated throughout the program. This way you can not determine if there is a memory leak on your side or if its just static data...

### static strings
If static strings are used in any way, the associated memory will not be released until the program ends.
```c
static motor::string_t const __[] = {"...", "..."} ;
```

This also holds for indirect usage:
```c
using mapping = std::pair< motor::string_t, size_t > ;
static mapping[] = { {"...", 1}, {"...", 2} } ;
```

The solution to this is mostly to simply use raw strings like so:
```c
static char_t const * const __[] = {"...", "..."} ;
static motor::string_t to_string( void_t ) noexcept
{
    return __[0] ;
}
```
