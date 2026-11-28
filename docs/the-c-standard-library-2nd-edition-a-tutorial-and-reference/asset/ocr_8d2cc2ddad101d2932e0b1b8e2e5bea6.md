| Operation | Req | Effect |
| :--- | :--- | :--- |
| c.begin() | Yes | Returns an iterator for the first element |
| c.end() | Yes | Returns an iterator for the position after the last element |
| c.cbegin() | Yes | Returns a constant iterator for the first element (since C++11) |
| c.cend() | Yes | Returns a constant iterator for the position after the last element (since C++11) |
| c.clear() | – | Removes all elements (empties the container; not for array<>) |

# Table 7.2. Common Operations of (Almost All) Container Classes, Part 2

The constructor for an initializer list (see Section 3.1.3, page 15) provides a convenient way to specify initial values. This is especially useful to initialize constant containers:

```
// initialize a vector with some specific values (since C++11)
const std::vector<int> v1 = { 1, 2, 3, 5, 7, 11, 13, 17, 21 };

// same with different syntax
const std::vector<int> v2 { 1, 2, 3, 5, 7, 11, 13, 17, 21 };
```

```
// initialize an unordered_set with "hello" and two empty strings
std::unordered_set<std::string> w = { "hello", "", "world", "!" };
```

Some special rules apply to the use of initializer lists for array<> containers (see Section 7.2.1, page 262, for details).

The constructor for a given range provides the ability to initialize the container with elements of another container, with a C-style array, or from standard input. This constructor is a member template (see Section 3.2, page 34), so not only the container but also the type of the elements may differ, provided that there is an automatic conversion from the source element type to the destination element type. For example:

+   You can initialize a container with the elements of another container:

```
std::list<int> 1; // 1 is a linked list of ints
...
// copy all elements of the list as floats into a vector
std::vector<float> c(1.begin(), 1.end());
```

Since C++11, you can also move the elements here, using a move iterator (see Section 9.4.4, page 466):

```
std::list<std::string> 1; // 1 is a linked list of strings
...
// move all elements of the list into a vector
std::vector<std::string> c(std::make_move_iterator(1.begin()),
std::make_move_iterator(1.end()));
```