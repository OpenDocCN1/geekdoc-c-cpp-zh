The unique() function will eliminate adjacent duplicate elements from a list, so if you sort the contents first, applying the function ensures that all elements are unique. Here's an example:

```
```cpp
int data[] = { 10, 22, 4, 10, 89, 22, 89, 10};
list<int> numbers(data, data+8); // 10 22 4 10 89 22 89 10
numbers.sort(); // 4 10 10 10 22 22 89 89 89
numbers.unique(); // 4 10 22 89
```
```

The result of each operation is shown in the comments.

The splice() function allows you to remove all or part of one list and insert it in another. Obviously, both lists must store elements of the same type. Here's the simplest way you could use the splice() function:

```
```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(++numbers.begin(), values); // 1 5 6 7 8 2 3
```
```

The first argument to the splice() function is an iterator specifying where the elements should be inserted, and the second argument is the list that is the source of the elements to be inserted. This operation removes all the elements from the values list and inserts them immediately preceding the second element in the numbers list.

Here's another version of the splice() function that removes elements from a given position in a source list and inserts them at a given position in the destination list:

```
```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(numbers.begin(), values, --values.end()); // 8 1 2 3
```
```

In this version, the first two arguments to the splice() function are the same as the previous version of the function. The third argument is an iterator specifying the position of the first element to be selected from the source list; all elements from this position to the end, are removed from the source and inserted in the destination list. After executing this code fragment, values will contain 5 6 7.

The third version of splice() requires four arguments and selects a range of elements from the source list:

```
```cpp
int data[] = { 1, 2, 3, 4, 5, 6, 7, 8};
list<int> numbers(data, data+3); // 1 2 3
list<int> values(data+4, data+8); // 5 6 7 8
numbers.splice(++numbers.begin(), values, ++values.begin(), --values.end());
// 1 6 7 2 3
```
```

The first three arguments to the version of splice() are the same as the previous version, and the last argument is one past the last element to be removed from the source, values. After executing this, values will contain