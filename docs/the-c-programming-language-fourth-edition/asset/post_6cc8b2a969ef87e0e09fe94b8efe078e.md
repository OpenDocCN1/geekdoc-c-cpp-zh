
| n | n*n |
|---|---|
| 10 | 256 |
| 14 | 802,816 |
| 20 | 1,048,576 |
|  | 268,435,456 |
|  | 1.1e+12 |

People who care about cost must take a closer look. In particular, they must understand what elements are counted to get the n. However, the message is clear: don’t mess with quadratic algorithms for larger values of n.

The measures of complexity and cost are upper bounds. The measures exist to give users some guidance as to what they can expect from implementations. Naturally, implementers will try to do better in important cases.

Note that the “Big O” complexity measures are asymptotic; that is, it could require a lot of elements before complexity differences matter. Other factors, such as the cost of an individual operation on an element, may dominate. For example, traversing a vector and a list both have complexity O(n). However, given modern machine architectures, getting to the next element through a link (in a list) can be very much more expensive than getting to the next element of a vector (where the elements are contiguous). Similarly, a linear algorithm may take significantly more or significantly less than ten times as long for ten times as many elements because of the details of memory and processor architecture. Don’t just trust your intuition about cost and your complexity measures; measure. Fortunately, the container interfaces are so similar that comparisons are easy to code.

The size() operation is constant time for all operations. Note that forward_list does not have size(), so if you want to know the number of elements, you must count them yourself (at the cost of O(n)). A forward_list is optimized for space and does not store its size or a pointer to its last element.

The string estimates are for longer strings. The “short string optimization” (§19.3.3) makes all operations of short strings (e.g., less than 14 characters) constant time.

The entries for stack and queue reflect the cost for the default implementation using a deque as the underlying container (§31.5.1, §31.5.2).

## 896 STL Containers

## Chapter 31

### 31.3.1 Member Types

A container defines a set of member types:

### Member types (§iso.23.2, §iso.23.3.6.1)

- **value_type**: Type of element
- **allocator_type**: Type of memory manager
- **size_type**: Unsigned type of container subscripts, element counts, etc.
- **difference_type**: Signed type of difference between iterators
- **iterator**: Behaves like **value_type**\*
- **const_iterator**: Behaves like **const value_type**\*
- **reverse_iterator**: Behaves like **value_type**\*
- **const_reverse_iterator**: Behaves like **const value_type**\*
- **reference**: `value_type&`
- **const_reference**: `const value_type&`
- **pointer**: Behaves like **value_type**\*
- **const_pointer**: Behaves like **const value_type**\*
- **key_type**: Type of key; associative containers only
- **mapped_type**: Type of mapped value; associative containers only
- **key_compare**: Type of comparison criterion; ordered containers only
- **hasher**: Type of hash function; unordered containers only
- **key_equal**: Type of equivalence function; unordered containers only
- **local_iterator**: Type of bucket iterator; unordered containers only
- **const_local_iterator**: Type of bucket iterator; unordered containers only

Every container and “almost container” provides most of these member types. However, they don’t provide types that are not meaningful. For example, **array** does not have an **allocator_type** and **vector** does not have a **key_type**.

### **31.3.2 Constructors, Destructor, and Assignments**

Containers provide a variety of constructors and assignment operations. For a container called C (e.g., **vector<double>** or **map<string,int>**), we have:

### **Constructors, Destructor, and Assignment** (continued)

C is a container; by default, a C uses the default allocator `C::allocator_type{}`.

| 表达式 | 说明 |
|---|---|
| `C c {};` | Default constructor: c is an empty container |
| `C c {a};` | Default construct c; use allocator a |
| `C c(n);` | c initialized with n elements with the value `value_type{}`; not for associative containers |
| `C c(n,x);` | Initialize c with n copies of x; not for associative containers |
| `C c(n,x,a);` | Initialize c with n copies of x; use allocator a; not for associative containers |
| `C c {elem};` | Initialize c from elem; if C has an initializer-list constructor, prefer that; otherwise, use another constructor |
| `C c {c2};` | Copy constructor: copy c2's elements and allocator into c |
| `C c {move(c2)};` | Move constructor: move c2's elements and allocator into c |
| `C c {{elem},a};` | Initialize c from the initializer_list `{elem}`; use allocator a |
| `C c {b,e};` | Initialize c with elements from `[b:e)` |
| `C c {b,e,a};` | Initialize c with elements from `[b:e)`; use allocator a |
| `~C()` | Destructor: destroy c's elements and release all resources |
| `c2=c` | Copy assignment: copy c's elements into c2 |
| `c2=move(c)` | Move assignment: move c's elements into c2 |
| `c={elem}` | Assign to c from initializer_list `{elem}` |
| `c.assign(n,x)` | Assign n copies of x; not for associative containers |
| `c.assign(b,e)` | Assign to c from `[b:e)` |
| `c.assign({elem})` | Assign to c from initializer_list `{elem}` |

Additional constructors for associative containers are described in §31.4.3.

Note that an assignment does not copy or move allocators. A target container gets a new set of elements but retains its old allocator, which it uses to allocate space for the new elements (if any).

Allocators are described in §34.4.

Remember that a constructor or an element copy may throw an exception to indicate that it cannot perform its tasks.

The potential ambiguities for initializers are discussed in §11.3.3 and §17.3.4.1. For example:

```cpp
void use()
{
    vector<int> vi {1,3,5,7,9};

    // vector initialized by five ints

    vector<string> vs(7);

    // vector initialized by seven empty strings

    vector<int> vi2;

    vi2 = {2,4,6,8};

    // assign sequence of four ints to vi2

    vi2.assign(&vi[1],&vi[4]); // assign the sequence 3,5,7 to vi2

    vector<string> vs2;

    vs2 = {"The Eagle", "The Bird and Baby"};

    // assign two strings to vs2

    vs2.assign("The Bear", "The Bull and Vet");

    // run-time error
}
```

The error in the assignment to vs2 is that a pair of pointers are passed (not an initializer_list) and the two pointers do not point into the same array. Use () for size initializers and {} for every other kind of initializer.

Containers are often large, so we almost always pass them by reference. However, because they are resource handles (§31.2.1), we can return them (implicitly using move) efficiently. Similarly, we can move them as arguments when we don’t want aliasing. For example:

```cpp
void task(vector<int>& v);

vector<int> user(vector<int>& large)
{
    vector<int> res;

    // ...

    task(move(large)); // transfer ownership of data to task()

    // ...

    return res;
}
```

## 898 STL Containers

## Chapter 31

### 31.3.3 Size and Capacity

The size is the number of elements in the container; the capacity is the number of elements that a container can hold before allocating more memory:

### Size and Capacity

| 表达式 | 说明 |
|---|---|
| `x=c.size()` | x is the number of elements of c |
| `c.empty()` | Is c empty? |
| `x=c.max_size()` | x is the largest possible number of elements of c |
| `x=c.capacity()` | x is the space allocated for c; vector and string only |
| `c.reserve(n)` | Reserve space for n elements for c; vector and string only |
| `c.resize(n)` | Change size of c to n; use the default element value for added elements; sequence containers only (and string) |
| `c.resize(n,v)` | Change size of c to n; use v for added elements; sequence containers only (and string) |
| `c.shrink_to_fit()` | Make `c.capacity()` equal to `c.size()`; vector, deque, and string only |
| `c.clear()` | Erase all elements of c |
