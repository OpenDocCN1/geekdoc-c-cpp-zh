```
int main()
{
    C c;
    std::shared_ptr<C> sp(new C);

    // bind() uses callable objects to bind arguments:
    std::bind(func,77,33);             // calls: func(77,33)
    std::bind(1,77,33);                // calls: 1(77,33)
    std::bind(C(),77,33)();            // calls: C::operator()(77,33)
    std::bind(&c::memfunc,c,77,33)();  // calls: c.memfunc(77,33)
    std::bind(&c::memfunc,sp,77,33)(); // calls: sp->memfunc(77,33)

    // async() uses callable objects to start (background) tasks:
    std::async(func,42,77);            // calls: func(42,77)
    std::async(1,42,77);               // calls: 1(42,77)
    std::async(c,42,77);               // calls: c::operator()(42,77)
    std::async(&c::memfunc,&c,42,77);  // calls: c.memfunc(42,77)
    std::async(&c::memfunc,sp,42,77);  // calls: sp->memfunc(42,77)
}
```

As you can see, even smart pointers (see Section 5.2, page 76) can be used to pass an object a member function is called for. See Section 10.2.2, page 487, for details about std::bind() and Section 18.1, page 946, for details about std::async().
To declare callable objects, in general class std::function<> can be used (see Section 5.4.4, page 133).

# ## 4.5 Concurrency and Multithreading

Before C++11, there was no support for concurrency in the language and the C++ standard library, although implementations were free to give some guarantees. With C++11, this has changed. Both the core language and the library got improvements to support concurrent programming.

The following apply in the core language, for example:

+   - We now have a memory model, which guarantees that updates on two different objects used by two different threads are independent of each other. Before C++11, there was no guarantee that writing a char in one thread could not interfere with writing another char in another thread (see section “The memory model” in [Stroustrup:C++0x]).
+   - A new keyword, thread_local, was introduced for defining thread-specific variables and objects.

In the library, we got the following:

+   - Some guarantees regarding thread safety
+   - Supporting classes and functions for concurrency (starting and synchronizing multiple threads)