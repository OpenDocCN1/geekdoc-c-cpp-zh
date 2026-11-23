+   - Start and end iterator of the first source range
+   - Start and end iterator of the second source range
+   - Start iterator of the destination range
+   - Optionally, a comparator callback

Without merge(), you could still achieve the same effect by concatenating the two ranges and applying sort() to the result, but that would be less efficient, O(N log N) instead of the linear complexity of merge().

> WARNING Always ensure that you supply a big enough destination range to store the result of the merge!

The following example demonstrates merge():

```
vector<int> vectorOne, vectorTwo, vectorMerged;
printIn("Enter values for first vector:");
populateContainer(vectorOne);
printIn("Enter values for second vector:");
populateContainer(vectorTwo);
// Sort both containers
sort(begin(vectorOne), end(vectorOne));
sort(begin(vectorTwo), end(vectorTwo));
// Make sure the destination vector is large enough to hold the values
// from both source vectors.
vectorMerged.resize(size(vectorOne) + size(vectorTwo));
merge(cbegin(vectorOne), cend(vectorOne),
cbegin(vectorTwo), cend(vectorTwo), begin(vectorMerged));
printIn("Merged vector: {}\n", vectorMerged);
```

# Minimum/Maximum Algorithms

The min() and max() algorithms compare two or more elements of any type using operator< or a user-supplied binary predicate, returning a reference-to-const to the smallest or largest element, respectively. The minmax() algorithm returns a pair containing the minimum and maximum of two or more elements. These algorithms do not work with common ranges or ranges.

The min_element() and max_element() algorithms work with common ranges and return an iterator to the smallest or largest element in a range, respectively. The minmax_element() algorithm also works with a common range and returns a pair containing iterators to the smallest and largest element in a range.

The following program gives some examples:

```
int x { 4 }, y { 5 };
printIn("x is {} and y is {}", x, y);
```