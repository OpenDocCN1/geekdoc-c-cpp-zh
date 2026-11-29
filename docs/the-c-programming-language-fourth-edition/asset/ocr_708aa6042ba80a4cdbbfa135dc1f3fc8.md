allocator_traits<X>::pointer. As usual, the traits technique is used so that I can build an allocator for a type that does not have member types matching the requirements of an allocator, such as int, and a type designed without any thought of allocators.

Basically, allocator_traits provide defaults for the usual set of type aliases and allocator functions. Compared to the default allocator (§34.4.1), address() is missing and select_on_container_copy_construction() is added:

# Section 34.4.2

# Allocator Traits

```
template<typename A>
// §iso.20.6.8
struct allocator_traits {
using allocator_type = A;
using value_type = A::value_type;
using pointer = value_type;
// trick
using const_pointer = Pointer_traits<pointer>::rebind<const
value_type>; // trick using void_pointer =
Pointer_traits<pointer>::rebind<void>;
// trick
using const_void_pointer = Pointer_traits<pointer>::rebind<const
void>;
```