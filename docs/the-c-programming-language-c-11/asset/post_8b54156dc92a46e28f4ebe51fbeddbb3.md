
| Constructors, Destructor, and Assignment (continued) | |
| :--- | :--- |
| C is a container; by default, a C uses the default allocator C::allocator_type{} | |
| C c (elem); | Initialize c from elem; if C has an initializer-list constructor, prefer that; otherwise, use another constructor |
| C c (c2); | Copy constructor: copy c2's elements and allocator into c |
| C c (move(c2)); | Move constructor: move c2's elements and allocator into c |
| C c ({elem}, a); | Initialize c from the initializer_list {elem}; use allocator a |
| C c (b,e); | Initialize c with elements from [b:e) |
| C c (b,e,a); | Initialize c with elements from [b:e); use allocator a |
| c.~C() | Destructor: destroy c's elements and release all resources |
| c2=c | Copy assignment: copy c's elements into c2 |
| c2=move(c) | Move assignment: move c's elements into c2 |
| c={elem} | Assign to c from initializer_list {elem} |
| c.assign(n,x) | Assign n copies of x; not for associative containers |
| c.assign(b,e) | Assign to c from [b:e) |
| c.assign({elem}) | Assign to c from initializer_list {elem} |

Additional constructors for associative containers are described in §31.4.3.

Note that an assignment does not copy or move allocators. A target container gets a new set of elements but retains its old container, which it uses to allocate space for the new elements (if any). Allocators are described in §34.4.

Remember that a constructor or an element copy may throw an exception to indicate that it cannot perform its tasks.

The potential ambiguities for initializers are discussed in §11.3.3 and §17.3.4.1. For example:

```cpp
void use()
{
    vector<int> vi {1,3,5,7,9};        // vector initialized by five ints
    vector<string> vs(7);              // vector initialized by seven empty strings

    vector<int> vi2;
    vi2 = {2,4,6,8};                   // assign sequence of four ints to vi2
    vi2.assign({vi1,&vi[4]});          // assign the sequence 3,5,7 to vi2

    vector<string> vs2;
    vs2 = {"The Eagle", "The Bird and Baby"};  // assign two strings to vs2
    vs2.assign("The Bear", "The Bull and Vet"); // run-time error
}
```

The error in the assignment to vs2 is that a pair of pointers are passed (not an initializer_list) and the two pointers do not point into the same array. Use () for size initializers and {} for every other kind of iterator.

Containers are often large, so we almost always pass them by reference. However, because they are resource handles (§31.2.1), we can return them (implicitly using move) efficiently. Similarly, we can move them as arguments when we don't want aliasing. For example:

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

## 31.3.3 Size and Capacity

The size is the number of elements in the container; the capacity is the number of elements that a container can hold before allocating more memory:

| Size and Capacity | |
| :--- | :--- |
| `x.size()` | `x is the number of elements of c` |
| `c.empty()` | `Is c empty?` |
| `x=c.max_size()` | `x is the largest possible number of elements of c` |
| `x=c.capacity()` | `x is the space allocated for c; vector and string only` |
| `c.reserve(n)` | `Reserve space for n elements for c; vector and string only` |
| `c.resize(n)` | `Change size of c to n; use the default element value for added elements; sequence containers only (and string)` |
| `c.resize(n,v)` | `Change size of c to n; use v for added elements; sequence containers only (and string)` |
| `c.shrink_to_fit()` | `Make c.capacity() equal to c.size(); vector, deque, and string only` |
| `c.clear()` | `Erase all elements of c` |

When changing the size or the capacity, the elements may be moved to new storage locations. That implies that iterators (and pointers and references) to elements may become invalid (i.e., point to the old element locations). For an example, see §31.4.11.

An iterator to an element of an associative container (e.g., a map) is only invalidated if the element to which it points is removed from the container (erase(d); §31.3.7). To contrast, an iterator to an element of a sequence container (e.g., a vector) is invalidated if the elements are relocated (e.g., by a resize(), reserve(), or push_back()) or if the element to which it points is moved within the container (e.g., by an erase() or insert()) of an element with a lower index).

