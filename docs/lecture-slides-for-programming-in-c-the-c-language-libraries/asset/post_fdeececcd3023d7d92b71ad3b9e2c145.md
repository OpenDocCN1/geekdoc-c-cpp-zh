
## Optional Value Example

- consider container class template called `optval` that can hold optional value
- class templated on element type `T` and allocator type
- container object in one of two states:
  - 1 holding value of type `T`
  - 2 not holding any value
- can query if container is holding value, and if so, access held value
- want to store object of type `T` in memory obtained *from allocator*
- example illustrates basic use of allocator in container class

```cpp
#include <memory>
#include <type_traits>
#include <utility>

template <class T, class Alloc = std::allocator<T>>
class optval : private Alloc {
public:
    using value_type = T;
    using allocator_type = Alloc;
private:
    using traits = typename std::allocator_traits<Alloc>;
public:
    using pointer = typename traits::pointer;
    using const_pointer = typename traits::const_pointer;
    optval(std::allocator_arg_t, const allocator_type& alloc) :
        Alloc(alloc), value_(nullptr) {}
    optval() : optval(std::allocator_arg, allocator_type()) {}
    optval(std::allocator_arg_t, const allocator_type& alloc,
        const optval& other);
    optval(const optval& other);
    optval(std::allocator_arg_t, const allocator_type& alloc, optval& other)
        noexcept;
    optval(optval& other) noexcept;
    optval(std::allocator_arg_t, const allocator_type& alloc, const T& value);
    optval(const T& value);
    ~optval();
    optval& operator=(const optval& other);
    optval& operator=(optval&& other)
        noexcept(traits::propagate_on_container_move_assignment::value);
    void swap(optval& other) noexcept;
}
```

## Optional Value Example: Code (2)

```cpp
31      allocator_type get_allocator() const {return alloc_();}
32      bool has_value() const noexcept {return value_;}
33      const T& get() const {return *value_;}
34      void clear() noexcept;
35      void set(const T& value);
36
37   private:
38      pointer copy_(allocator_type a, const value_type& value);
39      allocator_type& alloc_() {return *this;}
40      const allocator_type& alloc_() const {return *this;}
41      pointer value_; // pointer to optional value
42   };
43
44   template <class T, class Alloc>
45   optval<T, Alloc>::optval(const optval& other) : optval(std::allocator_arg,
46      traits::select_on_container_copy_construction(other.alloc_()), other) {}
47
48   template <class T, class Alloc>
49   optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
50      const optval& other) : Alloc(alloc), value_(nullptr) {
51      if (other.value_) value_ = copy_(alloc_(), *other.value_);}
52   }
53
54   template <class T, class Alloc>
55   optval<T, Alloc>::optval(optval& other) noexcept : Alloc(std::move(other)) {
56      value_ = other.value_;
57      other.value_ = nullptr;
58   }
```

## Optional Value Example: Code (3)

```cpp
template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    optval& other) noexcept : Alloc(alloc) {
    value_ = other.value_;
    other.value_ = nullptr;
}

template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    const T& value) : Alloc(alloc), value_(nullptr)
{value_ = copy_(alloc_(), value);}

template <class T, class Alloc>
optval<T, Alloc>::optval(const T& value) : optval(std::allocator_arg,
    allocator_type(), value) {}

template <class T, class Alloc>
optval<T, Alloc>::~optval()
{clear();}
```

```cpp
79 template <class T, class Alloc>
80 auto optval<T, Alloc>::operator=(const optval& other) -> optval& {
81     if (this != &other) {
82         if constexpr(traits::propagate_on_container_copy_assignment::value) {
83             allocator_type a = other.alloc_();
84             pointer p = other.value_ ? copy_(a, *other.value_) : nullptr;
85             clear();
86             alloc_() = other.alloc_();
87             value_ = p;
88         } else {
89             pointer p = other.value_ ? copy_(alloc_(), *other.value_) : nullptr;
90             clear();
91             value_ = p;
92         }
93     }
94     return *this;
95 }
```

## Optional Value Example: Code (5)

