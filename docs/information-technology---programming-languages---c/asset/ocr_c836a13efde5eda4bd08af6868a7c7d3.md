4 Type: Alloc::const_void_pointer if such a type exists; otherwise, pointer_traits<pointer>::rebind<const void>::type.
typedef see below difference_type;

5 Type: Alloc::difference_type if such a type exists; otherwise, pointer_traits<pointer>::difference_type.
typedef see below size_type;

6 Type: Alloc::size_type if such a type exists; otherwise, make_unsigned<difference_type>::type.
typedef see below propagate_on_container_copy_assignment;

7 Type: Alloc::propagate_on_container_copy_assignment if such a type exits, otherwise false_type.
typedef see below propagate_on_container_move_assignment;

8 Type: Alloc::propagate_on_container_move_assignment if such a type exits, otherwise false_type.
typedef see below propagate_on_container_swap;

9 Type: Alloc::propagate_on_container_swap if such a type exits, otherwise false_type.
template <class T> using rebind_alloc = see below;

10 Alias template: Alloc::rebind<T>::other if such a type exists; otherwise, Alloc<T, Args> if Alloc is a class template instantiation of the form Alloc<T, Args>, where Args is zero or more type arguments; otherwise, the instantiation of rebind_alloc is ill-formed.

# 20.6.8.2 Allocator traits static member functions [allocator.traits.members]

static pointer allocate(Alloc& a, size_type n);

1 Returns: a.allocate(n).

static pointer allocate(Alloc& a, size_type n, const_void_pointer hint);

2 Returns: a.allocate(n, hint) if that expression is well-formed; otherwise, a.allocate(n).

static void deallocate(Alloc& a, pointer p, size_type n);

3 Effects: calls a.deallocate(p, n).

4 Throws: Nothing.

template <class T, class... Args>
static void construct(Alloc& a, T* p, Args&&... args);

5 Effects: calls a.construct(p, std::forward<Args>(args)...) if that call is well-formed; otherwise, invokes :new (static_cast<void*>(p)) T(std::forward<Args>(args)...).

template <class U>
static void destroy(Alloc& a, T* p);

6 Effects: calls a.destroy(p) if that call is well-formed; otherwise, invokes p->~T().

static size_type max_size(Alloc& a);