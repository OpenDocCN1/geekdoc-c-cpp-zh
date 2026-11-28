# allocator::reference

+   - The type of a reference to the element type.
+   - It is usually equivalent to `T&` for an `allocator<T>`.
+   - No longer required for allocators since C++11.

# allocator::const_reference

+   - The type of a constant reference to the element type.
+   - It is usually equivalent to `const T&` for an `allocator<T>`.
+   - No longer required for allocators since C++11.

# allocator::rebind

+   - A template structure that provides the ability for any allocator to allocate storage of another type indirectly.
+   - It has to be declared as follows (which is the default since C++11):

```
template <typename T>
class allocator {
public:
    template <typename U>
    struct rebind {
        typedef allocator<U> other;
    };
    ...
};
```

+   - See Section S.3.2, page 1152, for an explanation of the purpose of `rebind`.

# allocator::propagate_on_container_copy_assignment

+   - Type trait to signal whether an allocator should be copied when the container is copy assigned.
+   - Default: `false_type`.
+   - Provided since C++11.

# allocator::propagate_on_container_move_assignment

+   - Type trait to signal whether an allocator should be moved when the container is move assigned.
+   - Default: `false_type`.
+   - Provided since C++11.

# allocator::propagate_on_container_swap

+   - Type trait to signal whether an allocator should be swapped when the container is swapped.
+   - Default: `false_type`.
+   - Provided since C++11.