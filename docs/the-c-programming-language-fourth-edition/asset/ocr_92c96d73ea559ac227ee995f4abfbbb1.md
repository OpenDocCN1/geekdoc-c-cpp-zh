```
void h()
{
f({1,2}); // OK: call f(S{1,2})
g({1,2}); // error : ambiguous
g(S{1,2}); // OK: call g(S)
g(SS{1,2}); // OK: call g(SS)
}
```

As in their use for initializing named variables (§6.3.5), lists can have zero, one, or more elements.

A {} -list is used to construct an object of some type, so the number of elements and their types must be what is required to construct an object of that type.

# 11.3.1 Implementation Model

ptg10564057

The implementation model for {} -lists comes in three parts:

+   * If the {} -list is used as constructor arguments, the implementation is just as if you had used a ()-list. List elements are not copied except as by-value constructor arguments.

+   * If the {} -list is used to initialize the elements of an aggregate (an array or a class without a constructor), each list element initializes an element of the aggregate. List elements are not copied except as by-value arguments to aggregate element constructors.