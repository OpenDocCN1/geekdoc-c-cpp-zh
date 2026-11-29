
## Transcendental Functions

```
valarray abs (const valarray& va)
valarray pow (const valarray& va1, const valarray& va2)
valarray pow (const valarray& va, const T& value)
valarray pow (const T& value, const valarray& va)
valarray exp (const valarray& va)
valarray sqrt (const valarray& va)
valarray log (const valarray& va)
valarray log10 (const valarray& va)
valarray sin (const valarray& va)
valarray cos (const valarray& va)
valarray tan (const valarray& va)
valarray sinh (const valarray& va)
valarray cosh (const valarray& va)
valarray tanh (const valarray& va)
valarray asin (const valarray& va)
valarray acos (const valarray& va)
valarray atan (const valarray& va)
valarray atan2 (const valarray& va1, const valarray& va2)
valarray atan2 (const valarray& va, const T& value)
valarray atan2 (const T& value, const valarray& va)
```

- All these functions return a new valarray with the same number of elements as va, va1, or va2. The new valarray contains the result of the corresponding operation called for each element or pair of elements.
- If va1 and va2 have different numbers of elements, the result is undefined.

## S.2.4 Valarray Subset Classes in Detail

This subsection describes the subset classes for valarray in detail. However, these classes are very simple and do not provide many operations. For this reason, I provide only their declarations and a few remarks.

### Class slice and Class slice_array

Objects of class slice_array are created by using a slice as the index of a nonconstant valarray:

```
namespace std {
template <typename T>
class valarray {
public:
    ...
    slice_array<T> operator[](slice);
    ...
 };
}
```

The exact definition of the public interface of class slice is as follows:

```
namespace std {
 class slice {
 public:
 slice (); // empty subset
 slice (size_t start, size_t size, size_t stride);
 size_t start() const;
 size_t size() const;
 size_t stride() const;
 };
}
```

The default constructor creates an empty subset. With the start(), size(), and stride() member functions, you can query the properties of a slice.

The class slice_array provides the following operations:

```
namespace std {
 template <typename T>
 class slice_array {
 public:
 typedef T value_type;
 void operator= (const T&);
 void operator= (const valarray<T>&) const;
 void operator*= (const valarray<T>&) const;
 void operator/= (const valarray<T>&) const;
 void operator%= (const valarray<T>&) const;
 void operator+= (const valarray<T>&) const;
 void operator-= (const valarray<T>&) const;
 void operator&= (const valarray<T>&) const;
 void operator|= (const valarray<T>&) const;
 void operator^= (const valarray<T>&) const;
 void operator<<= (const valarray<T>&) const;
 void operator>>= (const valarray<T>&) const;
 ~slice_array();
 private:
 slice_array();
 slice_array(const slice_array&);
 slice_array& operator=(const slice_array&);
 ...;
 };
}
```

Note that class slice_array<> is intended purely as an internal helper class for slices and should be transparent to the user. Thus, all constructors and the assignment operator of class slice_array<> are private.

### Class gslice and Class gslice_array

Objects of class gslice_array are created by using a gslice as the index of a nonconstant valarray:

```
namespace std {
 template <typename T>
 class valarray {
 public:
 ...
 gslice_array<T> operator[] (const gslice&);
 ...
 };
 };
}
```

The exact definition of the public interface of gslice is as follows:

```
namespace std {
 class gslice {
 public:
 gslice (); // empty subset
 gslice (size_t start,
 const valarray<size_t>& size,
 const valarray<size_t>& stride);
 size_t start() const;
 valarray<size_t> size() const;
 valarray<size_t> stride() const;
 };
 };
}
```

The default constructor creates an empty subset. With the start(), size(), and stride() member functions, you can query the properties of a gslice.

The class gslice_array provides the following operations:

```
namespace std {
 template <typename T>
 class gslice_array {
 public:
 typedef T value_type;

 void operator= (const T&);
 void operator= (const valarray<T>&) const;
 void operator*= (const valarray<T>&) const;
 void operator/= (const valarray<T>&) const;
 void operator%= (const valarray<T>&) const;
 void operator+= (const valarray<T>&) const;
 void operator-= (const valarray<T>&) const;
 void operator&= (const valarray<T>&) const;
 void operator|= (const valarray<T>&) const;
 void operator^= (const valarray<T>&) const;
 void operator<<= (const valarray<T>&) const;
 void operator>>= (const valarray<T>&) const;
 ~gslice_array();
 private:
 gslice_array();
 gslice_array(const gslice_array<T>&);
 gslice_array& operator=(const gslice_array<T>&);
 ...;
 };
}
```

