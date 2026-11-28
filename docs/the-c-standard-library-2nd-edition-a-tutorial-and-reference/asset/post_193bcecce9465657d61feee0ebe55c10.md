
Thus, throwing a standard exception is pretty easy:

```
throw std::out_of_range ("out_of_range (somewhere, somehow)");
```

throw

```
throw std::system_error (std::make_error_code(std::errc::invalid_argument),
 "argument ... is not valid");
```

You can't throw exceptions of the base class exception and any exception class that is provided for language support (bad_cast, bad_typeid, bad_exception).

## 4.3.5 Deriving from Standard Exception Classes

Another possibility for using the standard exception classes in your code is to define a special exception class derived directly or indirectly from class exception. To do this, you must ensure that the what() mechanism or code() mechanism works, which is possible because what() is virtual. For an example, see class Stack in Section 12.1.3, page 635.

## 4.4 Callable Objects

At different places, the C++ standard library uses the term callable object, which means objects that somehow can be used to call some functionality:

- A function, where additional args are passed as arguments
- A pointer to a member function, which is called for the object passed as the first additional argument (must be reference or pointer) and gets the remaining arguments as member function parameters
- A function object (operator () for a passed object), where additional args are passed as arguments
- A lambda (see Section 3.1.10, page 28), which strictly speaking is a kind of function object

For example:

```
void func (int x, int y);
```

```
auto l = [] (int x, int y) {
};
...
```

```
class C {
public:
void operator () (int x, int y) const;
void memfunc (int x, int y) const;
};
```

```
int main()
{
    C c;
    std::shared_ptr<C> sp(new C);

    // bind() uses callable objects to bind arguments:
    std::bind(func,77,33);             // calls: func(77,33)
    std::bind(1,77,33);                // calls: 1(77,33)
    std::bind(C(),77,33)();            // calls: C::operator()(77,33)
    std::bind(&C::memfunc,c,77,33)();  // calls: c.memfunc(77,33)
    std::bind(&C::memfunc,sp,77,33)(); // calls: sp->memfunc(77,33)

    // async() uses callable objects to start (background) tasks:
    std::async(func,42,77);            // calls: func(42,77)
    std::async(1,42,77);               // calls: 1(42,77)
    std::async(c,42,77);               // calls: c::operator()(42,77)
    std::async(&C::memfunc,&c,42,77);  // calls: c.memfunc(42,77)
    std::async(&C::memfunc,sp,42,77);  // calls: sp->memfunc(42,77)
}
```

As you can see, even smart pointers (see Section 5.2, page 76) can be used to pass an object a member function is called for. See Section 10.2.2, page 487, for details about std::bind() and Section 18.1, page 946, for details about std::async().
To declare callable objects, in general class std::function<> can be used (see Section 5.4.4, page 133).

## 4.5 Concurrency and Multithreading

Before C++11, there was no support for concurrency in the language and the C++ standard library, although implementations were free to give some guarantees. With C++11, this has changed. Both the core language and the library got improvements to support concurrent programming.

The following apply in the core language, for example:

- We now have a memory model, which guarantees that updates on two different objects used by two different threads are independent of each other. Before C++11, there was no guarantee that writing a char in one thread could not interfere with writing another char in another thread (see section “The memory model” in [Stroustrup:C++0x]).
- A new keyword, thread_local, was introduced for defining thread-specific variables and objects.

In the library, we got the following:

- Some guarantees regarding thread safety
- Supporting classes and functions for concurrency (starting and synchronizing multiple threads)

The supporting classes and functions are discussed in Chapter 18. The guarantees are discussed throughout the book. However, I want to give an overview of the general guarantees here.

## The General Concurrency Guarantees of the C++ Standard Library

The general constraints the C++ standard library provides regarding concurrency and multithreading since C++11 are as follows:

- In general, sharing a library object by multiple threads — where at least one thread modifies the object — might result in undefined behavior. To quote the standard: “Modifying an object of a standard library type that is shared between threads risks undefined behavior unless objects of that type are explicitly specified as being sharable without data races or the user supplies a locking mechanism.”

- Especially during the construction of an object in one thread, using that object in another thread results in undefined behavior. Similarly, destructing an object in one thread while using it in another thread results in undefined behavior. Note that this applies even to objects that are provided for thread synchronization.

The most important places where concurrent access to library objects is supported are as follows:

- For STL containers (see Chapter 7) and container adapters (see Chapter 12), the following guarantees are given:

  - Concurrent read-only access is possible. This explicitly implies calling the nonconstant member functions begin(), end(), rbegin(), rend(), front(), back(), data(), find(), lower_bound(), upper_bound(), equal_range(), at(), and except for associative containers, operator [] as well as access by iterators, if they do not modify the containers.

  - Concurrent access to different elements of the same container is possible (except for class vector<bool>). Thus, different threads might concurrently read and/or write different elements of the same container. For example, each thread might process something and store the result in “its” element of a shared vector.

- For formatted input and output to a standard stream, which is synchronized with C I/O (see Section 15.14.1, page 845), concurrent access is possible, although it might result in interleaved characters. This by default applies to std::cin, std::cout, std::cerr. However, for string streams, file streams, or stream buffers, concurrent access results in undefined behavior.

- Concurrent calls of atexit() and at_quick_exit() (see Section 5.8.2, page 162) are synchronized. The same applies to functions that set or get the new, terminate, or unexpected handler (set_new_handler(), set_unexpected(), set_terminate()) and the corresponding getters. Also, getenv() is synchronized.

- For all member functions of the default allocator (see Chapter 19) except destructors, concurrent access is synchronized.

Note also that the library guarantees that the C++ standard library has no “hidden” side effects that break concurrent access to different objects. Thus, the C++ standard library

- Does not access reachable objects other than those required for a specific operation,
- Is not allowed to internally introduce shared static objects without synchronization,
- Allows implementations to parallelize operations only if there are no visible side effects for the programmer. However, see Section 18.4.2, page 983.

## 4.6 Allocators

In several places, the C++ standard library uses special objects to handle the allocation and deallocation of memory. Such objects are called *allocators*. They represent a special memory model and are used as an abstraction to translate the *need* to use memory into a raw *call* for memory. The use of different allocator objects at the same time allows you to use different memory models in a program.

Originally, allocators were introduced as part of the STL to handle the nasty problem of different pointer types on PCs (such as near, far, and huge pointers). Now, allocators serve as a base for technical solutions that use certain memory models, such as shared memory, garbage collection, and object-oriented databases, without changing the interfaces. However, this use is relatively new and not yet widely adopted (this will probably change).

The C++ standard library defines a *default allocator* as follows:

```
namespace std {
template <typename T>
class allocator;
}
```

The default allocator is used as the default value everywhere an allocator can be used as an argument. It does the usual calls for memory allocation and deallocation; that is, it calls the *new* and *delete* operators. However, when or how often these operators are called is unspecified. Thus, an implementation of the default allocator might, for example, cache the allocated memory internally.

The default allocator is used in most programs. However, other libraries sometimes provide allocators to fit certain needs. In such cases, you must simply pass them as arguments. Only occasionally does it make sense to program allocators. In practice, the default allocator is typically used. The discussion of allocators is deferred until Chapter 19, which covers in detail not only allocators but also their interfaces.
