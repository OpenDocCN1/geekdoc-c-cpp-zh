```
std::list<int> numbers {10, 22, 4, 56, 89, 77, 13, 9};
numbers.erase(++begin(numbers)); // Remove the second element

// Remove all except the first and the last two
numbers.erase(++begin(numbers), --(--end(numbers)));
```

Initially, the list contains all the values in the initializer list. The first erase() operation deletes the second element, so the list will contain:

```
10 4 56 89 77 13 9
```

For the second erase() operation, the first argument is the iterator returned by begin(), incremented by 1, so it points to the second element. The second argument is the iterator returned by end(), decremented twice, so it points to the second-to-last element. Of course, this is one past the end of the sequence, so the element that this iterator points to is not included in the set to be deleted. The list contents after this operation will be:

```
10 13 9
```

The remove() function removes elements from a list that match a particular value. With the numbers list defined as in the previous fragment, you could remove all elements equal to 22 with the following statement:

```
numbers.remove(22);
```

The assign() function removes all the elements from a list and copies either a single object into the list a given number of times, or copies a sequence of objects specified by two iterators. Here's an example:

```
std::list<int> numbers {10, 22, 4, 56, 89, 77, 13, 9};
numbers.assign(10, 99); // Replace contents by 10 copies of 99
numbers.assign(data1, data1+4); // Replace contents by 22 4 56
```

The assign() function comes in the two overloaded versions illustrated here. The arguments to the first are the count of the number of replacement elements, and the replacement element value. The arguments to the second version are either two iterators or two pointers, specifying a sequence in the way you have already seen.

The unique() function will eliminate adjacent duplicate elements from a list, so if you sort the contents first, applying the function ensures that all elements are unique. Here's an example:

```
std::list<int> numbers {10, 22, 4, 10, 89, 22, 89, 10}; // 10 22 4 10 89 22 89 10
numbers.sort(); // 4 10 10 10 22 22 89 89
numbers.unique(); // 4 10 22 89
```

The result of each operation is shown in the comments.

The splice() function removes all or part of one list and inserts it in another. Obviously, both lists must store elements of the same type. Here's the simplest way you could use the splice() function:

```
std::list<int> numbers {1, 2, 3}; // 1 2 3
std::list<int> values {5, 6, 7, 8}; // 5 6 7 8
numbers.splice(++begin(numbers), values); // 1 5 6 7 8 2 3
```

The first argument to splice() is an iterator specifying where the elements should be inserted, and the second argument is the list that is the source of the elements. This operation removes all the elements from the values list and inserts them immediately preceding the second element in the numbers list.