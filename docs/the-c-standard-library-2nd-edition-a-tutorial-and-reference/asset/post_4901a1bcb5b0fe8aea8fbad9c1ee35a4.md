
## Initialization

Regarding initialization, class array<> has some unique semantics. As a first example, the default constructor does not create an empty container, because the number of elements in the container is always constant according to the second template parameter throughout its lifetime.

Note that array<> is the only container whose elements are default initialized when nothing is passed to initialize the elements. This means that for fundamental types, the initial value might be undefined rather than zero (see Section 2.2.1, page 37). For example:

```
std::array<int, 4> x; // OOPS: elements of x have undefined value
```

You can provide an empty initializer list instead. In that case, all values are guaranteed to be value initialized, which has the effect that elements of fundamental types are zero initialized:

```
std::array<int, 4> x = {}; // OK: all elements of x have value 0 (int())
```

The reason is that although array<> seems to provide a constructor for initializer lists, it does not. Instead, array<> fulfills the requirements of an aggregate.³ Therefore, even before C++11, you could use an initializer list to initialize an array when it got created:

```
std::array<int,5> coll = { 42, 377, 611, 21, 44 };
```

The elements in the initializer list must have the same type, or there must be a type conversion to the element type of the array defined.

If an initializer list does not have enough elements, the elements in the array are initialized via the default constructor of the element type. In this case, it is guaranteed that for fundamental data types the elements are zero initialized. For example:

```
std::array<int,10> c2 = { 42 }; // one element with value 42 // followed by 9 elements with value 0
```

If the number of elements in the initializer lists is higher than the size of the array, the expression is ill-formed:

```
std::array<int,5> c3 = { 1, 2, 3, 4, 5, 6 }; // ERROR: too many values
```

Because no constructors or assignment operators for initializer lists are provided, initializing an array during its declaration is the only way to use initializer lists. For this reason, you also can't use the parenthesis syntax to specify initial values (which differs from other container types):

```
std::array<int,5> a({ 1, 2, 3, 4, 5, 6 }); // ERROR std::vector<int> v({ 1, 2, 3, 4, 5, 6 }); // OK
```

Class array<> being an aggregate also means that the member that holds all the elements is public. However, its name is not specified in the standard; thus, any direct access to the public member that holds all elements results in undefined behavior and is definitely not portable.

> ³ An aggregate is an array or a class with no user-provided constructors, no private or protected nonstatic data members, no base classes, and no virtual functions.

## swap() and Move Semantics

As for all other containers, array<> provides swap() operations. Thus, you can swap elements with a container of the same type (same element type and same number of elements). Note, however, that an array<> can’t simply swap pointers internally. For this reason, swap() has linear complexity and the effect that iterators and references don’t swap containers with their elements. So, iterators and references refer to the same container but different elements afterward.
You can use move semantics, which are implicitly provided for arrays. For example:4

```
std::array<std::string,10> as1, as2;
...
as1 = std::move(as2);
```

## Size

It is possible to specify a size of 0, which is an array with no elements. In that case, begin() and end(), cbegin() and cend(), and the corresponding reverse iterators still yield the same unique value. However, the return value of front() and back() is undefined:
std::array<Elem,0> coll; // array with no elements

```
std::sort(coll.begin(), coll.end()); // OK (but has no effect)
coll[5] = elem; // RUNTIME ERROR => undefined behavior
std::cout << coll.front(); // RUNTIME ERROR => undefined behavior
```

For data(), the return value is unspecified, which means that you can pass the return value to other places as long as you don’t dereference it.

## 7.2.2 Array Operations

## Create, Copy, and Destroy

Table 7.4 lists the constructors and destructors for arrays. Because class array<> is an aggregate, these constructors are only implicitly defined. You can create arrays with and without elements for initialization. The default constructor default initializes the elements, which means that the value of fundamental types is undefined. If you use an initializer list but do not pass enough elements, the remaining elements are created with their default constructor (0 for fundamental types). See Section 7.1.2, page 254, for some remarks about possible initialization sources.
Again, note that unlike with other containers, you can’t use the parenthesis syntax with initializer lists:

```
std::array<int,5> a({ 1, 2, 3, 4, 5 }); // ERROR
```

4 Thanks to Daniel Krügler for providing this example.

