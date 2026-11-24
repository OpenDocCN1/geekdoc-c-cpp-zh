
```cpp
auto filter = std::views::filter(numbers, is_odd);
auto transform =
    std::views::transform([](int n) { return n * 2; });
auto results = transform(filter);
```

In 3, we create a std::views::filter object filter passing the range numbers and the filter criteria. Next, we create a std::views::transform object in 6. As Listing 3.10 on page 113, the transform multiplies the values by two. We can use these two view objects together, as 8 shows. You could even use the pipe syntax here.

We can have three different syntaxes for creating a range adaptor. Yep, three. Did I already tell you that we are talking about C++ here? Anyway, here they are:

- range | adaptor(args...): What we saw in 8 in Listing 3.10 on page 113.
- adaptor(range, args...): This is what Listing 3.18 A shows.
- adaptor(args...)(range): The variant is used in 6 of Listing 3.10 on page 113.

Table 3.1 on page 120 provides an overview of existing range adaptors in the STL.

**Table 3.1: Existing range adaptors.**

| Adaptor | Description |
| :--- | :--- |
| views::all | Includes all elements of a range. |
| views::counted | Creates a subrange from an iterator and a count. |
| ranges::common_view | Converts a view into a common_range (see §3.3.1 on page 114). |
| ranges::drop_view | Skip the first N elements. |
| ranges::drop_while_view | Skip all elements as long as the predicate function returns true. |
| ranges::elements_view | Takes a tuple-like view and a template parameter N to create a view of the N'th element of each tuple. |
| ranges::filter_view | Filter using a predicate, only the matching elements are included. |
| ranges::join_view | Join the elements of multiple ranges into a single view. |
| ranges::ref_view | Reference the elements of some other range. |
| ranges::reverse_view | Process a view in reverse order. |
| ranges::split_view | Split a view based on a delimiter into several subranges. |
| ranges::take_view | Take only the first N elements and discard the rest. |
| ranges::take_while_view | Take only the elements from the beginning as long as the predicate function returns true. |
| ranges::transform_view | Apply a transformation function to all elements in a view. |
| ranges::keys_view | Get a view on the keys of a pair-like view. |
| ranges::values_view | Get a view on the values of a pair-like view. |

## 3.6.1 A custom range adaptor

We often aim to reduce duplications. Suppose we have code that uses a certain transformation in several places. For example, say we have a list of prices stored in a `std::vector`. We like to have various filters for them. One is to filter all prices with less than 10.00.

```cpp
const std::vector<double> prices(3.95, 6.0, 95.4, 10.95, 12.90, 5.50);
auto subView =
    prices |
    std::views::filter([](auto e) { return e < 10.00; }) |
    std::views::transform(
        [suffix](auto i) { return std::to_string(i) + suffix; });
```

But this is not the only place where we do some filtering on the price values. Yet all the time, we have to repeat the currency symbol. Maybe we have to deal with different currencies and therefore change the symbol, but the logic is the same. In Listing 3.19 on page 119, it is hard to see that the `transform` there adds a suffix.

With a custom range adapter, we can make this clear and let our code speak. We can create such a custom adaptor with the help of a lambda as shown in Listing 3.20.

```cpp
1 auto subView =
2 prices |
3 std::views::filter([](auto e) { return e < 10.0; })
4 // Use the adaptor as usual
5 | addCurrency(" €");
```

With `addCurrency`, we have a name that carries information. That is very valuable. This function takes a `std::string` with the currency symbol. You probably need a bit more sophisticated formatting because, for some currencies, the symbol goes before the number. Let's ignore this and talk about how we implement `addCurrency`. Listing 3.21 shows an implementation.

```cpp
1 // A function returning a callable
2 auto addCurrency(const std::string& suffix)
3 {
4 // Make sure you capture by copy!
5 return std::views::transform(
6 [suffix](auto i) { return std::to_string(i) + suffix; });
7 }
```

