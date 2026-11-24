+   - only public non-static data members;
+   - only base classes and functions which are not virtual.

That aggregates can have base classes was an update that C++17 brought us.

Another relaxation happened in C++14. Since then, aggregates can have equal or braced initializers for non-static data members, allowing us to initialize members directly in the aggregate as shown in the following listing:

```
struct Aggregate {
  int a = 5;   A Equal in-class initializer
  int b{7};    B Braced in-class initializer
};
```

# 8.1 C++11: User-provided vs. user-declared

What is the difference between a user-provided and a user-declared special member? If we just use =default to retain a default constructor, it is user-declared. Once we also provide the implementation, it is called user-provided.

```
struct UserProvided {
  UserProvided() {
    { /* ... */ }
  }
};

struct UserDeclared {
  UserDeclared() = default;
};
```

# 8.2 Designated initializers

Now that we reiterated what aggregates are let's talk about one interesting change C++20 made. To some extent, designate initializers are a C compatibility fix in an area where C and C++ were different for as long as C++ exists.