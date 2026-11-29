
When changing the size or the capacity, the elements may be moved to new storage locations. That implies that iterators (and pointers and references) to elements may become invalid (i.e., point to the old element locations). For an example, see §31.4.1.1.

An iterator to an element of an associative container (e.g., a map) is only invalidated if the element to which it points is removed from the container (erase(d); §31.3.7). To contrast, an iterator to an element of a sequence container (e.g., a vector) is invalidated if the elements are relocated (e.g., by a resize(), reserve(), or push_back()) or if the element to which it points is moved within the container (e.g., by an erase() or insert() of an element with a lower index).

It is tempting to assume that reserve() improves performance, but the standard growth strategies for vector (§31.4.1.1) are so effective that performance is rarely a good reason to use reserve().

Instead, see reserve() as a way of increasing the predictability of performance and for avoiding invalidation of iterators.

## 31.3.4 Iterators

A container can be viewed as a sequence either in the order defined by the container's iterator or in the reverse order. For an associative container, the order is based on the container's comparison criterion (by default <):

| Expression | Meaning |
| --- | --- |
| `p=c.begin()` | p points to first element of c |
| `p=c.end()` | p points to one-past-last element of c |
| `cp=c.cbegin()` | p points to constant first element of c |
| `p=c.cend()` | p points to constant one-past-last element of c |
| `p=c.rbegin()` | p points to first element of reverse sequence of c |
| `p=c.rend()` | p points to one-past-last element of reverse sequence of c |
| `p=c.crbegin()` | p points to constant first element of reverse sequence of c |
| `p=c.crend()` | p points to constant one-past-last element of reverse sequence of c |

The most common form of iteration over elements is to traverse a container from its beginning to its end. The simplest way of doing that is by a range-for (§9.5.1) which implicitly uses begin() and end(). For example:

```
for (auto& x : v)
    // implicit use of v.begin() and v.end()
    cout << x << '\n';
```

When we need to know the position of an element in a container or if we need to refer to more than one element at a time, we use iterators directly. In such cases, auto is useful to minimize source code size and eliminate opportunities for typos. For example, assuming a random-access iterator:

