return a sentinel. All classic iterators are a common_range. Most STL types have a common_range constructor.

Have a look at Listing 3.13. This example shows a use of C++20's ranges together with std::accumulate, a not yet rangified algorithm.

```
```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v | views::take_while([](int x) { return x > 5; });
const auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```
```

This code, while seeming plausible, does not compile. The reason is that take_while returns a C++20 range with a sentinel type for end. However, std::accumulate expects a common_range. In these cases, we need to use std::views::common to help us in creating a common_range from a C++20 range, as shown in Listing 3.14.

```
```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v |
    std::views::take_while([](int x) { return x > 5; })
    // View with harmonized iterator types
    |
    std::views::common ;

auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```
```

Here, we can see that all we need to do is to pipe the result of take_while into std::views::common.

# ## 3.3.2 A sized_range

A sized_range knows its size in constant time, using the size member function.