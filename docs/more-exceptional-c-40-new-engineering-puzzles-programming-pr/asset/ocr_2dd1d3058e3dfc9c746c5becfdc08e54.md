The above trick relies on three things:

+   1. Yes and No have different sizes. This is guaranteed by having a Yes contain an array of more than one No object. (And anyway, two negatives sometimes do make a positive. This time it’s not really a No no.)

+   2. Overload resolution and determining the value of sizeof are both performed at compile time, not runtime.

+   3. Enum values are evaluated, and can be used, at compile time.

Let's analyze the enum definition in more detail. First, the innermost part is:

```
Test(static_cast<D*>(0))
```

All this does is mention a function named Test and pretend to pass it a D*—in this case, a suitably cast null pointer will do. Note that nothing is actually being done here, and no code is being generated, so the pointer is never dereferenced or, for that matter, even actually created. All we're doing is creating a typed expression. Now, the compiler knows what D is, and will apply overload resolution at compile time to decide which of the two overloads of Test() ought to be chosen. If a D* can be converted to a B*, then Test( B* ), which returns a Yes, would get selected; otherwise, Test( ... ), which returns a No, would get selected.

The obvious next step, then, is to check which overload would get selected:

```
sizeof(Test(static_cast<D*>(0))) == sizeof(Yes)
```

This expression, still evaluated entirely at compile time, will yield 1 if a D* can be converted to a B*, and 0 otherwise. That's pretty much all we want to know, because a D* can be converted to a B* if and only if D is derived from B, or D is the same as B.

So now that we've calculated what we need to know, we just need to store the result someplace. The said "someplace" has to be a place that can be set and the value used, all at compile time. Fortunately, an enum fits the bill nicely:

```
enum { Is = sizeof(Test(static_cast<D*>(0))) == sizeof(Yes) };
```

In this case, for our Cloneable purposes, we don't care if D and B are the same type. We just want to know whether a D can be used polymorphically as a B, and that's what's being tested in IsDerivedFrom1. It's truly true that a B can be used as a B.

That's it. We can now use this facility to help build an answer to the question, to wit:

```
// Example 4-3(a), continued: Using IsDerivedFrom1
// helper to enforce derivation from Cloneable
//
template<typename T>
class X
```

+   5. Or B happens to be void.