
## Language-Support Library

| Header File | Description |
| --- | --- |
| cstdlib | run-time support, similar to stdlib.h from C (e.g., exit) |
| limits | properties of fundamental types (e.g., numeric_limits) |
| exception | exception handling support (e.g., set_terminate, current_exception) |
| initializer_list | initializer_list class template |

## Diagnostics Library

| Header File | Description |
| --- | --- |
| cassert | assertions (e.g., assert) |
| stdexcept | predefined exception types (e.g., invalid_argument, domain_error, out_of_range) |

## General-Utilities Library

| Header File | Description |
| :--- | :--- |
| utility | basic function and class templates (e.g., swap, move, pair) |
| memory | memory management (e.g., unique_ptr, shared_ptr, addressof) |
| functional | functors (e.g., less, greater) |
| type_traits | type traits (e.g., is_integral, is_reference) |
| chrono | clocks (e.g., system_clock, steady_clock, high_resolution_clock) |

## Strings Library

| Header File | Description |
| :--- | :--- |
| string | C++ string classes (e.g., string) |
| cstring | C-style strings, similar to string.h from C (e.g., strlen) |
| cctype | character classification, similar to ctype.h from C (e.g., isdigit, isalpha) |

## Containers, Iterators, and Algorithms Libraries

| Header File | Description |
|---|---|
| `array` | `array` class |
| `vector` | `vector` class |
| `deque` | `deque` class |
| `list` | `list` class |
| `set` | set classes (i.e., set, multiset) |
| `map` | map classes (i.e., map, multimap) |
| `unordered_set` | unordered set classes (i.e., unordered_set, unordered_multiset) |
| `unordered_map` | unordered map classes (i.e., unordered_map, unordered_multimap) |
| `iterator` | iterators (e.g., reverse_iterator, back_inserter) |
| `algorithm` | algorithms (e.g., min, max, sort) |
| `forward_list` | forward_list class |

## Numerics Library

| Header File | Description |
| :--- | :--- |
| `cmath` | C math library, similar to `math.h` from C (e.g., `sin`, `cos`) |
| `complex` | complex numbers (e.g., `complex`) |
| `numeric` | generalized numeric operations (e.g., `gcd`, `lcm`, `inner_product`) |
| `random` | random number generation (e.g., `uniform_int_distribution`, `uniform_real_distribution`, `normal_distribution`) |

## I/O Library

| Header File | Description |
| :--- | :--- |
| iostream | iostream objects (e.g., cin, cout, cerr) |
| istream | input streams (e.g., istream) |
| ostream | output streams (e.g., ostream) |
| ios | base classes and other declarations for streams (e.g., ios_base, hex, fixed) |
| fstream | file streams (e.g., fstream) |
| sstream | string streams (e.g., stringstream) |
| iomanip | manipulators (e.g., setw, setprecision) |

## Regular-Expressions Library

| Header File | Description |
| :--- | :--- |
| regex | regular expressions (e.g., basic_regex) |

## Atomic-Operations and Thread-Support Libraries

| Header File | Description |
| :--- | :--- |
| atomic | atomics (e.g., atomic) |
| thread | threads (e.g., thread) |
| mutex | mutexes (e.g., mutex, recursive_mutex, timed_mutex) |
| condition_variable | condition variables (e.g., condition_variable) |
| future | futures (e.g., future, shared_future, promise) |

## Section 2.8.1

### Containers, Iterators, and Algorithms

- large part of C++ standard library is collection of class/function templates known as standard template library (STL)
- STL comprised of three basic building blocks:
  1. containers
  2. iterators
  3. algorithms
- containers store elements for processing (e.g., vector)
- iterators allow access to elements for processing (which are often, but not necessarily, in containers)
- algorithms perform actual processing (e.g., search, sort)

### Containers

