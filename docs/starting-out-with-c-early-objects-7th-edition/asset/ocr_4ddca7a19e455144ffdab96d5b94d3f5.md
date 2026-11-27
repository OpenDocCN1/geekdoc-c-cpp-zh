# max_element

Returns an iterator to the largest object in a range.

```
// max_element(container.begin(), container.end());
```

In this statement, first and last define a range of elements within the container. [first] points to the first element in the range and last points to one past the last element in the range. The statement returns an iterator to the largest element in the range.

# min_element

Returns an iterator to the smallest object in a range.

```
// min_element(container.begin(), container.end());
```

In this statement, first and last define a range of elements within the container. [first] points to the first element in the range and last points to one past the last element in the range. The statement returns an iterator to the smallest element in the range.

# random_shuffle

Randomly shuffles the elements of a container.

```
// random_shuffle(container.begin(), container.end());
```

In this statement, first and last define a range of elements within the container. [first] points to the first element in the range and last points to one past the last element in the range. The statement randomly reorders the elements in the range.

# sort

Sorts a range of elements.

```
// sort(container.begin(), container.end());
```

In this statement, first and last define a range of elements within the container. [first] points to the first element in the range and last points to one past the last element in the range. The statement sorts the elements in the range in ascending order.

NOTE: The STL algorithms require the inclusion of the algorithm header file.

Program 16-14 demonstrates the use of the random_shuffle, sort, and binary_search algorithm templates.

Program 16-14