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

# 3.8 Ranges Concepts

Ranges are the first usage of Concepts (see Chapter 1 on page 17). Table 3.2 on page 123 provides an overview of the various range concepts we have, in addition