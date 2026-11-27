3 If a variable with automatic storage duration has initialization or a destructor with side effects, an implementation shall not destroy it before the end of its block nor eliminate it as an optimization, even if it appears to be unused, except that a class object or its copy/move may be eliminated as specified in 12.8.

# ## 3.7.4 Dynamic storage duration [basic.stc.dynamic]

+   1 Objects can be created dynamically during program execution (1.9), using new-expressions (5.3.4), and destroyed using delete-expressions (5.3.5). A C++ implementation provides access to, and management of, dynamic storage via the global allocation functions operator new and operator new[] and the global deallocation functions operator delete and operator delete[]. [Note: The non-allocating forms described in 18.6.2.3 do not perform allocation or deallocation. —end note]

+   2 The library provides default definitions for the global allocation and deallocation functions. Some global allocation and deallocation functions are replaceable (18.6.2). A C++ program shall provide at most one definition of a replaceable allocation or deallocation function. Any such function definition replaces the default version provided in the library (17.5.4.6). The following allocation and deallocation functions (18.6) are implicitly declared in global scope in each translation unit of a program.
+   
+   void operator new(std::size_t);
+   void* operator new(std::size_t, std::align_val_t);
+   
+   void operator delete(void*) noexcept;
+   void operator delete(void*, std::size_t) noexcept;
+   void operator delete(void*, std::align_val_t) noexcept;
+   void operator delete(void*, std::size_t, std::align_val_t) noexcept;
+   
+   void* operator new[](std::size_t);
+   void* operator new[](std::size_t, std::align_val_t);
+   
+   void operator delete[](void*) noexcept;
+   void operator delete[](void*, std::size_t) noexcept;
+   void operator delete[](void*, std::align_val_t) noexcept;
+   void operator delete[](void*, std::size_t, std::align_val_t) noexcept;
+   
+   These implicit declarations introduce only the function names operator new, operator new[], operator delete, and delete operator delete[]. [Note: The implicit declarations do not introduce the names std, std::size_t, std::align_val_t, or any other names that the library uses to declare these names. Thus, a new-expression, delete-expression, or function call that refers to one of these functions without including the header <new> is well-formed. However, referring to std or std::size_t or std::align_val_t is ill-formed unless the name has been declared by including the appropriate header. —end note] Allocation and/or deallocation functions may also be declared and defined for any class (12.5).

+   3 Any allocation and/or deallocation functions defined in a C++ program, including the default versions in the library, shall conform to the semantics specified in 3.7.4.1 and 3.7.4.2.

# ## 3.7.4.1 Allocation functions [basic.stc.dynamic.allocation]

+   1 An allocation function shall be a class member function or a global function; a program is ill-formed if an allocation function is declared in a namespace scope other than global scope or declared static in global scope. The return type shall be void*. The first parameter shall have type std::size_t (18.2). The first parameter shall not have an associated default argument (8.3.6). The value of the first parameter shall be interpreted as the requested size of the allocation. An allocation function can be a function template. Such a template shall declare its return type and first parameter as specified above (that is, template parameter types shall not be used in the return type and first parameter type). Template allocation functions shall have two or more parameters.

+   2 The allocation function attempts to allocate the requested amount of storage. If it is successful, it shall return