```
}
});
```

Considerations extend to the level of access control provided during inheritance. Public, protected, and private inheritance offer different visibility guarantees. Public inheritance models an “is-a” relationship, ensuring that the interface of the base class remains accessible. In contrast, protected inheritance restricts the access of base-class members to descendants, effectively allowing code reuse without exposing a full interface to the clients. Private inheritance is used when implementation reuse is desired without exposing the base class interface. The subtle differences in these modes are significant when designing class hierarchies intended for maintenance in large codebases.

Multiple inheritance introduces additional complexity, particularly in resolving ambiguities that arise when a derived class inherits from multiple base classes possessing overlapping member interfaces. The diamond problem exemplifies such ambiguity and is mitigated through virtual inheritance. Virtual inheritance ensures that only one instance of a common base class exists even when multiple paths lead to its inclusion, though it incurs additional runtime overhead and potential performance degradation due to additional pointer indirections and constructor complexity. Consider the following diamond inheritance example:

```
class Base {
public:
    Base() { /* Base initialization */ }
    virtual ~Base() = default;
};
```

```
class DerivedA : virtual public Base {
public:
    DerivedA() { /* DerivedA-specific initialization */ }
};
```

```
class DerivedB : virtual public Base {
public:
    DerivedB() { /* DerivedB-specific initialization */ }
};
```

```
class FinalDerived : public DerivedA, public DerivedB {
public:
    FinalDerived() { /* FinalDerived-specific initialization */ }
};
```