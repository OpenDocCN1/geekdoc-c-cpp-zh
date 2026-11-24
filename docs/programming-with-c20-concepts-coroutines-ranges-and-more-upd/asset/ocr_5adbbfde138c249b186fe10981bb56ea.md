former solution of getNamedLogger to perfectly forward to the print-function the variadic arguments that are passed to the lambda. This was for the arguments to the lambda itself. By making getNamedLogger a variadic template and letting the lambda capture the parameter pack of getNamedLogger, there is another opportunity to waste resources or to apply perfect forwarding. Assume that either we passed larger std::string objects as origins, perfect forwarding will save additional allocations. The same is true for any type that must allocate its internal resources. To manage our resources well, we have to find a way to move origins into the lambda. Or, more precisely, forward the arguments, as not every argument is validly moved.

# 7.2 C++14: Lambda init-capture

Lambda init-captures were introduced with C++14. They allow the creation of a new variable inside the lambda during its creation using the capture list. The type of such an init-capture is deduced by auto. It is unnecessary to choose a name different than the one that is used to initialized the init-capture.

```
int x = 3;

auto l1 = [y = x]  A lambda init-capture, creating a new variable y with x as value
} return y; }

auto l2 = [x = x]  The same name of x inside the lambda
{
    return x;
};
Here x refers to the x of the lambda, not to the x in the outer scope
```

Prior to C++20, there was no straightforward solution. Many of us have naturally tried to apply std::forward to the parameter pack in the capture list of the lambda using an init-capture, like this:

```
return [_origins=std::forward<Origins>(origins...)]
    <typename... Ts>(Ts... args)
```

There are other possible variations. In the end, a workable C++17 solution was to use std::tuple inside getNamedLogger. The lambda uses an init-capture tup