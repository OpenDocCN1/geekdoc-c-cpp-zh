```
```cpp
morevalues.remove_if(is_negative<double>());
std::cout << "After applying the remove_if() function the list contains:"
<< std::endl;
listAll(morevalues);
// Merge the last two lists
values.sort(std::greater<>());
morevalues.sort(std::greater<>());
values.merge(morevalues, std::greater<>());
std::cout << "\nAfter sorting and merging two lists produces: " << std::endl;
listAll(values);
```
```

The use of `std::greater<>()` requires that the functional header is included.

# ## Using forward_list Containers

The `forward_list` header defines the `forward_list<T>` container template that implements a singly linked list of elements of type `T`, where each element contains a pointer to the next element. This means that, unlike a `list<T>` container, you can only traverse the elements forwards. Like the `list<T>` container, you cannot access an element by its position. The only way to access an element is to traverse the list from the beginning. Because the operations for a `forward_list<T>` container are similar to those for a `list<T>`, I’ll just highlight a few of them.

The `front()` member function returns a reference to the first element in the list as long as the list is not empty and the reference will be `const` if the container object is `const`. You can test whether or not the list is empty using the `empty()` member, which returns `false` as long as there is at least one element in the list. The `remove()` function removes the element that matches the object you supply as the argument. There’s also the `remove_if()` member for which you supply a predicate as an argument, which can be a function object or a lambda expression. All elements for which the predicate is true are removed.

Because it is a singly linked list, a `forward_list<T>` container only has forward iterators. You can use the global functions to obtain iterators such as `begin()` and `end()` with it, except for those that return reverse iterators.

You can add an element to a `forward_list` using either `push_front()` or `emplace_front()`. The `emplace_front()` function creates an object from the arguments that you supply and inserts it at the front of the list. The `push_front()` function inserts the object you supply as the argument at the front of the list.

For example:

```
```cpp
std::forward_list<std::string> words;
std::string s1 {"first"};
words.push_front(s1);
words.emplace_front("second");
std::string s2 {"third"};
words.emplace_front(std::move(s2));
words.emplace_front("fourth");
```
```