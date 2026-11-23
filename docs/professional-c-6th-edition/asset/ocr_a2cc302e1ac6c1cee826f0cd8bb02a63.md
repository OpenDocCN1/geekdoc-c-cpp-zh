```
} else {
    println("That number is not in the vector.");
}
```

# Set Algorithms

The set algorithms work on any sorted range. The `includes()` algorithm implements standard subset determination, checking whether all the elements of one sorted range are included in another sorted range, in any order.

The `set_union()`, `set_intersection()`, `set_difference()`, and `set_symmetric_difference()` algorithms implement the standard semantics of those operations. In set theory, the result of a union is all the elements in either set. The result of an intersection is all the elements that are in both sets. The result of a difference is all the elements in the first set but not the second. The result of a symmetric difference is the “exclusive or” of sets: all the elements in one, but not both, sets.

> WARNING Make sure that your result range is large enough to hold the result of the operations. For `set_union()` and `set_symmetric_difference()`, the result is at most the sum of the sizes of the two input ranges. For `set_intersection()`, the result is at most the size of the smallest input range, and for `set_difference()` it’s at most the size of the first range.

> WARNING You can’t use common ranges from associative containers, including `sets`, to store the results because they don’t allow changes to their keys.

Let’s look at these set algorithms in action. First, a constrained `DumpRange()` function template is defined to write elements of a given range to the standard output stream; it is implemented as follows. `ranges::subrange()` converts a common range, given as a pair of iterators, to a range, which can then be passed to `println()`.

```
template <forward_iterator Iterator>
void DumpRange(string_view message, Iterator begin, Iterator end)
{
    println("{{}}", message, ranges::subrange(begin, end));
}
```

With this helper function defined, here are examples on using the set algorithms:

```
vector<int> vec1, vec2, result;
println("Enter elements for set 1:");
populateContainer(vec1);
println("Enter elements for set 2:");
populateContainer(vec2);
```