```
for (auto p = v.begin(); p!=v.end(); ++p) {
    if (p!=v.begin() && &*(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

When we don't need to modify elements, cbegin() and cend() are appropriate. That is, I should have written:

```
for (auto p = v.cbegin(); p!=v.cend(); ++p) {
    // use const iterators
    if (p!=v.cbegin() && &*(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

For most containers and most implementations, using begin() and end() repeatedly is not a performance problem, so I did not bother to complicate the code like this:

```
auto beg = v.cbegin();
auto end = v.cend();
for (auto p = beg; p!=end; ++p) {
    if (p!=beg && *(p-1)==*p)
        cout << "duplicate " << *p << '\n';
}
```

## 31.3.5 Element Access

Some elements can be accessed directly:

### Element Access

| Expression | Meaning |
| --- | --- |
| `c.front()` | Reference to first element of c; not for associative containers |
| `c.back()` | Reference to last element of c; not for forward_list or associative containers |
| `c[i]` | Reference to the ith element of c; unchecked access; not for lists or associative containers |
| `c.at(i)` | Reference to the ith element of c; throw an out_of_range if i is out of range; not for lists or associative containers |
| `c[k]` | Reference to the element with key k of c; insert (k, mapped_type{}) if not found; for map and unordered_map only |
| `c.at(k)` | Reference to the ith element of c; throw an out_of_range if k is not found; for map and unordered_map only |

Some implementations – especially debug versions – always do range checking, but you cannot portably rely on that for correctness or on the absence of checking for performance. Where such issues are important, examine your implementations.

The associative containers map and unordered_map have [] and at() that take arguments of the key type, rather than positions (§31.4.3).

## 31.3.6 Stack Operations

The standard vector, deque, and list (but not forward_list or the associative containers) provide efficient operations at the end (back) of their sequence of elements:

### Stack Operations

| Expression | Meaning |
| --- | --- |
| `c.push_back(x)` | Add x to c (using copy or move) after the last element |
| `c.pop_back()` | Remove the last element from c |
| `c.emplace_back(args)` | Add an object constructed from args to c after the last element |

A c.push_back(x) moves or copies x into c, increasing c's size by one. If we run out of memory or x's copy constructor throws an exception, c.push_back(x) fails. A failed push_back() has no effect on the container: the strong guarantee is offered (§13.2).

Note that pop_back() does not return a value. Had it done so, a copy constructor throwing an exception could seriously complicate the implementation.

In addition, list and deque provide the equivalent operations on the start (front) of their sequences (§31.4.2). So does forward_list.

The push_back() is a perennial favorite for growing a container without preallocation or chance of overflow, but emplace_back() can be used similarly. For example:

```
vector<complex<double>> vc;
for (double re,im; cin>>re>>im; )  // read two doubles
    vc.emplace_back(re, im);       // add complex<double>{re,im} at the end
```

## 31.3.7 List Operations

Containers provide list operations:

### List Operations

| Expression | Meaning |
| --- | --- |
| `q=c.insert(p,x)` | Add x before p; use copy or move |
| `q=c.insert(p,n,x)` | Add n copies of x before p; if c is an associative container, p is a hint of where to start searching |
| `q=c.insert(p,first,last)` | Add elements from [first:last) before p; not for associative containers |
| `q=c.insert(p,{elem})` | Add elements from initializer_list {elem} before p; p is a hint of where to start searching for a place to put the new element; for ordered associative containers only |
| `q=c.emplace(p,args)` | Add element constructed from args before p; not for associative containers |
| `q=c.erase(p)` | Remove element at p from c |
| `q=c.erase(first,last)` | Erase [first:last) of c |
| `c.clear()` | Erase all elements of c |

For insert() functions, the result, q, points to the last element inserted. For erase() functions, q points to the element that followed the last element erased.

For containers with contiguous allocation, such as vector and deque, inserting and erasing an element can cause elements to be moved. An iterator pointing to a moved element becomes invalid. An element is moved if its position is after the insertion/deletion point or if all elements are moved because the new size exceeds the previous capacity. For example:

```
vector<int> v {4,3,5,1};
auto p = v.begin()+2;    // points to v[2], that is, the 5
v.push_back(6);          // p becomes invalid; v == {4,3,5,1,6}
p = v.begin()+2;         // points to v[2], that is, the 5
auto p2 = v.begin()+4;   // p2 points to v[4], that is, the 6
v.erase(v.begin()+3);    // v == {4,3,5,6}; p is still valid; p2 is invalid
```

Any operation that adds an element to a vector may cause every element to be reallocated (§13.6.4).

The emplace() operation is used when it is notationally awkward or potentially inefficient to first create an object and then copy (or move) it into a container. For example:

```
void user(list<pair<string,double>>& lst)
{
    auto p = lst.begin();
    while (p!=lst.end()&& p->first!="Denmark") // find an insertion point
        /* do nothing */ ;
    p=lst.emplace(p,"England",7.5);                     // nice and terse
    p=lst.insert(p,make_pair("France",9.8));            // helper function
    p=lst.insert(p,pair<string,double>{"Greece",3.14}); // verbose
}
```

The forward_list does not provide operations, such as insert(), that operate before an element identified by an iterator. Such an operation could not be implemented because there is no general way of finding the previous element in a forward_list given only an iterator. Instead, forward_list provides operations, such as insert_after(), that operate after an element identified by an iterator. Similarly, unordered containers use emplace_hint() to provide a hint rather than “plain” emplace().

## 31.3.8 Other Operations

Containers can be compared and swapped:

### Comparisons and Swap

| Expression | Meaning |
| --- | --- |
| `c1==c2` | |
