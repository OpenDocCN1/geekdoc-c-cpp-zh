
![](img/635f34fb26e1a64d26e9e1f28a5b522d_118_0.png)

Figure 3.1: The pull model is shown in Listing 3.10 on page 113. First transform pulls a number from filter which itself fetches the number from the variable numbers.

> Because std::string_view comes with different constructors, it can be constructed from C-style strings, std::string, or a pointer and length. We can access the data with the usual candidates with data and the length with size. Of course, a std::string_view is usable in a range-based for-loop.

A view pulls the data only when needed, making a view a lazy range that is cheap to create. It must have move construction, move assignment, and destruction at a constant time. So all these methods should have O(1). Optionally, a view can have a copy constructor and copy assignment operator if they satisfy O(1) as well. The primary goal of views is to be cheap and fast such that all operations have a constant time. Sometimes, people refer to this as the pull model because the data is pulled when needed. Figure 3.1 illustrates the pull with a short pipeline.

The most important thing about views comes with the name. They are only views of some other data. A view doesn't own its elements! We must ensure that the data a view uses lives longer than the view itself. Otherwise, we have UB.

## 3.6 A range adaptor

The last ingredient ranges need are range adaptors. Their purpose is to transform ranges into views and, by that, allow us to create the nice function programming style pipelines we have already seen in Listing 3.10 on page 113. There, we already saw the first range adaptors in the form of filter and transform.

Although the pipe syntax is the most frequently used, there is another way. We can create range adaptors like objects and pass them to each other. Passing the desired range directly is possible:

```
auto filter = std::views::filter(numbers, is_odd);
auto transform =
std::views::transform([](int n) { return n * 2; });
auto results = transform(filter);
```

In 4, we create a std::views::filter object filter passing the range numbers and the filter criteria. Next, we create a std::views::transform object in 6. As in Listing 3.10 on page 113, the transform multiplies the values by two. We can use these two view objects together, as 8 shows. You could even use the pipe syntax here. We can have three different syntaxes for creating a range adaptor. Yep, three. Did I already tell you that we are talking about C++ here? Anyway, here they are:

- range | adaptor(args...): What we saw in 8 in Listing 3.10 on page 113.
- adaptor(range, args...): This is what Listing 3.18 8 shows.
- adaptor(args...)(range): The variant is used in 8 of Listing 3.10 on page 113.

Table 3.1 on page 120 provides an overview of existing range adaptors in the STL.

### 3.6.1 A custom range adaptor

We often aim to reduce duplications. Suppose we have code that uses a particular transformation in several places. For example, say we have a list of prices stored in a std::vector. We like to have various filters for them. One is to filter all prices with less than 10 €.

```
const std::vector prices{3.95, 6.0, 95.4, 10.95, 12.90, 5.50};
auto subView =
prices |
std::views::filter([](auto e) { return e < 10.00; }) |
std::views::transform(
[suffix](auto i) { return std::to_string(i) + suffix; });
```

### Table 3.1: Existing range adapters.

| Adapter | Description |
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

But this is not the only place where we do some filtering on the price values. Yet, all the time, we have to repeat the currency symbol. Maybe we have to deal with different currencies and, therefore, change the symbol, but the logic is the same. In Listing 3.19 on page 119, it is hard to see that the transform adds a suffix. With a custom range adaptor, we can make this clear and let our code speak. We can create such a custom adaptor with the help of a lambda as shown in Listing 3.20 on page 121.

```
auto subView =
    prices |
    std::views::filter([](auto e) { return e < 10.0; })
    A Use the adapter as usual
    | addCurrency("€");
```

With addCurrency, we have a name that carries information. That is very valuable. This function takes a std::string with the currency symbol. You probably need a bit more sophisticated formatting because for some currencies, the symbol goes before the number. Let's ignore this and talk about how we implement addCurrency. Listing 3.21 shows an implementation.

```
A function returning a callable
auto addCurrency(const std::string& suffix)
{
    Make sure you capture by copy!
    return std::views::transform(
        [suffix](auto i) { return std::to_string(i) + suffix; });
}
```

We are looking at a function that takes one parameter, the currency symbol. Inside this function addCurrency, in B, there is the actual range adapter with the previously seen std::views::transform. addCurrency does the same job as before, except that the currency symbol is now a capture of the lambda. Be sure to capture by-copy here because this lambda is returned by addCurrency. That's it. We just created a custom range adapter, encapsulating a call to std::views::transform, which uses additional parameters to add data to the transformed range element. Of course, we can do the same for the filter if our application requires filtering for less than 10.00 more than once.

## 3.7 The new ranges namespaces

All the ranges parts are organized in new namespaces within std. They are organized as follows:

```
namespace std {
namespace ranges { /* ... */ // improved algorithms and views
namespace views {
/* ... */ // namespace views
} // namespace ranges

namespace views = ranges::views; // shortcut for the adaptors
} // namespace std
```

The main namespace is ranges, in which we find all the new ranges elements as well as the range-compatible algorithms. Within this namespace, there is with views another namespace. All the range adaptors are located here. The third namespace, std::views, is a shortcut to access the range adaptors. That means that std::ranges::views and std::views contain the same elements, just spelled slightly differently.

For example, std::ranges::take_view becomes std::views::take. Postfixing take with view in a namespace already called view is kind of redundant. Hence, the naming pattern is to drop _view from an adaptor in std::ranges.

> **Why the new namespace for ranges?**
> 
> When you see ranges, especially the new namespace, you now type every time a question like why is a new namespace often comes up.
> The answer is that the behavior and guarantees of some algorithms are different with ranges. Now, C++ is backward-compatible, and we don't want to break existing code. Even if breakage here would mean that the code still compiles but the run-time behavior or the result changes. Why not provide additional overloads, you ask? See §3.10 on page 125 for that, but in short, range algorithms are function objects compared to algorithms as building functions. If that's not enough, in some cases, parameters were removed, making overloads difficult even without function objects. Effectively being a source of errors.

## 3.8 Ranges Concepts

Ranges are the first usage of Concepts (see Chapter 1 on page 17). Table 3.2 on page 123 provides an overview of the various range concepts we have, in addition
