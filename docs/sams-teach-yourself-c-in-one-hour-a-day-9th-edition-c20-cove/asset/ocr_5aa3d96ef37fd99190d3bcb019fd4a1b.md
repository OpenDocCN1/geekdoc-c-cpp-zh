When `insert()` is used to insert a value, as shown in Line 20, it returns an iterator to the newly inserted element. This iterator pointing to an element with value `2` is stored in a variable `val12`, to be used later in a call to `erase()` in Line 26 to delete this very element from the list. Line 29 demonstrates the use of `erase()` to delete a range of elements. You clear a range from `begin()` to `end()`, effectively erasing the entire list.

# Tip

The quickest and simplest way to empty an STL container, such as `std::list`, is to call the member function `clear()`.

A simpler Line 29 in Listing 18.4 would therefore be

```
linkInts.clear();
```

# Note

Listing 18.4 demonstrates in Line 31 that the number of elements in `std::list` can be determined by using the list method `size()`, which is very similar to the same method for the `vector` class. `size()` is supported by all STL container classes.

# Reversing and Sorting Elements in a List

`list` has a special property: Iterators that point to the elements in a list remain valid despite rearrangement of the elements or insertion of new elements and so on. To keep this important property intact, the `list` class features `sort()` and `reverse()` as member methods even though the STL supplies these algorithms that will and do work on the `list` class. The member method versions of these algorithms ensure that iterators pointing to elements in a list are not invalidated when the relative position of an element is disturbed.

# Reversing Elements by Using `list::reverse()`

The `list` class features the member function `reverse()`, which takes no parameters and reverses the order of the contents in a list for you:

```
linkInts.reverse(); // reverse order of elements
```

The use of `reverse()` is demonstrated in Listing 18.5.

# Input

# Listing 18.5 Reversing Elements in a List