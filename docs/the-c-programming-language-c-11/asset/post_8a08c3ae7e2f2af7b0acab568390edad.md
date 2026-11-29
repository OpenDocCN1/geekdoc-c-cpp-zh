
## 31.3 Operations Overview

The operations and types provided by the standard containers can be summarized like this:

![](img/998771956065977f4779cce408a47b13_907_0.png)

An arrow indicates that a set of operations is provided for a container; it is not an inheritance operation. A question mark (?) indicates a simplification: I have included operations that are provided for only some of the containers. In particular:

- A multiset associative container or a set does not provide [] or at().
- A forward_list does not provide insert(), erase(), or emplace(); instead, it provides the _after operations.
- A forward_list does not provide back(), push_back(), pop_back(), or emplace_back().
- A forward_list does not provide reverse_iterator, const_reverse_iterator, rbegin(), rend(), crbegin(), crend(), or size().
- An unordered associative container does not provide <, >, >=, or <=.

The [] and at() operations are replicated simply to reduce the number of arrows.

The bucket interface is described in §31.4.3.2.

Where meaningful, an access operation exists in two versions: one for const and one for non-const objects.

The standard-library operations have complexity guarantees:

| | [] §31.2.2 | List §31.3.7 | Front §31.4.2 | Back §31.3.6 | Iterators §31.3.1.2 |
|---|---|---|---|---|---|
| vector | const | O(n)+ | | | Ran |
| list | | const | const | const+ | Bi |
| forward_list | | const | const | | For |
| deque | const | O(n) | const | const | Ran |
| stack | | | const | const | |
| queue | | | const | const | |
| priority_queue | | | O(log(n)) | O(log(n)) | |
| map | O(log(n)) | O(log(n))+ | | | Bi |
| multimap | | O(log(n))+ | | | Bi |
| set | | O(log(n))+ | | | Bi |
| multiset | | O(log(n))+ | | | Bi |
| unordered_map | const+ | const+ | | | For |
| unordered_multimap | | const+ | | | For |
| unordered_set | | const+ | | | For |
| unordered_multiset | | const+ | | | For |
| string | const | O(n)+ | O(n)+ | const+ | Ran |
| array | const | | | | Ran |
| built-in array | const | | | | Ran |
| valarray | const | | | | Ran |
| bitset | const | | | | |

"Front" operations refer to insertion and deletion before the first element. Similarly, "Back" operations refer to insertion and deletion after the last element, and "List" operations refer to insertion and deletion not necessarily at the ends of a container.

In the Iterators column, "Ran" means "random-access iterator," "For" means "forward iterator," and "Bi" means "bidirectional iterator" (§31.3.1.4).

Other entries are measures of the efficiency of the operations. A const entry means the operation takes an amount of time that does not depend on the number of elements in the container; another conventional notation for constant time is O(1). O(n) means the operation takes time proportional to the number of elements involved. A + suffix indicates that occasionally a significant extra cost is incurred. For example, inserting an element into a list has a fixed cost (so it is listed as const), whereas the same operation on a vector involves moving the elements following the insertion point (so it is listed as O(n)). Occasionally, all elements of a vector must be relocated (so I added a +). The “Big O” notation is conventional. I added the + for the benefit of programmers who care about predictability in addition to average performance. A conventional term for O(n+) is amortized linear time.

Naturally, if a constant is large, it can dwarf a small cost proportional to the number of elements. However, for large data structures const tends to mean “cheap,” O(n) to mean “expensive,” and O(log n) to mean “fairly cheap.” For even moderately large values of n, O(log n), where log is the binary logarithm, is far closer to constant time than to O(n). For example:

| n | 16 | 128 | 1,024 | 16,384 | 1,048,576 |
|---|---|---|---|---|---|
| log(n) | 4 | 7 | 10 | 14 | 20 |
| n*log(n) | 256 | 802,816 | 1,048,576 | 268,435,456 | 1.1e+12 |

People who care about cost must take a closer look. In particular, they must understand what elements are counted to get the n. However, the message is clear: don’t mess with quadratic algorithms for larger values of n.

The measures of complexity and cost are upper bounds. The measures exist to give users some guidance as to what they can expect from implementations. Naturally, implementers will try to do better in important cases.

Note that the “Big O” complexity measures are asymptotic; that is, it could require a lot of elements before complexity differences matter. Other factors, such as the cost of an individual operation on an element, may dominate. For example, traversing a vector and a list both have complexity O(n). However, given modern machine architectures, getting to the next element through a link (in a list) can be very much more expensive than getting to the next element of a vector (where the elements are contiguous). Similarly, a linear algorithm may take significantly more or significantly less than ten times as long for ten times as many elements because of the details of memory and processor architecture. Don’t just trust your intuition about cost and your complexity measures; measure. Fortunately, the container interfaces are so similar that comparisons are easy to code.

The size() operation is constant time for all operations. Note that forward_list does not have size(), so if you want to know the number of elements, you must count them yourself (at the cost of O(n)). A forward list is optimized for space and does not store its size or a pointer to its last element.

The string estimates are for longer strings. The “short string optimization” (§19.3.3) makes all operations for short strings (e.g., less than 14 characters) constant time.

The entries for stack and queue reflect the cost for the default implementation using a deque as the underlying container (§31.5.1, §31.5.2).

### 31.3.1 Member Types

A container defines a set of member types:

| Member types (§iso.23.2, §iso.23.3.6.1) |
|---|
| value_type | Type of element |
| allocator_type | Type of memory manager |
| size_type | Unsigned type of container subscripts, element counts, etc. |
| difference_type | Signed type of difference between iterators |
| iterator | Behaves like value_type* |
| const_iterator | Behaves like const value_type* |
| reverse_iterator | Behaves like value_type* |
| const_reverse_iterator | Behaves like const value_type* |
| reference | value_type& |
| const_reference | const value_type& |
| pointer | Behaves like value_type* |
| const_pointer | Behaves like const value_type* |
| key_type | Type of key; associative containers only |
| mapped_type | Type of mapped value; associative containers only |
| key_compare | Type of comparison criterion; ordered containers only |
| hasher | Type of hash function; unordered containers only |
| key_equal | Type of equivalence function; unordered containers only |
| local_iterator | Type of bucket iterator; unordered containers only |
| const_local_iterator | Type of bucket iterator; unordered containers only |

Every container and “almost container” provides most of these member types. However, they don’t provide types that are not meaningful. For example, array does not have an allocator_type and vector does not have a key_type.

### 31.3.2 Constructors, Destructor, and Assignments

Containers provide a variety of constructors and assignment operations. For a container called C (e.g., vector<double> or map<string,int>) we have:

| Constructors, Destructor, and Assignment (continues) |
|---|
| | C is a container; by default, a C uses the default allocator C::allocator_type{} |
| C c {}; | Default constructor; c is an empty container |
| C c (a); | Default construct; c use allocator a |
| C c (n); | c initialized with n elements with the value value_type{}; not for associative containers |
| C c (n,x); | Initialize c with n copies of x; not for associative containers |
| C c (n,x,a); | Initialize c with n copies of x; use allocator a; not for associative containers |
