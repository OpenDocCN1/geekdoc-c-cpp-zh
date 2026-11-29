```
// no more sharing
}
// ... now we can safely write to our own copy of rep ...
}
```

Like any other technique, copy-on-write is not a panacea, but it can be an effective combination of the simplicity of true copy and the efficiency of shallow copy.

# 17.5.1.4 Slicing

A pointer to a derived class implicitly converts to a pointer to its public base class. When applied to a copy operation, this simple and necessary rule (§3.2.4, §20.2) leads to a trap for the unwary.

Consider:

```
struct Base {
int b;
Base(const Base&);
// ...
};
struct Derived : Base {
int d;
Derived(const Derived&);
// ...
};
```