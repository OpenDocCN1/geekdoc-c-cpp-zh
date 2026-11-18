# ## 20.12 Class template scoped_allocator_adaptor [allocator.adaptor]

# ### 20.12.1 Header <scoped_allocator> synopsis [allocator.adaptor.syn]

```
// scoped allocator adaptor
template <class OuterAlloc, class... InnerAllocs>
  class scoped_allocator_adaptor;
template <class OuterA1, class Allocator2, class... InnerAllocs>
  bool operator==(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
template <class OuterA1, class Allocator2, class... InnerAllocs>
  bool operator!=(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```

1 The class template scoped_allocator_adaptor is an allocator template that specifies the memory resource (the outer allocator) to be used by a container (as any other allocator does) and also specifies an inner allocator resource to be passed to the constructor of every element within the container. This adaptor is instantiated with one outer and zero or more inner allocator types. If instantiated with only one allocator type, the inner allocator becomes the scoped_allocator_adaptor itself, thus using the same allocator resource for the container and every element within the container and, if the elements themselves are containers, each of their elements recursively. If instantiated with more than one allocator, the first allocator is the outer allocator for use by the container, the second allocator is passed to the constructors of the container's elements, and, if the elements themselves are containers, the third allocator is passed to the elements' elements, and so on. If containers are nested to a depth greater than the number of allocators, the last allocator is used repeatedly, as in the single-allocator case, for any remaining recursions. [Note: The scoped_allocator_adaptor is derived from the outer allocator type so it can be substituted for the outer allocator type in most expressions. — end note]

```
namespace std {
  template <class OuterAlloc, class... InnerAllocs>
    class scoped_allocator_adaptor : public OuterAlloc {
    private:
      typedef allocator_traits<OuterAlloc> OuterTraits; // exposition only
      scoped_allocator_adaptor<InnerAllocs...> inner; // exposition only
    public:
      typedef OuterAlloc outer_allocator_type;
      typedef see below inner_allocator_type;

      typedef typename OuterTraits::value_type value_type;
      typedef typename OuterTraits::size_type size_type;
      typedef typename OuterTraits::difference_type difference_type;
      typedef typename OuterTraits::pointer pointer;
      typedef typename OuterTraits::const_pointer const_pointer;
      typedef typename OuterTraits::void_pointer void_pointer;
      typedef typename OuterTraits::const_void_pointer const_void_pointer;

      typedef see below propagate_on_container_copy_assignment;
      typedef see below propagate_on_container_move_assignment;
      typedef see below propagate_on_container_swap;

      template <class Tp>
        struct rebind {
          typedef scoped_allocator_adaptor
            OuterTraits::template rebind_alloc<Tp>, InnerAllocs...> other;
        };
    };
}
```