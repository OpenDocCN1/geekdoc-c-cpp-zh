# The std::allocator_traits Class Template

+   - allocators intended to be used via allocator user (e.g., container) indirectly through traits class std::allocator_traits
+   - declaration:
+     `template <class Alloc> struct allocator_traits;`
+   - allocator_traits provides uniform interface to allocators used by containers
+   - some properties of allocator types are optional
+   - in cases where allocator type did not specify optional properties,
+     allocator_traits provides default