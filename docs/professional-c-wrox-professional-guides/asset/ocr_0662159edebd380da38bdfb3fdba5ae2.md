```
void operator delete[] (void* ptr, const nothrow_t&) noexcept;
void operator delete(void* p, void*) noexcept;
void operator delete[] (void* p, void*) noexcept;
```

# Overloading operator new and operator delete

You can actually replace the global operator new and operator delete routines if you want. These functions are called for every new-expression and delete-expression in the program, unless there are more specific routines in individual classes. However, to quote Bjarne Stroustrup, “... replacing the global operator new and operator delete is not for the fainthearted.” (The C++ Programming Language, Third Edition, Addison-Wesley, 1997). We don’t recommend it either!

> If you fail to heed our advice and decide to replace the global operator new, keep in mind that you cannot put any code in the operator that makes a call to new: this will cause an infinite loop. For example, you cannot write a message to the console with cout.

A more useful technique is to overload operator new and operator delete for specific classes. These overloaded operators will be called only when you allocate and deallocate objects of that particular class. Here is an example of a class that overloads the four non-placement forms of operator new and operator delete:

```
#include <new>
class MemoryDemo
{
public:
    MemoryDemo() {}
    virtual ~MemoryDemo() {}
    void* operator new(std::size_t size);
    void operator delete(void* ptr) noexcept;
    void* operator new[](std::size_t size);
    void operator delete[](void* ptr) noexcept;
    void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
    void operator delete(void* ptr, const std::nothrow_t&) noexcept;
    void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
    void operator delete[](void* ptr, const std::nothrow_t&) noexcept;
};
```

Code snippet from Memory\MemoryDemo.b

Here are simple implementations of these operators that pass the argument through to calls to the global versions of the operators. Note that nothrow is actually a variable of type nothrow_t:

```
void* MemoryDemo::operator new(size_t size)
{
    cout << "operator new" << endl;
    return ::operator new(size);
}
```