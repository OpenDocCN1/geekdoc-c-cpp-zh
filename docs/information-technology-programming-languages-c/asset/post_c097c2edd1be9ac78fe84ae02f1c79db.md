
## Table 31 — Allocator requirements (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Default |
| :--- | :--- | :--- | :--- |
| `a1 != a2` | `bool` | `same as !(a1 == a2)` | |
| `a == b` | `bool` | `same as a == Y::rebind<T>::other(b)` | |
| `a != b` | `bool` | `same as !(a == b)` | |
| `X u(a);` | | `Shall not exit via an exception. Postconditions: u == a` | |
| `X u(b);` | | `Shall not exit via an exception. Postconditions: Y(u) == b, u == X(b)` | |
| `X u(std::move(a));` | | `Shall not exit via an exception. Postconditions: u is equal to the prior value of a.` | |
| `X u(std::move(b));` | | `Shall not exit via an exception. Postconditions: u is equal to the prior value of X(b).` | |
| `a.construct(c, args)` | `(not used)` | `Effects: Constructs an object of type C at c (void)c. C::forward<Args>(args)...` | `::new` |
| `a.destroy(c)` | `(not used)` | `Effects: Destroys the object at c` | `c->~C()` |
| `a.select_on_container_copy_construction()` | `X` | `Typically returns either a or X()` | `return a;` |
| `X::propagate_on_container_copy_assignment` | `Identical to or derived from true_type or false_type` | `true_type only if an allocator of type X should be copied when the client container is copy-assigned. See Note B, below.` | `false_type` |
| `X::propagate_on_container_move_assignment` | `Identical to or derived from true_type or false_type` | `true_type only if an allocator of type X should be moved when the client container is move-assigned. See Note B, below.` | `false_type` |
| `X::propagate_on_container_swap` | `Identical to or derived from true_type or false_type` | `true_type only if an allocator of type X should be swapped when the client container is swapped. See Note B, below.` | `false_type` |
| `X::is_always_equal` | `Identical to or derived from true_type or false_type` | `true_type only if the expression a1 == a2 is guaranteed to be true for any two (possibly const) values a1, a2 of type X.` | `is_empty<X>::type` |

Note A: The member class template rebind in the table above is effectively a typedef template. [Note: In general, if the name class template is bound to SomeAllocator<T>, then Allocator::rebind<U>::other is the same type as SomeAllocator<U>, where SomeAllocator<T>::value_type is T and SomeAllocator<U>::value_type is U. — end note] If Allocator is a class template instantiation of the form SomeAllocator<T, Args>, where Args is zero or more type arguments, and Allocator does not supply a rebind member template, the standard allocator_traits template uses SomeAllocator<U, Args> in place of Allocator::rebind<U>::other by default. For allocator types that are not template instantiations of the above form, no default is provided.

- Note B: If X::propagate_on_container_copy_assignment::value is true, X shall satisfy the CopyAssignable requirements (Table 26) and the copy operation shall not throw exceptions. If X::propagate_on_container_move_assignment::value is true, X shall satisfy the MoveAssignable requirements (Table 25) and the move operation shall not throw exceptions. If X::propagate_on_container_swap::value is true, lvalues of type X shall be swappable (20.5.3.2) and the swap operation shall not throw exceptions.

- An allocator type X shall satisfy the requirements of CopyConstructible (20.5.3.1). The X::pointer, X::const_pointer, X::void_pointer, and X::const_void_pointer types shall satisfy the requirements of NullablePointer (20.5.3.3). No constructor, comparison function, copy operation, move operation, or swap operation on these pointer types shall exit via an exception. X::pointer and X::const_pointer shall also satisfy the requirements for a random access iterator (27.2.7) and of a contiguous iterator (27.2.1).

- Let x1 and x2 denote objects of (possibly different) types X::void_pointer, X::const_void_pointer, X::pointer, or X::const_pointer. Then, x1 and x2 are equivalently-valued pointer values, if and only if both x1 and x2 can be explicitly converted to the two corresponding objects p1 and p2 of type X::const_pointer, using a sequence of static_casts using only these four types, and the expression px1 == px2 evaluates to true.

- Let w1 and w2 denote objects of type X::void_pointer. Then for the expressions

  w1 == w2
  w1 != w2

  either or both objects may be replaced by an equivalently-valued object of type X::const_void_pointer with no change in semantics.

- Let p1 and p2 denote objects of type X::pointer. Then for the expressions

  p1 == p2
  p1 != p2
  p1 < p2
  p1 <= p2
  p1 > p2
  p1 >= p2
  p1 - p2

  either or both objects may be replaced by an equivalently-valued object of type X::const_pointer with no change in semantics.

- An allocator may constrain the types on which it can be instantiated and the arguments for which its construct or destroy members may be called. If a type cannot be used with a particular allocator, the allocator class or the call to construct or destroy may fail to instantiate.

[Example: The following is an allocator class template supporting the minimal interface that satisfies the requirements of Table 31:

```
template <class Tp>
struct SimpleAllocator {
  typedef Tp value_type;
  SimpleAllocator(ctor args);
};

template <class T> SimpleAllocator(const SimpleAllocator<T>& other);

Tp* allocate(std::size_t n);
void deallocate(Tp* p, std::size_t n);
};
template <class T, class U>
bool operator==(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
template <class T, class U>
bool operator!=(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
— end example]
```

10 If the alignment associated with a specific over-aligned type is not supported by an allocator, instantiation of the allocator for that type may fail. The allocator also may silently ignore the requested alignment. [Note: Additionally, the member function allocate for that type may fail by throwing an object of type bad_alloc. — end note]

## 20.5.3.5.1 Allocator completeness requirements [allocator.requirements.completeness]

1 If X is an allocator class for type T, X additionally satisfies the allocator completeness requirements if, whether or not T is a complete type:

- (1.1) — X is a complete type, and
- (1.2) — all the member types of allocator_traits<X> (23.10.8) other than value_type are complete types.

## 20.5.4 Constraints on programs [constraints]

### 20.5.4.1 Overview [constraints.overview]

1 This section describes restrictions on C++ programs that use the facilities of the C++ standard library. The following subclauses specify constraints on the program’s use of namespaces (20.5.4.2.1), its use of various reserved names (20.5.4.3), its use of headers (20.5.4.4), its use of standard library classes as base classes (20.5.4.5), its definitions of replacement functions (20.5.4.6), and its installation of handler functions during execution (20.5.4.7).

### 20.5.4.2 Namespace use [namespace.constraints]

#### 20.5.4.2.1 Namespace std [namespace.std]

1 The behavior of a C++ program is undefined if it adds declarations or definitions to namespace std or to a namespace within namespace std unless otherwise specified. A program may add a template specialization for any standard library template to namespace std only if the declaration depends on a user-defined type and the specialization meets the standard library requirements for the original template and is not explicitly prohibited. 176)

- 2 The behavior of a C++ program is undefined if it declares

  - (2.1) — an explicit specialization of any member function of a standard library class template, or
  - (2.2) — an explicit specialization of any member function template of a standard library class or class template, or
  - (2.3) — an explicit or partial specialization of any member class template of a standard library class or class template, or
  - (2.4) — a deduction guide for any standard library class template.

A program may explicitly instantiate a template defined in the standard library only if the declaration depends on the name of a user-defined type and the instantiation meets the standard library requirements for the original template.

176) Any library code that instantiates other library templates must be prepared to work adequately with any user-supplied specialization that meets the minimum requirements of this document.
