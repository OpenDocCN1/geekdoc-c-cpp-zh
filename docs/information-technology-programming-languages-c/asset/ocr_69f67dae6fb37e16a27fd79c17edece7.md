```
void deallocate(Tp* p, std::size_t n);
};
template <class T, class U>
bool operator==(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
template <class T, class U>
bool operator!=(const SimpleAllocator<T>&, const SimpleAllocator<U>&);
— end example]
```

10 If the alignment associated with a specific over-aligned type is not supported by an allocator, instantiation of the allocator for that type may fail. The allocator also may silently ignore the requested alignment. [Note: Additionally, the member function allocate for that type may fail by throwing an object of type bad_alloc. — end note]

# 20.5.3.5.1 Allocator completeness requirements [allocator.requirements.completeness]

+   1 If X is an allocator class for type T, X additionally satisfies the allocator completeness requirements if, whether or not T is a complete type:

+   (1.1) — X is a complete type, and

+   (1.2) — all the member types of allocator_traits<X> (23.10.8) other than value_type are complete types.

# 20.5.4 Constraints on programs [constraints]

# 20.5.4.1 Overview [constraints.overview]

1 This section describes restrictions on C++ programs that use the facilities of the C++ standard library. The following subclauses specify constraints on the program’s use of namespaces (20.5.4.2.1), its use of various reserved names (20.5.4.3), its use of headers (20.5.4.4), its use of standard library classes as base classes (20.5.4.5), its definitions of replacement functions (20.5.4.6), and its installation of handler functions during execution (20.5.4.7).

# 20.5.4.2 Namespace use [namespace.constraints]

# 20.5.4.2.1 Namespace std [namespace.std]

1 The behavior of a C++ program is undefined if it adds declarations or definitions to namespace std or to a namespace within namespace std unless otherwise specified. A program may add a template specialization for any standard library template to namespace std only if the declaration depends on a user-defined type and the specialization meets the standard library requirements for the original template and is not explicitly prohibited. 176)

+   2 The behavior of a C++ program is undefined if it declares

+   (2.1) — an explicit specialization of any member function of a standard library class template, or

+   (2.2) — an explicit specialization of any member function template of a standard library class or class template, or

+   (2.3) — an explicit or partial specialization of any member class template of a standard library class or class template, or

+   (2.4) — a deduction guide for any standard library class template.

A program may explicitly instantiate a template defined in the standard library only if the declaration depends on the name of a user-defined type and the instantiation meets the standard library requirements for the original template.

176) Any library code that instantiates other library templates must be prepared to work adequately with any user-supplied specialization that meets the minimum requirements of this document.