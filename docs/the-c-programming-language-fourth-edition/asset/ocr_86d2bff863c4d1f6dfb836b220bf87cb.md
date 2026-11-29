The protection of private data relies on restriction of the use of the class member names. It can therefore be circumvented by address manipulation (§7.4.1) and explicit type conversion (§11.5).

But this, of course, is cheating. C++ protects against accident rather than deliberate circumvention (fraud). Only hardware can offer perfect protection against malicious use of a general-purpose language, and even that is hard to do in realistic systems.

# 16.2.4 class and struct

The construct

```
class X { ... };
```

is called a class definition; it defines a type called X. For historical reasons, a class definition is often referred to as a class declaration. Also, like declarations that are not definitions, a class definition can be replicated in different source files using #include without violating the one-definition rule (§15.2.3).

By definition, a struct is a class in which members are by default public; that is, struct S { /* ... */ };

ptg10564057

is simply shorthand for

```
class S { public: /* ... */ };
```

These two definitions of S are interchangeable, though it is usually wise to stick to one style.

Which style you use depends on circumstances and taste. I tend to use struct for classes that I think of as “just simple data structures.” If I think of a class as “a proper type with an invariant,” I use class. Constructors and access functions can be quite useful even for structs, but as a shorthand rather than guarantors of invariants (§2.4.3.2, §13.4).