We are looking at a function that takes one parameter, the currency symbol. Inside this function `addCurrency`, in ⑤, there is the actual range adapter with the previously seen `std::views::transform`. `addCurrency` does the same job as before, except that the currency symbol is now a capture of the lambda. Be sure to capture by-copy here because this lambda is returned by `addCurrency`. That's it. We just created a custom range adapter, encapsulating a call to `std::views::transform`, which uses additional parameters to add data to the transformed range element. Of course, we can do the same thing for `filter` in case our application requires filtering for less than 10.00 more than once.

## 3.7 The new ranges namespaces

All the ranges parts are organized in new namespaces within std. They are organized as follows:

```
namespace std {
namespace ranges { /* ... */ // improved algorithms and views
namespace views { /* ... */
} // namespace views
} // namespace ranges

namespace views = ranges::views; // shortcut for the adaptors
} // namespace std
```

The main namespace is ranges. There we find all the new ranges elements as well as the range-compatible algorithms. Within this namespace, there is with views another namespace. All the range adaptors are located here. The third namespace, std::views, is a shortcut to access the range adaptors. That means that std::ranges::views and std::views contain the same elements, just spelled slightly differently.

For example, std::ranges::take_view becomes std::views::take. Postfixing take with view in a namespace already called view is kind of redundant. Hence the naming pattern is to drop _view from an adaptor in std::ranges.

> ### Why the new namespace for ranges?
>
> When you see ranges, especially the new namespace that you must now type every time, a question like why a new namespace often comes up. The answer is that the behavior and guarantees of some algorithms are different with ranges. Now, C++ is backward-compatible, and we don't want to break existing code. Even if breakage here would mean that the code still compiles but the run-time behavior or the result changes. Why not provide additional overloads, you ask? See §3.10 on page 124 for that, but in short, range algorithms are function objects compared to algorithms being functions. If that's not enough, in some cases, parameters were removed, making overloads even without function objects difficult. Effectively being a source for errors.

![](img/bbaff37bce544830ce49dff9e08d5e59_123_0.png)

Figure 3.2: The iterator categories and their relationship.

**Table 3.2: Range concepts.**

| Concept | Description |
| :--- | :--- |
| ranges::range | Ensure a type provides a begin iterator and an end sentinel to be a range. |
| ranges::borrowed_range | A range-type where the iterators are obtained from an expression of it that can be returned safely without danger of dangling. |
| ranges::sized_range | A range that provides a size function with constant time. |
| ranges::view | A range that is a view, which has constant time copy/move/assignment. |
| ranges::input_range | A range that satisfies input_iterator. |
| ranges::output_range | A range that satisfies output_iterator. |
| ranges::forward_range | A range that satisfies forward_iterator. |
| ranges::bidirectional_range | A range that satisfies bidirectional_iterator. |
| ranges::random_access_range | A range that satisfies random_access_iterator. |
| ranges::contiguous_range | A range that satisfies contiguous_iterator. |
| ranges::common_range | A range where begin and end have the same type(see §3.3.1 on page 114). |
| ranges::viewable_range | Such a range can be safely converted into a view. |

## 3.8 Ranges Concepts

Ranges are the first usage of Concepts (see Chapter 1 on page 17). Table 3.2 on page 123 provides an overview of the various range concepts we have, in addition to what we saw earlier in Table 1.3 on page 63.

## 3.9 Views

Views are a radical change in how we can use STL algorithms. They provide on-demand computation. They generate their elements (iota) or refer to them from elsewhere.

## 3.10 Creating a custom range

Let's take a moment and peek behind the curtains of ranges. In this section, we will explore how we can create a custom view, including its corresponding range adaptor. For the sake of simplicity, we will (re)implement take_view, which is also present in the STL.

The goal is that the following code compiles and gives the correct result, as it would with std::views::take:

```cpp
const std::vector<int> n{2, 3, 5, 6, 7, 8, 9};
auto v = n | rv::filter(is_even) | views::custom_take(2);
std::ranges::copy(v,
    std::ostream_iterator<int>(std::cout, " "));
```

### 3.10.1 Implementing the view

The first step is to implement the actual view to a range. In this view, we need to store the range and the number of elements this view should process from the range. While implementing this, we apply the range concepts which are available in C++20.