- container: class that represents collection/sequence of elements
- usually container classes are template classes
- sequence container: collection in which every element has certain position that depends on time and place of insertion
- examples of sequence containers include:
  - array (fixed-size array)
  - vector (dynamic-size array)
  - list (doubly-linked list)
- ordered/unordered associative container: collection in which position of an element depends on its value or associated key and some predefined sorting/hashing criterion
- examples of associative containers include:
  - set (collection of unique keys, sorted by key)
  - map (collection of key-value pairs, sorted by key, keys are unique)

### Sequence Containers

| Name | Description |
| --- | --- |
| array | fixed-size array |
| vector | dynamic-size array |
| deque | double-ended queue |
| forward_list | singly-linked list |
| list | doubly-linked list |

### Container Adapters

| Name | Description |
| --- | --- |
| stack | stack |
| queue | FIFO queue |
| priority_queue | priority queue |

### Ordered Associative Containers

| Name | Description |
| :--- | :--- |
| set | collection of unique keys, sorted by key |
| map | collection of key-value pairs, sorted by key, keys are unique |
| multiset | collection of keys, sorted by key, duplicate keys allowed |
| multimap | collection of key-value pairs, sorted by key, duplicate keys allowed |

### Unordered Associative Containers

| Name | Description |
| :--- | :--- |
| unordered_set | collection of unique keys, hashed by key |
| unordered_map | collection of key-value pairs, hashed by key, keys are unique |
| unordered_multiset | collection of keys, hashed by key, duplicate keys allowed |
| unordered_multimap | collection of key-value pairs, hashed by key, duplicate keys allowed |

### Typical Sequence Container Member Functions

some member functions typically provided by sequence container classes listed below (where T denotes name of container class)

| Function | Description |
| --- | --- |
| `T ()` | create empty container (default constructor) |
| `T (const T&)` | copy container (copy constructor) |
| `T (T&&)` | move container (move constructor) |
| `~T` | destroy container (including its elements) |
| `empty` | test if container empty |
| `size` | get number of elements in container |
| `push_back` | insert element at end of container |
| `clear` | remove all elements from container |
| `operator=` | assign all elements of one container to other |
| `operator[]` | access element in container |

### Container Example

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values;

    // append elements with values 0 to 9
    for (int i = 0; i < 10; ++i) {
        values.push_back(i);
    }

    // print each element followed by space
    for (int i = 0; i < values.size(); ++i) {
        std::cout << values[i] << ' ';
    }
    std::cout << '\n';
}

/* This program produces the following output:
0 1 2 3 4 5 6 7 8 9
*/
```

### Motivation for Iterators

- different containers organize elements (of container) differently in memory
- want uniform manner in which to access elements in any arbitrary container

organization of elements in array/vector container:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_0.png)

organization of elements in doubly-linked list container:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_1.png)

- consider array/vector container with int elements:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_513_0.png)

- suppose we want to set all elements in container to zero

- we could use code like:

```
// int* begin; int* end;
for (int* iter = begin; iter != end; ++iter)
    *iter = 0;
```

- could we make similar-looking code work for more complicated organization like doubly-linked list?

- yes, create user-defined type that provides all pointer operations used above (e.g., dereference, increment, comparison, assignment)

- this leads to notion of iterator

### Iterators

- iterator: object that allows iteration over collection of elements, where elements are often (but not necessarily) in container
- iterators support many of same operations as pointers
- in some cases, iterator may actually be pointer; more frequently, iterator is user-defined type
- five different categories of iterators: 1) input, 2) output, 3) forward, 4) bidirectional, and 5) random access
- iterator has particular level of functionality, depending on category
- one of three possibilities of access order:
  1. forward (i.e., one direction only)
  2. forward and backward
  3. any order (i.e., random access)
- one of three possibilities in terms of read/write access:
  1. can only read referenced element (once or multiple times)
  2. can only write referenced element (once or multiple times)
  3. can read and write referenced element (once or multiple times)
- const and mutable (i.e., non-const) variants (i.e., read-only or read/write access, respectively)