```cpp
template <class T, class Alloc>
auto optval<T, Alloc>::operator=(optval&& other)
noexcept(traits::propagate_on_container_move_assignment::value) -> optval& {
    if (this != &other) {
        if constexpr (traits::propagate_on_container_move_assignment::value) {
            clear();
            std::swap(alloc_(), other.alloc_());
            std::swap(value_, other.value_);
        } else if (alloc_() == other.alloc_()) {
            clear();
            std::swap(value_, other.value_);
        } else {
            pointer p = copy_(alloc_(), other.value_);
            std::swap(value_, other.value_);
            other.clear();
            value_ = p;
        }
    }
    return *this;
}

template <class T, class Alloc>
void optval<T, Alloc>::swap(optval& other) noexcept {
    // require POCs to be true or allocators equivalent
    assert(traits::propagate_on_container_swap::value ||
    alloc_() == other.alloc_());
    if constexpr (traits::propagate_on_container_swap::value)
    {std::swap(alloc_(), other.alloc_());}
    std::swap(value_, other.value_);
}
```

```cpp
128\ttemplate <class T, class Alloc>
129\tvoid optval<T, Alloc>::clear() noexcept {
130\t\tif (value_) {
131\t\t\ttraits::destroy(alloc_(), std::addressof(*value_));
132\t\t\ttraits::deallocate(alloc_(), value_, 1);
133\t\t\tvalue_ = nullptr;
134\t\t}
135\t}
136\t
137\ttemplate <class T, class Alloc>
138\tvoid optval<T, Alloc>::set(const T& value) {
139\t\tpointer p = copy_(alloc_(), value);
140\t\tclear();
141\t\tvalue_ = p;
142\t}
143\t
144\ttemplate <class T, class Alloc>
145\tauto optval<T, Alloc>::copy_(allocator_type a, const value_type& value) ->
146\tpointer {
147\t\tpointer p = traits::allocate(alloc_(), 1);
148\t\ttry {traits::construct(a, std::addressof(*p), value);}
149\t\tcatch (...) {
150\t\t\ttraits::deallocate(a, p, 1);
151\t\t\tthrow;
152\t\t}
153\t\treturn p;
154\t}
```

- when using stateful allocators with nested containers, often need to ensure that allocator state is propagated from parent container to its descendants

- std::scoped_allocator_adaptor can be used to address this type of allocator propagation problem (i.e., deep allocator propagation)

- declaration:
  ```
  template <class OuterAlloc, class... InnerAllocs>
  class scoped_allocator_adaptor : public OuterAlloc;
  ```

- OuterAlloc: allocator type for outermost container in nesting

- InnerAllocs: parameter pack with allocator types for each subsequent container in nesting

- if InnerAllocs has too few allocator types for number of nesting levels, last allocator type repeated as necessary

- scoped_allocator_adaptor useful when all containers in nesting must use same stateful allocator, such as typically case when using shared-memory-segment allocator

```cpp
#include <scoped_allocator>
#include <vector>
#include <list>
#include <iostream>
#include "salloc.hpp"

int main() {
    constexpr std::size_t align = alignof(std::max_align_t);
    using inner_alloc = salloc<int, 1024, align>;
    using inner = inner_alloc::value_type;
    using outer_alloc = salloc<std::list<int, inner_alloc>, 1024,
                               align>;
    using outer = outer_alloc::value_type;
    using alloc = std::scoped_allocator_adaptor<outer_alloc,
                                                inner_alloc>;

    using container = std::vector<outer, alloc>;
    alloc::arena_type a;
    container v(container::allocator_type(a, a));
    v.reserve(4);
    std::list<inner, inner_alloc> p({1, 2, 3}, a);
    v.push_back(p);
    for (auto&& y : v) {
        for (auto&& x : y) {
            std::cout << x << '\n';
        }
    }
}
```

## scoped_allocator_adaptor Example

```cpp
1 #include <vector>
2 #include <scoped_allocator>
3 #include <boost/interprocess/managed_shared_memory.hpp>
4 #include <boost/interprocess/allocators/adaptive_pool.hpp>
5 
6 namespace bi = boost::interprocess;
7 
8 template <class T>
9 using alloc = typename bi::adaptive_pool<T, typename
10 bi::managed_shared_memory::segment_manager>;
11 
12 int main () {
13 using row = std::vector<int, alloc<int>>;
14 using matrix = std::vector<row,
15 std::scoped_allocator_adaptor<alloc<row>>>;
16 bi::managed_shared_memory s(bi::create_only, "data", 8192);
17 matrix v(s.get_segment_manager());
18 v.resize(4);
19 for (int i = 0; i < 4; ++i) {v[i].push_back(0);}
20 bi::shared_memory_object::remove("data");
21 }
```
