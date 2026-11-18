# ## 3.7.1 Static storage duration

All variables which do not have dynamic storage duration, do not have thread storage duration, and are not local have _static storage duration_. The storage for these entities shall last for the duration of the program (3.6.2, 3.6.3).

If a variable with static storage duration has initialization or a destructor with side effects, it shall not be eliminated even if it appears to be unused, except that a class object or its copy/move may be eliminated as specified in 12.8.

The keyword `static` can be used to declare a local variable with static storage duration. [Note: 6.7 describes the initialization of local `static` variables; 3.6.3 describes the destruction of local `static` variables. — end note]

The keyword `static` applied to a class data member in a class definition gives the data member static storage duration.

# ## 3.7.2 Thread storage duration

All variables declared with the `thread_local` keyword have _thread storage duration_. The storage for these entities shall last for the duration of the thread in which they are created. There is a distinct object or reference per thread, and use of the declared name refers to the entity associated with the current thread.

A variable with thread storage duration shall be initialized before its first odr-use (3.2) and, if constructed, shall be destroyed on thread exit.

# ## 3.7.3 Automatic storage duration

Block-scope variables explicitly declared `register` or not explicitly declared `static` or `extern` have _automatic storage duration_. The storage for these entities lasts until the block in which they are created exits.

[Note: These variables are initialized and destroyed as described in 6.7. — end note]

If a variable with automatic storage duration has initialization or a destructor with side effects, it shall not be destroyed before the end of its block, nor shall it be eliminated as an optimization even if it appears to be unused, except that a class object or its copy/move may be eliminated as specified in 12.8.

# ## 3.7.4 Dynamic storage duration

Objects can be created dynamically during program execution (1.9), using _new-expressions_ (5.3.4), and destroyed using _delete-expressions_ (5.3.5). A C++ implementation provides access to, and management of, dynamic storage via the global allocation functions `operator new` and `operator new[]` and the global deallocation functions `operator delete` and `operator delete[]`.

The library provides default definitions for the global allocation and deallocation functions. Some global allocation and deallocation functions are replaceable (18.6.1). A C++ program shall provide at most one definition of a replaceable allocation or deallocation function. Any such function definition replaces the default version provided in the library (17.6.4.6). The following allocation and deallocation functions (18.6) are implicitly declared in global scope in each translation unit of a program.

```
void operator new(std::size_t);
void operator new[](std::size_t);
void operator delete(void*);
void operator delete[](void*);
```