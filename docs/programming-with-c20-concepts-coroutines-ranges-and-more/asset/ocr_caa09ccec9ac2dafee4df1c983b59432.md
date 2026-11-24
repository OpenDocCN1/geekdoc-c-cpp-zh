In Listing 11.8 on page 294 we have the aggregate Resources, well in C++17 Resources is an aggregate, with the new C++20 rule it isn't anymore. But let's first go through what the idea behind Resources is. As the name of the type indicates, Resources holds some unique resources. Therefore Resources should not be copied. What would a copy of a file descriptor mean? Definitely not a good idea to allow copying in such a case. In A we see a typical pattern from C++17 and before, in which we delete the copy operation, and default the default constructor as well as the move constructor. With that, we keep move alive. A reasonable approach. I have often seen macros to achieve this result and to reduce repetition. We cannot create a base class NotCopyable and let Resources derive from it, because then we need to list the initializer of NotCopyable during creation of the object.

# Empty Base Optimization (EBO)

The term EBO refers to a technique in which a class A derives from another class B. If B does not contain any data members and those do not need memory, the compiler can optimize the size of B away. Usually, in C++, every object has a size of at least one. EBO is a special case, and often used in generic code when a class should be instantiable by a user-provided type to reflect properties of that type without occupying additional space. Passing an allocator is such an example.

With the C++20 rules Resources is no longer an aggregate. It contains a user-declared copy constructor, which by the C++20 rules, no longer makes it an aggregate. Does this mean we can no longer create a non-copyable aggregate in C++20? Well, not the same way as before, but there is a way. There is an interesting new kid on the block, in the form of a new attribute no_unique_address. It was designed for situations like this. Its purpose is that we can have a type in a class that does not occupy memory. Hence no unique address. This means that a type marked with no_unique_address can have a size of zero. There is a technique called EBO, which has been there since the beginning of C++, which has its downsides compared to no_unique_address.

```
struct NotCopyable {
    NotCopyable() = default;
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable(NotCopyable&&) = default;
};
```