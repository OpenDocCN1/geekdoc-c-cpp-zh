# ## 2.4.3.2 Invariants

The use of exceptions to signal out-of-range access is an example of a function checking its argument and refusing to act because a basic assumption, a *precondition*, didn't hold. Had we formally specified `Vector`'s subscript operator, we would have said something like “the index must be in the [0:size()) range,” and that was in fact what we tested in our `operator[]()`. However when we define a function, we should consider what its preconditions are and if feasible test them (see §12.4, §13.4).

However, `operator[]()` operates on objects of type `Vector` and nothing it does makes any sense unless the members of `Vector` have “reasonable” values. In particular, we did say “`elem` points to an array of `sz` doubles” but we only said that in a comment. Such a statement of what is assumed to be true for a class is called a *class invariant*, or simply an *invariant*. It is the job of a constructor to establish the invariant for its class (so that the member functions can rely on it) and for the member functions to make sure that the invariant holds when they exit. Unfortunately, our `Vector` constructor only partially did its job. It properly initialized the `Vector` members, but it failed to check that the arguments passed to it made sense. Consider:

```
```cpp
Vector v(-27);
```
```

This is likely to cause chaos. Here is a more appropriate definition:

```
```cpp
Vector::Vector(int s
{
    if (s<0) throw length_error{};
    elem = new double[s];
    sz = s;
}
```
```

I use the standard-library exception `length_error` to report a non-positive number of elements because some standard-library operations use that exception to report problems of this kind. If operator `new` can’t find memory to allocate, it throws a `std::bad_alloc`. We can now write:

```
```cpp
void test()
{
    try {
        Vector v(-27);
    catch (std::length_error) {
        // handle length size
    }
    catch (std::bad_alloc) {
        // handle memory exhaustion
    }
}
```
```

You can define your own classes to be used as exceptions and have them carry arbitrary information from a point where an error is detected to a point where it can be handled (§13.5).

Often, a function has no way of completing its assigned task after an exception is thrown. Then, “handling” an exception simply means doing some minimal local cleanup and rethrowing the exception (§13.5.2.1).