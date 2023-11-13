# Synopsis
In the older engine verzerrt, there was used a raw pointer approach. There the ownership decision was not always clear. In natus we used a shared pointer approach but how it is actually accessed and manages data has some performance implications and also the associated implicit memory management issues.

motor now introduces an explicit memory management model where the programmer is responsible for managing ownership with some help from the memory system though. The system introduces `managed pointers`. Those behave as raw pointers but are internally managed by introducing an internal entry to its address along with a ref count.

Due to my programming experience, very often it is just enough to know that a datum is managed if it is passed to another system where that system can then just use that pointer as a raw pointer without having to care about the ownership making this engines explicit model very efficient.

# Some Details
Internally every specially heap allocated object is managed by introducing a ref count to it. Every pointer, which is unique, references an entry within a table within the memory manager where the data is stored. Only memory management related functions will access that table for object management.

## How to create

The following code snippet will create a managed pointer

`auto * ptr = motor::memory::global_t::create< my_class >( "some purpose" ) ;`

## How to release

The following snippet will release a single reference to the object. 

`ptr = motor::memory::global_t::release( ptr ) ;`

If the returned pointer is not `nullptr` the object is still referenced by some other entity.

## How to copy

If the object need to further pass additional ownership to some other entity, the pointer needs to be copied.

`auto * other = motor::memory::copy_ptr( ptr ) ;`

Internally, the pointer now owns an object with an incremented ref count.

## pass on ownership

If some entity created a managed pointer but wants to pass on ownership without releasing the object, the pointer can be moved.

``` c
// will set so that ptr == nullptr
auto * other = motor::memory::move_ptr( ptr ) ;
// ...
// will do nothing
motor::memory::global_t::release( ptr ) ; 
```