It is tempting to assume that reserve() improves performance, but the standard growth strategies for vector (§31.4.11) are so effective that performance is rarely a good reason to use reserve(). Instead, see reserve() as a way of increasing the predictability of performance and for avoiding invalidation of iterators.

## 31.3.4 Iterators

A container can be viewed as a sequence either in the order defined by the containers iterator or in the reverse order. For an associative container, the order is based on the containers comparison criterion (by default <):

| Iterators | |
| :--- | :--- |
| p=c.begin() | p points to first element of c |
| p=c.end() | p points to one-past-last element of c |
| p=c.cbegin() | p points to constant first element of c |
| p=c.cend() | p points to constant one-past-last element of c |
| p=c.rbegin() | p points to first element of reverse sequence of c |
| p=c.rend() | p points to one-past-last element of reverse sequence of c |
| p=c.crbegin() | p points to constant first element of reverse sequence of c |
| p=c.crend() | p points to constant one-past-last element of reverse sequence of c |

The most common form of iteration over elements is to traverse a container from its beginning to its end. The simplest way of doing that is by a range-for (§9.5.1) which implicitly uses begin() and end(). For example:

```cpp
for (auto& x : v) // implicit use of v.begin() and v.end()
    cout << x << '\n';
```

When we need to know the position of an element in a container or if we need to refer to more than one element at a time, we use iterators directly. In such cases, auto is useful to minimize source code size and eliminate opportunities for typos. For example, assuming a random-access iterator:

```cpp
for (auto p = v.begin(); p!=v.end(); ++p) {
    if (p!=v.begin() && *(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

When we don't need to modify elements, cbegin() and cend() are appropriate. That is, I should have written:

```cpp
for (auto p = v.cbegin(); p!=v.cend(); ++p) { // use const iterators
    if (p!=v.cbegin() && *(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

For most containers and most implementations, using begin() and end() repeatedly is not a performance problem, so I did not bother to complicate the code like this:

```cpp
auto beg = v.cbegin();
auto end = v.cend();
for (auto p = beg; p!=end; ++p) {
    if (p!=beg && *(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

## 31.3.5 Element Access

Some elements can be accessed directly:

| Method | Description |
| :--- | :--- |
| c.front() | Reference to first element of c; not for associative containers |
| c.back() | Reference to last element of c; not for forward_list or associative containers |
| c[i] | Reference to the ith element of c; unchecked access; not for lists or associative containers |
| c.at(i) | Reference to the ith element of c; throw an out_of_range if i is out of range; not for lists or associative containers |
| c[k] | Reference to the element with key k of c; insert (k,mapped_type{}) if not found; for map and unordered_map only |
| c.at(k) | Reference to the element with key k of c; throw an out_of_range if k is not found; for map and unordered_map only |

Some implementations – especially debug versions – always do range checking, but you cannot portably rely on that for correctness or on the absence of checking for performance. Where such issues are important, examine your implementations.

The associative containers map and unordered_map have [] and at() that take arguments of the key type, rather than positions (§31.4.3).

## 31.3.6 Stack Operations

The standard vector, deque, and list (but not forward_list or the associative containers) provide efficient operations at the end (back) of their sequence of elements:

| Method | Description |
| :--- | :--- |
| c.push_back(x) | Add x to c (using copy or move) after the last element |
| c.pop_back() | Remove the last element from c |
| c.emplace_back(args) | Add an object constructed from args to c after the last element |

A c.push_back(x) moves or copies x into c, increasing c’s size by one. If we run out of memory or x’s copy constructor throws an exception, c.push_back(x) fails. A failed push_back() has no effect on the container: the strong guarantee is offered (§13.2).

Note that pop_back() does not return a value. Had it done so, a copy constructor throwing an exception could seriously complicate the implementation.

In addition, list and deque provide the equivalent operations on the start (front) of their sequences (§31.4.2). So does forward_list.

The push_back() is a perennial favorite for growing a container without preallocation or chance of overflow, but emplace_back() can be used similarly. For example:

```cpp
vector<complex<double>> vc;
for (double re, im; cin>>re>>im;)     // read two doubles
    vc.emplace_back(re,im);          // add complex<double>(re,im) at the end
```
