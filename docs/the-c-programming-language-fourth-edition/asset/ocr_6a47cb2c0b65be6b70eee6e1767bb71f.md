```
using value_type = T;
using allocator_type = Allocator;
using pointer = typename allocator_traits<Allocator>::pointer;
using const_pointer = typename
allocator_traits<Allocator>::const_pointer; using reverse_iterator =
std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
// ...
};
```

# 31.4.1.1 vector and Growth

Consider the layout of a vector object (as described in §13.6):

+   - elem
+   - space
+   - vector:
+   - last
+   - alloc
+   - elements
+   - extra space

The use of both a size (number of elements) and a capacity (the number of available slots for elements without reallocation) makes growth through push_back() reasonably efficient: there is not an allocation operation each time we add an element, but only every time we exceed capacity (§13.6).