# Table 3.1: Existing range adapters.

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

```
[suffix](auto i) { return std::to_string(i) + suffix; };
```

But this is not the only place where we do some filtering on the price values. Yet all the time, we have to repeat the currency symbol. Maybe we have to deal with