| Operation | Effect |
| :--- | :--- |
| array<Elem,N> c | Default constructor; creates an array with default-initialized elements |
| array<Elem,N> c(c2) | Copy constructor; creates a copy of another array of the same type (all elements are copied) |
| array<Elem,N> c = c2 | Copy constructor; creates a copy of another array of the same type (all elements are copied) |
| array<Elem,N> c(rv) | Move constructor; creates a new array taking the contents of the rvalue rv (since C++11) |
| array<Elem,N> c = rv | Move constructor; creates a new array, taking the contents of the rvalue rv (since C++11) |
| array<Elem,N> c = initlist | Creates an array initialized with the elements of the initializer list |

Table 7.4. Constructors of Class array<>

## Nonmodifying Operations

Table 7.5 lists all nonmodifying operations of arrays. See the additional remarks in Section 7.1.2, page 254.

| Operation | Effect |
| :--- | :--- |
| c.empty() | Returns whether the container is empty (equivalent to size()==0 but might be faster) |
| c.size() | Returns the current number of elements |
| c.max_size() | Returns the maximum number of elements possible |
| c1 == c2 | Returns whether c1 is equal to c2 (calls == for the elements) |
| c1 != c2 | Returns whether c1 is not equal to c2 (equivalent to !(c1==c2)) |
| c1 < c2 | Returns whether c1 is less than c2 |
| c1 > c2 | Returns whether c1 is greater than c2 (equivalent to c2<c1) |
| c1 <= c2 | Returns whether c1 is less than or equal to c2 (equivalent to !(c2<c1)) |
| c1 >= c2 | Returns whether c1 is greater than or equal to c2 (equivalent to !(c1<c2)) |

Table 7.5. Nonmodifying Operations of Class array<>

## Assignments

Table 7.6 lists the ways to assign new values. Besides the assignment operator, you can use only fill() to assign a new value to each element, or swap() to swap values with another array. For operator = and swap(), both arrays have to have the same type, which means that both element type and size have to be the same.

## 7.2 Arrays

| Operation | Effect |
| --- | --- |
| `c = c2` | Assigns all elements of `c2` to `c` |
| `c = rv` | Move assigns all elements of the rvalue `rv` to `c` (since C++11) |
| `c.fill(val)` | Assigns `val` to each element in array `c` |
| `c1.swap(c2)` | Swaps the data of `c1` and `c2` |
| `swap(c1, c2)` | Swaps the data of `c1` and `c2` |

Table 7.6. Assignment Operations of Class array<>

Note that `swap()` can’t guarantee constant complexity for arrays, because it is not possible to exchange some pointers internally (see Section 7.2.1, page 263). Instead, as with the algorithm `swap_ranges()` (see Section 11.6.4, page 566), for both arrays involved, all elements get new values assigned.

Internally, all these operations call the assignment operator of the element type.

## Element Access

To access all elements of an array, you must use range-based for loops (see Section 3.1.4, page 17), specific operations, or iterators. In addition, a tuple interface is provided, so you can also use `get<>()` to access a specific element (see Section 7.2.5, Page 268, for details). Table 7.7 shows all array operations for direct element access. As usual in C and C++, the first element has index 0, and the last element has index `size()−1`. Thus, the `nth` element has index `n−1`. For nonconstant arrays, these operations return a reference to the element. Thus, you can modify an element by using one of these operations, provided it is not forbidden for other reasons.

| Operation | Effect |
| --- | --- |
| `c[idx]` | Returns the element with index `idx` (no range checking) |
| `c.at(idx)` | Returns the element with index `idx` (throws range-error exception if `idx` is out of range) |
| `c.front()` | Returns the first element (no check whether a first element exists) |
| `c.back()` | Returns the last element (no check whether a last element exists) |

Table 7.7. Direct Element Access of Class array<>

The most important issue for the caller is whether these operations perform range checking. Only `at()` performs range checking. If the index is out of range, `at()` throws an `out_of_range` exception (see Section 4.3, page 41). All other functions do not check. A range error results in undefined behavior. Calling operator `[]`, `front()`, and `back()` for an empty `array<>` always results in undefined behavior. Note however that it is only empty if declared to have a size of 0:

```
std::array<Elem, 4> coll; // only four elements!
```

```
coll[5] = elem; // RUNTIME ERROR => undefined behavior
std::cout << coll.front(); // OK (coll has 4 element after construction)
