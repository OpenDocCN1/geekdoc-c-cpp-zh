```
Stub& operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && validReturnType)
{
    return *this;
}

Operator plus with invalid return type
int operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && not validReturnType)
{
    return {};
}

Create the different stubs from the class template
using NoAdd = Stub<true, false, true>;
using ValidClass = Stub<true, true, true>;
using NotNoexcept = Stub<false, true, true>;
using DifferentReturnType = Stub<true, true, false>;
```

Here, Stub is a class template with three NTTPs A. The first one, nexcept, controls whether the implementation of operator+ in Stub is noexcept. The second parameter, operatorPlus, uses a trailing requires clause on operator+ in Stub to enable or disable the operator. Last, validReturnType decides whether the return type of operator+ is Stub, and by that, valid according to our requirements for Addable, or int. The choice for int is arbitrary. All that's needed is something different than Stub.

At the bottom of Listing 1.12 on page 32 at D, you can see more meaningful using aliases for the different combinations of Stub. For example, I cannot easily recall what Stub<true, false, true> does. Still, I understand that ValidClass implies that this type should be accepted by Addable.

Well, that's it, at least at the mocking part. With that we have everything we need to start writing tests, which Listing 1.13 shows.

```
Assert that mixed types are not allowed
static_assert(not Addable<int, double>);

Assert that Add is used with at least two parameters
static_assert(not Addable<int>);
```