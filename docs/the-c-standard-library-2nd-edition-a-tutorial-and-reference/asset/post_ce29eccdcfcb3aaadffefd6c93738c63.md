
As usual, it's up to the programmer to ensure that the index is valid. Using an invalid index results in undefined behavior.

Note also that this class does not allow getting initialized by an array of a derived type. This reflects the fact that polymorphism does not work for plain arrays.

## Class default_delete<>

Let's look a bit into the declaration of class unique_ptr. Conceptually, this class is declared as follows:16

```
namespace std {
    // primary template:
    template <typename T, typename D = default_delete<T>>
    class unique_ptr
    {
    public:
        ...
        T& operator*() const;
        T* operator->() const noexcept;
        ...
    };

    // partial specialization for arrays:
    template<typename T, typename D>
    class unique_ptr<T[], D>
    {
    public:
        ...
        T& operator[](size_t i) const;
        ...
    }
}
```

Here, we can see that there is a special version of unique_ptr to deal with arrays. That version provides operator [] instead of operators * and -> to deal with arrays rather than single objects. But both use class std::default_delete<> as deleter, which itself is specialized to call delete[] instead of delete for arrays:

```
namespace std {
    // primary template:
    template <typename T> class default_delete {
    public:
        void operator()(T* p) const; // calls delete p
    };
    ...
    // partial specialization for arrays:
    template <typename T> class default_delete<T[]> {
    public:
        void operator()(T* p) const; // calls delete[] p
        ...
    };
}
```

16 In the C++ standard library, class unique_ptr is actually more complicated because some template magic is used to specify the exact return type for operators * and ->.

Note that default template arguments automatically also apply to partial specializations.

## Deleters for Other Associated Resources

When the object you refer to requires something other than calling delete or delete[], you have to specify your own deleter. Note, however, that the approach to defining a deleter differs slightly from that for shared_ptrs. You have to specify the type of the deleter as second template argument. That type can be a reference to a function, function pointer, or function object (see Section 6.10, page 233). If a function object is used, its “function call operator” () should be declared to take a pointer to the object.

For example, the following code prints an additional message before deleting an object with delete.

```
class ClassADeleter
{
public:
    void operator () (ClassA* p) {
        std::cout << "call delete for ClassA object" << std::endl;
        delete p;
    }
};
...
```

```
std::unique_ptr<ClassA, ClassADeleter> up(new ClassA());
```

To specify a function or a lambda, you have to either declare the type of the deleter as void(*)(T*) or std::function<void(T*)> or use decltype (see Section 3.1.11, page 32). For example, to use your own deleter for an array of ints specified as a lambda, this looks as follows:

```
std::unique_ptr<int, void(*)(int*)> up(new int[10],
[](int* p) {
    delete[] p;
});
```

or

```
std::unique_ptr<int, std::function<void(int*)>> up(new int[10],
    [] (int* p) {
        ...
        delete[] p;
    });
```

or

```
auto l = [] (int* p) {
    ...
    delete[] p;
};
std::unique_ptr<int, decltype(l)> up(new int[10], l);
```

To avoid having to specify the type of the deleter when passing a function pointer or a lambda, you could also use an alias template, a language feature provided since C++11 (see Section 3.1.9, page 27):

```
template <typename T>
using uniquePtr = std::unique_ptr<T, void(*)(T*)>; // alias template
...
```

```
uniquePtr<int> up(new int[10], [] (int* p) { // used here
    ...
    delete[] p;
});
```

This way, you would have more or less the same interface to specify deleters as for shared_ptrs.

Here is a complete example of using your own deleter:

```
// util/uniqueptr1.cpp
```

```
#include <iostream>
#include <string>
#include <memory> // for unique_ptr
#include <dirent.h> // for opendir(), ...
#include <cstring> // for strerror()
#include <cerrno> // for errno
using namespace std;
class DirCloser
{
public:
    void operator () (DIR* dp) {
        if (closedir(dp) != 0) {
            std::cerr << "OOPS: closedir() failed" << std::endl;
        }
    }
};

int main()
{
    // open current directory:
    unique_ptr<DIR, DirCloser> pDir(opendir("."));

    // process each directory entry:
    struct dirent *dp;
    while ((dp = readdir(pDir.get())) != nullptr) {
        string filename(dp->d_name);
        cout << "process " << filename << endl;
        ...
    }
}
```

Here, inside main(), we deal with the entries of the current directory, using the standard POSIX interface of opendir(), readdir(), and closedir(). To ensure that in any case the directory opened is closed by closedir(), we define a unique_ptr, which causes the DirCloser to be called whenever the handle referring to the opened directory gets destroyed. As for shared pointers, deleters for unique pointers may not throw. For this reason, we print only an error message here.

Another advantage of using a unique_ptr is that no copies are possible. Note that readdir() is not stateless, so it's a good idea to ensure that while using a handle to deal with a directory, a copy of the handle can't modify its state.

If you don't want to process the return value of closedir(), you could also pass closedir() directly as a function pointer, specifying that the deleter is a function pointer. But beware: The often recommended declaration

```
unique_ptr<DIR, int(*)(DIR*)> pdir(opendir("."),
closedir); // might not work
```

is not guaranteed to be portable, because closedir has extern "C" linkage, so in C++ code, this is not guaranteed to be convertible into int(*)(DIR*). For portable code, you would need an intermediate type definition like this:17

```
extern "C" typedef int (*DIRdeleter)(DIR*);
unique_ptr<DIR, DIRdeleter> pDir(opendir("."),
closedir); // OK
```

Note that closedir() returns an int, so we have to specify int(*)(DIR*) as the type of the deleter. Note, however, that a call through a function pointer is an indirect call, which is harder to optimize away.

See Section 15.12.3, page 822, for another example of using your own unique_ptr deleter to restore a redirected output buffer.

17 Thanks to Daniel Krügler for pointing this out.

## 5.2.6 Class unique_ptr in Detail

As introduced in Section 5.2.5, page 98, class unique_ptr provides the concept of a smart pointer with exclusive ownership semantics. Once a unique pointer has exclusive control, you cannot (accidentally) create a situation in which multiple pointers own the associated object. The major goal is to ensure that with the end of the pointer’s lifetime, the associated object gets deleted (or its resource gets cleaned up). This especially helps to provide exception safety. In contrast to shared pointers, a minimum space and time overhead is the focus of this class.

Class unique_ptr<> is templatized for the type of the object the initial pointer refers to and its deleter:

```
namespace std {
    template <typename T, typename D = default_delete<T>>
    class unique_ptr
    {
    public:
        typedef ... pointer; // maybe D::pointer
        typedef T element_type;
        typedef D deleter_type;
        ...
    };
}
```

A partial specialization for arrays is provided (note that by language rules, it has the same default deleter, which is default_delete<T[]> then):

```
namespace std {
    template <typename T, typename D>
    class unique_ptr<T[], D>
    {
    public:
        typedef ... pointer; // maybe D::pointer
        typedef T element_type;
        typedef D deleter_type;
        ...
    };
}
```

The element type T might be void so that the unique pointer owns an object with an unspecified type, like void* does. Note also that a type pointer is defined, which is not necessarily defined as T*. If the deleter D has a pointer typedef, this type will be used instead. In such a case, the template parameter T has only the effect of a type tag, because there is no member as part of class unique_ptr<> that depends on T; everything depends on pointer. The advantage is that a unique_ptr can thus hold other smart pointers.

If a unique_ptr is empty, it does not own an object, so get() returns the nullptr.

Table 5.7 lists all operations provided for unique pointers.
