```
int x = 3;

auto l1 = [y = x] // A A lambda init-capture, creating a new
             // variable y with x as value
            { return y; };

auto l2 = [x = x] // B The same name of x inside the lambda
             ] {
             return x;
            }; // Here x refers to the x of the lambda, not
               // to the x in the outer scope
```

Prior to C++20, there was no straightforward solution. Many of us have naturally tried to apply std::forward to the parameter pack in the capture list of the lambda using an init-capture, like this:

```
return [origins=std::forward<Origins>(origins)...]
         <typename... Ts>(Ts... args)
```

There are other possible variations. In the end, a workable C++17 solution was to use std::tuple inside getNamedLogger. The lambda uses an init-capture tup to capture a std::tuple which contains the moved origins ①. Inside this first lambda, another lambda is required ②. This second lambda is supplied to std::apply inside our original lambda to expand all the values of the wrapping tuple. In its parameter list origins, it receives the tuple elements as a pack. In code, this looked like this:

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    // Create an init-capture of tuple and move origins into it
    return [tup = std::make_tuple(std::forward<Origins>(origins)...)
           <typename... Ts>(Ts &... args)
    {
        std::apply(
```