As with slice_array, note that class gslice_array<> is intended purely as an internal helper class for gslices and should be transparent to the user. Thus, all constructors and the assignment operator of class gslice_array<> are private.

### Class mask_array

Objects of class mask_array are created by using a valarray<bool> as the index of a nonconstant valarray:

```
namespace std {
template <typename T>
class valarray {
public:
mask_array<T> operator[] (const valarray<bool>&);
...;
};
};
}
```

The class mask_array provides the following operations:

```
namespace std {
template <typename T>
class mask_array {
public:
typedef T value_type;
void operator= (const T&);
void operator= (const valarray<T>&) const;
void operator*= (const valarray<T>&) const;
void operator/= (const valarray<T>&) const;
void operator%= (const valarray<T>&) const;
void operator+= (const valarray<T>&) const;
void operator-= (const valarray<T>&) const;
void operator&= (const valarray<T>&) const;
void operator|= (const valarray<T>&) const;
void operator^= (const valarray<T>&) const;
void operator<<= (const valarray<T>&) const;
void operator>>= (const valarray<T>&) const;
~mask_array();
private:
mask_array();
mask_array(const mask_array<T>&);
mask_array& operator=(const mask_array<T>&);
...;
};
}
```

Again, note that class mask_array<> is intended purely as an internal helper class and should be transparent to the user. Thus, all constructors and the assignment operator of class mask_array<> are private.

### Class indirect_array

Objects of class indirect_array are created by using a valarray<size_t> as the index of a nonconstant valarray:

```
namespace std {
template <typename T>
class valarray {
public:
...
indirect_array<T> operator[](const valarray<size_t>&);
...
};
...
}
```

The class indirect_array provides the following operations:

```
namespace std {
template <typename T>
class indirect_array {
public:
	typedef T value_type;

	void operator= (const T&);
	void operator*= (const valarray<T>&) const;
	void operator/= (const valarray<T>&) const;
	void operator%= (const valarray<T>&) const;
	void operator+= (const valarray<T>&) const;
	void operator-= (const valarray<T>&) const;
	void operator&= (const valarray<T>&) const;
	void operator|= (const valarray<T>&) const;
	void operator^= (const valarray<T>&) const;
	void operator<<=(const valarray<T>&) const;
	void operator>>=(const valarray<T>&) const;
	~indirect_array();
private:
	indirect_array();
	indirect_array(const indirect_array<T>&);
	indirect_array& operator=(const indirect_array<T>&);
	...;
};
}
```

As usual, class indirect_array<> is intended purely as an internal helper class and should be transparent to the user. Thus, all constructors and the assignment operator of indirect_array<> are private.

## S.3 Allocators and Memory Functions in Detail

As introduced in Section 4.6, page 57, and Chapter 19, allocators represent a special memory model and are an abstraction used to translate the *need* to use memory into a raw call for memory. This section describes the details of using allocators and memory management, including:

- Scoped allocators
- The allocator interface and the default allocator
- Providing an allocator before C++11
- Utilities for uninitialized memory

### S.3.1 Scoped Allocators

With C++98, the concept of allocators had a couple of constraints:

- Container objects were not required to hold their allocator as members. Allocators were only a part of the type. For this reason:
  - Allocators having the same type were assumed to be equal so that memory allocated by one allocator could be deallocated by another allocator of the same type.
  - It was not possible to change the memory resource at runtime.
  - Allocators had limitations in the ability to hold a state, such as bookkeeping information or information about where to allocate next.
  - Allocators were not swapped when the containers were swapped.

- Allocators were not handled consistently, because copy constructors copied allocators, whereas the assignment operator did not. Thus, the copy constructor did not have the same effect as calling the default constructor and the assignment operator afterward.

For example:

```
std::list<int> list1; // equivalent to:
std::list<int, MyAlloc<int>> list2;

list1 == list2; // ERROR: different types
list1 = list2; // ERROR: different types
```

This even applied to strings, being a kind of STL container:

```
typedef std::basic_string<char, std::char_traits<char>, MyAlloc<char>> MyString;
std::list<std::string> list3;
std::list<MyString, MyAlloc<MyString>> list4;
...
list4.push_back(list3.front()); // ERROR: different element types
std::equal_range(list3.begin(), list3.end(),
list4.begin(), list4.end()); // ERROR: different element types
```
