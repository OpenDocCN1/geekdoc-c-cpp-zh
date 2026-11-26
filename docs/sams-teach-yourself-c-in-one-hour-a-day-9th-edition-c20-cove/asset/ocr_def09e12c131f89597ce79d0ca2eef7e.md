```
42: // sending Tuna as Fish
43: MakeFishSwim(myDinner);
44:
45: // sending Carp as Fish
46: MakeFishSwim(myLunch);
47:
48: return 0;
49: }
```

# Output

Tuna swims!
Carp swims!

# Analysis

The implementation of the function `MakeFishSwim(Fish&)` has not changed one bit since Listing 11.1. However, the output it produces is dramatically different. For one thing, `Fish::Swim()` has not been invoked at all because of the presence of overriding variants `Tuna::Swim()` and `Carp::Swim()` that have taken priority over `Fish::Swim()`, because the latter has been declared as a `virtual` function. This is a very important development. It implies that even without knowing the exact type of `Fish` being handled, the implementation `MakeFishSwim()` could result in different implementations of `Swim()` defined in different derived classes being invoked, given only a base class instance.

This is polymorphism: treating different fishes as a common type `Fish` but ensuring that the right implementation of `Swim()` supplied by the derived types is executed.

# Need for Virtual Destructors

There is a more sinister side to the feature demonstrated by Listing 11.1: unintentionally invoking base class functionality of an instance of type derived, when a specialization is available. What happens when a function calls the operator `delete` using a pointer of type `Base*` that actually points to an instance of type `Derived`?

Which destructor would be invoked? See Listing 11.3.

# Input

# Listing 11.3 A Function That Invokes the Operator `delete` on `Base*`

```
0: #include <iostream>
1: using namespace std;
2:
3: class Fish
4: {
5: public:
```