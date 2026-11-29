
## 31.3.7 List Operations

Containers provide list operations:

| Function | Description |
|---|---|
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

```cpp
vector<int> v {4,3,5,1};
auto p = v.begin()+2;     // points to v[2], that is, the 5
v.push_back(6);           // p becomes invalid; v == {4,3,5,1,6}
p = v.begin()+2;          // points to v[2], that is, the 5
auto p2 = v.begin()+4;    // p2 points to v[4], that is, the 6
v.erase(v.begin()+3);     // v == {4,3,5,6}; p is still valid; p2 is invalid
```

Any operation that adds an element to a vector may cause every element to be reallocated (§13.6.4).

The emplace() operation is used when it is notoriously awkward or potentially inefficient to first create an object and then copy (or move) it into a container. For example:

```cpp
void user(list<string>&& list)
{
    auto p = list.begin();
    while (p!=list.end() && *p!="Denmark")    // find an insertion point
        /* do nothing */;
    p=list.emplace(p,"England",7.5);    // nice and terse
    p=list.insert(p,make_pair("France",9.8));    // helper function
    p=list.insert(p,make_pair("Greece",3.14));    // verbose
}
```

The forward_list does not provide operations, such as insert(), that operate before an element identified by an iterator. Such an operation could not be implemented because there is no general way of finding the previous element in a forward_list given only an iterator. Instead, forward_list provides operations, such as insert_after(), that operate after an element identified by an iterator. Similarly, unordered containers use emplace_hint() to provide a hint rather than “plain” emplace().

## 31.3.8 Other Operations

Containers can be compared and swapped:

| Comparisons and Swap |
| --- |
| c1==c2 | Do all corresponding elements of c1 and c2 compare equal? |
| c1!=c2 | !(c1==c2) |
| c1<c2 | Is c1 lexicographically before c2? |
| c1<=c2 | !(c2<c1) |
| c1>c2 | c2<c1 |
| c1>=c2 | !(c1<c2) |
| c1.swap(c2) | Exchanges values of c1 and c2; noexcept |
| swap(c1,c2) | c1.swap(c2) |

When comparing containers with an operator (e.g., <=), the elements are compared using the equivalent element operator generated from == or < (e.g., >= is done using !(<)).

The swap() operations exchange both elements and allocators.

## 31.4 Containers

This section goes into more detail about:

- vector, the default container (§31.4.1)
- The linked lists: list and forward_list (§31.4.2)
- The associative containers, such as map and unordered_map (§31.4.3)

## 31.4.1 vector

The STL vector is the default container. Use it unless you have a good reason not to. If your suggested alternative is a list or a built-in array, think twice.

§31.3 describes the operations on vector and implicitly contrasts them with what is provided for other containers. However, given the importance of vector, this section takes a second look with more emphasis on how the operations are provided.

The vector’s template argument and member types are defined like this:

```cpp
template<typename T, typename Allocator = allocator<T>>
class vector {
public:
    using reference = value_type&;
    using const_reference = const value_type&;
    using iterator = /* implementation-defined */*;
    using const_iterator = /* implementation-defined */*;
    using size_type = /* implementation-defined */;
    using difference_type = /* implementation-defined */;
    using value_type = T;
    using allocator_type = Allocator;
    using pointer = typename allocator_traits<Allocator>::pointer;
    using const_pointer = typename allocator_traits<Allocator>::const_pointer;
    using reverse_iterator = std::reverse_iterator<iterator>;
    using const_reverse_iterator = std::reverse_iterator<const_iterator>;
    /* ... */
};
```

### 31.4.1.1 vector and Growth

Consider the layout of a vector object (as described in §13.6):

![](img/998771956065977f4779cce408a47b13_917_0.png)

The use of both a size (number of elements) and a capacity (the number of available slots for elements without reallocation) makes growth through push_back() reasonably efficient: there is not an allocation operation each time we add an element, but only every time we exceed capacity (§13.6). The standard does not specify by how much capacity is increased when it is exceeded, but adding half the size is common. I used to be careful about using reserve() when I was reading into a vector. I was surprised to find that for essentially all of my uses, calling reserve() did not measurably affect performance. The default growth strategy worked just as well as my estimates, so I stopped trying to improve performance using reserve(). Instead, I use it to increase predictability of reallocation delays and to prevent invalidation of pointers and iterators.

The notion of capacity allows for iterators into a vector to be valid unless a reallocation actually happens. Consider reading letters into a buffer and keeping track of word boundaries:

```cpp
vector<char> chars;        // put "buffer" for characters
constexpr int max = 20000;
chars.reserve(max);
vector<char*> words;       // pointers to start of words

bool in_word = false;
for (char c; cin.get(c);) {
    if (isspace(c)) {
        if (in_word) {     // found beginning of word
            in_word = true;
            chars.push_back(0); // end of previous word
            chars.push_back(c);
            words.push_back(&chars.back());
        } else
            chars.push_back(c);
    } else
        in_word = false;
}
if (in_word)
    chars.push_back(0); // terminate last word
if (chars.size() > max) { // oops: chars grew beyond capacity; the words are invalid
    // ...
}
chars.shrink_to_fit(); // release any surplus capacity
```

Had I not used reserve() here, the pointers in words would have been invalidated if chars.push_back(c) caused a relocation. By “invalidated,” I mean that any use of those pointers would be undefined behavior. They may – or may not – point to an element, but almost certainly not to the elements they pointed to before the relocation.

The ability to grow a vector using push_back() and related operations implies that low-level C-style use of malloc() and realloc() (§43.5) is as unnecessary as it is tedious and error-prone.

### 31.4.1.2 vector and Nesting

A vector (and similar contiguously allocated data structures) has three major advantages compared to other data structures:

- The elements of a vector are compactly stored: there is no per-element memory overhead. The amount of memory consumed by a vec of type vector<X> is roughly sizeof(vector<X>)+vec.size()*sizeof(X). The sizeof(vector<X>) is about 12 bytes, which is insignificant for larger vectors.
- Traversal of a vector is very fast. To get to the next element, the code does not have to indirect through a pointer, and modern machines are optimized for consecutive access through a vector-like structure. This makes linear scans of vector elements, as in find() and copy(), close to optimal.
- vector supports simple and efficient random access. This is what makes many algorithms on vectors, such as sort() and binary_search(), efficient.

It is easy to underestimate these benefits. For example, a doubly-linked list, such as list, usually incurs a four-words-per-element memory overhead (two links plus a free-store allocation header), and traversing it can easily be an order of magnitude more expensive than traversing a vector containing equivalent data. The effect can be so spectacular and surprising that I suggest you test it yourself [Stroustrup,2012a].
