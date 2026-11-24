
First. To make this solution more efficient, we can use perfect forwarding inside the lambda that getNamedLogger returns. We don’t have to, but we can avoid some copies of strings or other resource-intensive objects when we forward them, saving additional allocations and copies. The example Listing 7.15 on page 212 is a possible C++17 implementation that uses perfect forwarding.

Now, getNamedLogger can be used by calling getNamedLogger with, for example, “Steering” as a parameter to create a logger for the steering gear. We store the result in an auto-variable steeringLogger. After that, we can use and invoke steeringLogger like a regular function. We can pass one or multiple values, which are processed by the print function inside the lambda getNamedLogger has created for us. The plus is that users refer to the variables steeringLogger and brakeLogger without the need to know about getNamedLogger and what value to pass as origin for which system.

```
1  // Logger for steering
2  auto steeringLogger = getNamedLogger("Steering"s);
3  // Logger for brakes
4  auto brakeLogger = getNamedLogger("Brake"s);
5  
6  steeringLogger("angle"s, 90); // Log a steering-related message
```

## 7.4.3 Forwarding variadic lambda arguments

Remember that auto stands for a template parameter. We can apply decltype on it to get back the type and supply this to std::forward. Admittedly, it is a small price to pay to bring decltype to the party, but it still is not as clean and simple as it should be. The goal is to write this like we would write a regular template, create a variadic pack called Ts, and use this with std::forward. No decltype necessary. In C++20, all we have to do is to add to the template head and switch from auto as a parameter type to the chosen Ts:

```
1  auto getNamedLogger(const std::string origin)
2  {
3      return [=]<typename... Ts>(Ts... args)
4      {
5          print(origin, std::forward<Ts>(args)...);
6  };
7  }
```

Now, we have a version of getNamedLogger with all the powers of templates and lambda in one. It is clean and easy to write and read.

## 7.5 Pack expansions in lambda init-captures

In the previous example of getNamedLogger, we assumed that only one parameter is passed when creating the logging function origin. This is a good pattern for many use cases, but what if getNamedLogger should accept more than one parameter? What if the number of parameters varies? Right, this sounds like a variadic template version of getNamedLogger. This could be useful if the origin comprises multiple items. For example, think about creating a logger for the brake system. The initial origin is "brake". If we want to distinguish whether the log message came from the left or the right side and from the front or back, we need three variables for a logger: "brake","left","front". There are other components where the initial single parameter origin is enough. A car has only one steering wheel, so potentially, this is a case where one parameter is sufficient.

To fulfill the new requirement, getNamedLogger needs to itself become a variadic template. All the origins are then captured by the lambda inside getNamedLogger, and the pack is expanded to the print function that the lambda executes. Here is a possible implementation:

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [=]<typename... Ts>(Ts &&... args)
    {
        print(origins..., std::forward<Ts>(args)...);
    };
}
```

With just a few tweaks, we managed to add the new requirements to getNamedLogger. There is a but. In §7.4.3 on page 213, we enhanced the former solution of getNamedLogger to perfectly forward to the print-function the variadic arguments that are passed to the lambda. This was for the arguments to the lambda itself. By making getNamedLogger a variadic template and letting the lambda capture the parameter pack of getNamedLogger, there is another opportunity to waste resources or to apply perfect forwarding. Assume that either we passed larger std::string objects as origins, perfect forwarding will save additional allocations. The same is true for any type that must allocate its internal resources. To manage our resources well, we have to find a way to move origins into the lambda. Or, more precisely, forward the arguments, as not every argument is validly moved.

## 7.2 C++14: Lambda init-capture

Lambda init-captures were introduced with C++14. They allow the creation of a new variable inside the lambda during its creation using the capture list. The type of such an init-capture is deduced by auto. It is unnecessary to choose a name different than the one that is used to initialized the init-capture.

```
int x = 3;

auto l1 = [y = x] // A lambda init-capture, creating a new variable y with x as value
{
    return y;
};

auto l2 = [x = x] // The same name of x inside the lambda
{
    return x;
};
// Here x refers to the x of the lambda, not to the x in the outer scope
```

Prior to C++20, there was no straightforward solution. Many of us have naturally tried to apply std::forward to the parameter pack in the capture list of the lambda using an init-capture, like this:

```
return [_origins=std::forward<Origins>(origins...)]
    <typename... Ts>(Ts... args)
```

There are other possible variations. In the end, a workable C++17 solution was to use std::tuple inside getNamedLogger. The lambda uses an init-capture tup to capture a std::tuple which contains the moved origins 1. Inside this first lambda, another lambda is required 2. This second lambda is supplied to std::apply inside our original lambda to expand all the values of the wrapping tuple. It receives the tuple elements as a pack in its parameter list _origins. In code, this looked like this:

```cpp
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    // 1 Create an init-capture of tuple and move origins into it
    return [tup = std::make_tuple(std::forward<Origins>(origins)...)]<typename... Ts>(Ts&&... args)
    {
        std::apply(
            // 2 A second lambda which is applied to the tuple values
            [&](const auto&... _origins) {
                print(_origins..., std::forward<Ts>(args)...);
            },
            tup);
    };
}
```

It works, but it is hard to explain the solution for a simple use case. C++20 allows us to use the syntax I said is the natural one. Pack expansions in init-captures allow us absolutely perfect forwarding of parameters and captures in case of a lambda. No additional distracting elements are required. This makes lambdas fit even better in the language. We can use them like any other element.

```cpp
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [..._origins = std::forward<Origins>(origins)]<typename... Ts>(Ts&&... args)
    {
        print(_origins..., std::forward<Ts>(args)...);
    };
}
```

We create a new pack in the lambda capture list and move or forward all arguments from the variadic function pack into the lambda. The only difference with the natural code I showed in Listing 7.21 on page 216 is that we must tell the compiler that `__origins` is a pack. To do that, we must add the ellipsis before the init-capturer, making it `...__origins`. If you remember that init-captures are implicitly auto variables, you can think of this as writing `auto...__origins`, which is consistent with how we use the ellipsis in other places.

```cpp
auto steeringLogger = getNamedLogger("Steering"s);
steeringLogger("angle"s, 90);

auto brakeLogger = getNamedLogger("Brake"s, "Left"s, "Front"s);
brakeLogger("force", 49);
```

In Listing 7.21 on page 216, we see how we can use `getNamedLogger`. With `steeringLogger`, we create a logger for the steering and use it below with additional arguments `angle` and `90`. The second logger object is `brakeLogger`. Here we see multiple parameters passed to `getNamedLogger` during creation. After that, we can invoke `brakeLogger` with multiple arguments.

## 7.6 Restricting lambdas with Concepts

Concepts apply to lambdas as well as to templates. We have seen that C++20 gives us lambdas with a template-head. Regarding Concepts, this means that we have three places where a restriction can appear. A lambda with a template head can restrict the template parameters by using a concept instead of either `typename` or `class` to declare a parameter. As with templates, the requires-clause can appear after the template-head, the same way as for a regular template. And last but not least, a lambda can have a trailing requires-clause.

How does this apply to `getNamedLogger`? For example, the arguments that are passed when constructing a logger, when `getNamedLogger` is called, are stored in the lambda. Things get interesting when we look at the lifetime of the variables passed to `getNamedLogger` and `getNamedLogger` itself. The arguments we pass to `getNamedLogger` must have a longer lifetime than `getNamedLogger`. Otherwise, we
