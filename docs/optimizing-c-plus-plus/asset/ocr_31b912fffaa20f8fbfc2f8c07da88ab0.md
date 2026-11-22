```
class C: public B1, public B2 { ... };
```

This situation is the only case when virtual derivation is necessary.

The member functions of the class A are somewhat slower to call on a C class object if virtual inheritance is used.

# Templates of polymorphic classes

# Do not define templates of polymorphic classes.

In other words, don't use the "template" and the "virtual" keywords in the same class definition.

Class templates, every time they are instantiated, generate a copy of all the member functions used, and if such classes contain virtual functions, even their vtable and RTTI data is replicated. This data bloats the code.

# Use of automatic deallocators

**Use a memory manager based on garbage-collection or a kind of reference-counted smart-pointer (like shared_ptr in the Boost library) only if you can prove its expediency for the specific case.**

Garbage collection, that is automatic reclamation of unreferenced memory, provides the ease to forget about memory deallocation, and prevents memory leaks. Such feature is not provided by the standard library, but is provided by non-standard libraries. Though, such a memory management technique could cause a worse performance than that of explicit deallocation (that is when the delete operator is explicitly called). In addition, when the garbage collector runs the rest of the program is stopped, and therefore this technique increases the variance of the time taken by the commands.

The C++98 standard library contains only one smart-pointer kind, auto_ptr, that is quite efficient. Other smart-pointers are provided by non-standard libraries, like Boost, or will be provided by the C++0x standard library. Among them, the smart-pointer based on reference-count, like shared_ptr of Boost, are less efficient than simple pointers, and therefore they should be used only in case their need is proven. In particular, if the thread-safe version of Boost is used, such smart-pointer library has