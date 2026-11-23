The output is as follows:
Original sequence: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Result: "2", "4", "6"

# # Range Factories

The ranges library provides the following range factories to construct views that produce elements lazily on demand:

| RANGE FACTORY | DESCRIPTION |
|---|---|
| empty_view | Creates an empty view. |
| single_view | Creates a view with a single given element. |
| iota_view | Creates an infinite or a bounded view containing elements starting with an initial value, and where each subsequent element has a value equal to the value of the previous element incremented by one. |
| repeat_view | Creates a view that repeats a given value. The resulting view can be unbounded (infinite) or bounded by a given number of values. |
| basic_istream_view
istream_view | Creates a view containing elements retrieved by calling the extraction operator, operator>>, on an underlying input stream. |

Just as with the range adapters from the previous section, the names in the range factories table are class names living in the std::ranges namespace, which you can directly create using their constructor. Alternatively, you can use the factory functions available in the std::ranges::views namespace. For example, the following two statements are equivalent and create an infinite view with elements 10, 11, 12, ... :

```
std::ranges::iota_view { 10 }
std::ranges::views::iota(10)
```

Let's look at a range factory in practice. The following example is loosely based on an earlier example, but instead of constructing a vector with 10 elements in it, this code uses the iota range factory to create a lazy infinite sequence of numbers starting at 10. It then removes all odd values, doubles the remaining elements, and finally only keeps the first ten elements that are subsequently output to the console using printRange().

```
// Create an infinite sequence of the numbers 10, 11, 12, ...
auto values { views::iota(10) };
// Filter out all odd values, leaving only the even values.
auto result { values | views::filter([](const auto value) { return value % 2 == 0; }); };
// Transform all values to their double value.
auto result2 { result | views::transform([](const auto& value) { return value * 2.0; }); };
// Take only the first ten elements.
auto result3 { result2 | views::take(10) };
printRange("Result: ", result3);
```