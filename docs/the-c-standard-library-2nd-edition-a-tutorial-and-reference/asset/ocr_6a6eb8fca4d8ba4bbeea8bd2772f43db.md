# 5.2.7 Class auto_ptr

Unlike C++11, the C++98 standard library provided only one smart pointer class, auto_ptr, which is deprecated since C++11. Its goal was to provide the semantics that unique_ptr now does. However, class auto_ptr introduced a few problems:

+   - At the time of its design, the language had no move semantics for constructors and assignment operators. However, the goal was still to provide the semantics of ownership transfer. As a result, copy and assignment operators got a move semantic, which could cause serious trouble, especially when passing an auto_ptr as argument.
+   - There was no semantic of a deleter, so you could use it only to deal with single objects allocated with new.
+   - Because this was initially the only smart pointer provided by the C++ standard library, it was often misused, especially assuming that it provided the semantics of shared ownership as class shared_ptr does now.

Regarding the danger of unintended loss of ownership, consider the following example, consisting of a naive implementation of a function that prints the object to which an auto_ptr refers:

```
// this is a bad example
template <typename T>
void bad_print(std::auto_ptr<T> p) // p gets ownership of passed argument
{
    // does p own an object ?
    if (p.get() == NULL) {
        std::cout << "NULL";
    }
    else {
        std::cout << *p;
    }
} // Oops, exiting deletes the object to which p refers
```

Whenever an auto_ptr is passed to this implementation of bad_print(), the objects it owns, if any, are deleted. The reason is that the ownership of the auto_ptr that is passed as an argument is passed to the parameter p, and p deletes the object it owns on function exit. This is probably not the programmer's intention and would result in fatal runtime errors:

```
std::auto_ptr<int> p(new int);
*p = 42; // change value to which p refers
bad_print(p); // Oops, deletes the memory to which p refers
*p = 18; // RUNTIME ERROR
```

That behavior especially applies when passing an auto_ptr to a container. With unique_ptr, such a mistake is no longer possible, because you explicitly would have to pass the argument with std::move().