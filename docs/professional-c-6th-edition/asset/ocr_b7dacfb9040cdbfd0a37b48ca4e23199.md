# # Ranges Library

The ranges library makes it easier and more elegant to work with sequences of elements. Ranges provide nicer and easier-to-read syntax and eliminate the possibility of mismatching begin/end iterators. Additionally, range adapters allow you to lazily transform and filter underlying sequences, and range factories are provided to build up ranges.

Most algorithms discussed in the previous sections have variants that work with ranges in addition to iterators. Those variants are often called range-based algorithms or constrained algorithms because they have proper template type parameter constraints in the form of concepts. This allows the compiler to issue better error messages if such a constrained algorithm is used wrongly.

Additionally, C++23 introduces the following algorithms that are available only in a constrained variant. All of them have a linear complexity.

| NAME | SYNOPSIS |
|---|---|
| contains() | Returns true if a given range contains a given value, |
| contains_subrange() | respectively, a given subrange, false otherwise. |
| starts_with() ends_with() | Returns true if a given range starts, respectively, ends with another given range, false otherwise. |
| find_last() find_last_if() find_last_if_not() | Finds the last element in a given range that either matches a given value, or for which a given predicate returns true, or for which a given predicate returns false. The result is a subrange starting at the found element until the end of the range. |
| fold_left() fold_left_first() fold_right() fold_right_last() fold_left_with_iter() fold_left_first_with_iter() | Folds the elements of a given range left or right. fold_left() and fold_right() accept an initial value as one of their arguments, and return the result of the fold operation. fold_left_first() uses the first element in a given range as the starting value, while fold_right_last() uses the last element in a given range as the starting value. Both of these return an optional containing the result, or an empty optional if applied to an empty range. The last two variants return an instance of fold_left_with_iter result, respectively, fold_left_first_with_iter result that you can use to inspect the result of the fold operation. |

The ranges library is defined in <ranges> and lives in the std::ranges namespace. Chapter 17 discusses the ranges library, while Chapter 20 discusses unconstrained and constrained algorithms with coding examples.