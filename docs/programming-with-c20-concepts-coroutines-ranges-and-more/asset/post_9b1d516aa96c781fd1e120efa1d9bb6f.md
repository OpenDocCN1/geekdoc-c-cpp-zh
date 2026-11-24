
In Listing 11.8 on page 294 we have the aggregate Resources, well in C++17 Resources is an aggregate, with the new C++20 rule it isn't anymore. But let's first go through what the idea behind Resources is. As the name of the type indicates, Resources holds some unique resources. Therefore Resources should not be copied. What would a copy of a file descriptor mean? Definitely not a good idea to allow copying in such a case. In A we see a typical pattern from C++17 and before, in which we delete the copy operation, and default the default constructor as well as the move constructor. With that, we keep move alive. A reasonable approach. I have often seen macros to achieve this result and to reduce repetition. We cannot create a base class NotCopyable and let Resources derive from it, because then we need to list the initializer of NotCopyable during creation of the object.

## Empty Base Optimization (EBO)

The term EBO refers to a technique in which a class A derives from another class B. If B does not contain any data members and those do not need memory, the compiler can optimize the size of B away. Usually, in C++, every object has a size of at least one. EBO is a special case, and often used in generic code when a class should be instantiable by a user-provided type to reflect properties of that type without occupying additional space. Passing an allocator is such an example.

With the C++20 rules Resources is no longer an aggregate. It contains a user-declared copy constructor, which by the C++20 rules, no longer makes it an aggregate. Does this mean we can no longer create a non-copyable aggregate in C++20? Well, not the same way as before, but there is a way. There is an interesting new kid on the block, in the form of a new attribute no_unique_address. It was designed for situations like this. Its purpose is that we can have a type in a class that does not occupy memory. Hence no unique address. This means that a type marked with no_unique_address can have a size of zero. There is a technique called EBO, which has been there since the beginning of C++, which has its downsides compared to no_unique_address.

```cpp
struct NotCopyable {
    NotCopyable() = default;
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable(NotCopyable&&) = default;
};
```

```cpp
struct Resources {
    int fileDescriptor;
    std::string messageID;

    [[no_unique_address]] NotCopyable
    nc; // Ensure not copyable, but move works
};

int main()
{
    Resources r1{3, "buffer"};

    //Resources r2{r1}; // Does not compile
}
```

For EBO, we must derive from the empty base class. In a lot of cases this makes no sense. In Listing 11.9 on page 295 Resources could derive from NotCopyable instead of having a data member nc of type NotCopyable. In that case, EBO is possible. However, now we say that NotCopyable is a base of Resources, which it isn't. We made the inheritance decision for efficiency reasons and not because there is an actual inheritance modeled. So we missed EBO, which we no longer have to do with [[no_unique_address]].

## 11.3 using enums

Class enums have been a valuable thing since C++11. As opposed to regular enums, their values are defined in the namespace of the enum. This helps us to keep our global namespace clean. One requirement that comes with class enums is that the enumerators need to be prefixed with the enum's name, which builds the namespace. This is the right thing in a lot of cases. However, imagine that you have to write a piece of code, where, in a narrow scope you need to access multiple if not all enumerators of such a class enum. Say you have a class enum Permission that contains the values Read, Write, and Execute. For a simple to_string function, you have to repeat the enum name three times. Listing 11.10 shows such an implementation.

```cpp
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    case Permission::Read: return "Read";
    case Permission::Write: return "Write";
    case Permission::Execute: return "Execute";
    }

    return "unknown";
}
```

With just three values, it is already nothing to cheer for, with even more enumerators, it gets really annoying. The main difference with other uses of class enums is that this time the scope is very narrow, only within the switch. Usually in C++, this is where you can use using to make all elements of a namespace visible in that scope. Unfortunately, up to C++17, this wasn't allowed for class enums. It is now in C++20, which allows you to refactor the code shown in Listing 11.10 to one that uses the new facility, by pulling all enumerations into the scope of the switch, as Listing 11.11 shows.

```cpp
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    using enum Permission;  // New use of using
    case Read: return "Read";
    case Write: return "Write";
    case Execute: return "Execute";
    }

    return "unknown";
}
```

As always, be careful with using and be sure to pull only what is really needed. The great advantage of class enums is that the enumerators are in a dedicated namespace.

## 11.4 conditional explicit

Another imbalance C++20 clears is the use of explicit. Before C++20, we could only state that a certain constructor or conversion operator is explicit. Recall that noexcept takes a condition to express whether a function is noexcept or not. While this sounds a bit weird, it is quite helpful in generic code, where a function’s noexcept behavior depends on a parameter type, for example. Let’s explore what we can do with explicit in C++20.

### 11.4.1 Writing a well-behaved wrapper

Have a look at the code in Listing 11.12. It shows two classes A and B. In A, you can see that it comes with an explicit conversion constructor and a non-explicit conversion operator, both using B. Now, if there is a function Fun accepting type A, this function can be called with an A object but not with a B object.

```cpp
struct B {};

struct A {
A() = default;
explicit A(const B&); // Marked explicit
operator B() const;
};

void Fun(A a);

void Use() {
Fun(A{});
// Fun(B{}); // Will not compile due to explicit ctor
}
```

Keeping the example of generic code, imagine you are writing a Wrapper that should wrap any type and model the wrapped type’s behavior. Listing 11.13 on page 299 shows such an approach.

```cpp
template<typename T>
struct Wrapper {
  template<typename U>
  Wrapper(const U&);
};

void Fun(Wrapper<A> a); // Takes Wrapper<A> now

void Use()
{
  Fun(A{});
  Fun(B{}); // Does compile!
}
```

First, Wrapper is a class template that comes with a conversion constructor to allow Wrapper being created with types convertible to the wrapped type. To test this solution, Fun now takes a Wrapper<A> instead of plain A, as you can see in Listing 11.14.

Although at a first glance it might not look as if it passes the tests, Fun is now callable with a B object. The issue is that even with Concepts, we need to write two conversion constructors, one that is marked explicit and the other that isn't. By using std::is_convertible_v, we can then direct to the matching conversion constructor. However, this requires nasty code duplication, which is required for each of these cases, meaning the conversion operator as well. This is what C++20 makes clear and easy to write, as you can see in Listing 11.14.

```cpp
template<typename T>
struct Wrapper {
  template<typename U>
  explicit(not std::is_convertible_v<U, T>) Wrapper(const U&);
};
```

With the power of a conditional explicit, all that is needed is std::is_convertible_v. No Concepts, no code duplication. The very same is applicable for a conversion constructor as well.

## 11.4.2 Communicate your intention, explicitly

Aside from what you just saw, the ability to easily create a well-behaved wrapper there is an additional angle to the new conditional explicit. Consider the code in Listing 11.5. Think about what you would say about this code in a code review.

```cpp
struct A {
A() = default;
explicit A(int);
};

struct B {
B() = default;
B(int);
};
```

My response is that I have to ask whether the constructor of B taking int is intentionally not explicit. With the code as presented, this isn't clear. Maybe there is a comment somewhere in the source code or in the commit message. Anyway, it is not where it is needed. This is where we can use conditional explicit without any conditional part, just as a static false.

```cpp
struct B {
B() = default;
explicit(false) B(int);
};
```

The code in Listing 11.16 now carries the intention of the author. You can still question whether it is the right decision in a code review, but the decision is explicitly visible.

- **Cliff notes**
  - Remember that you can use conditional explicit stating your intention that a certain constructor should not be explicit.
  - Mark only the dominant control flow path with either [[likely]] or [[unlikely]].
