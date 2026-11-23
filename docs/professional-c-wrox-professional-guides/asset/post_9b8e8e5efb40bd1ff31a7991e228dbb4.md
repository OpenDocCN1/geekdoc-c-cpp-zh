
Additionally, C++ strings, and streams can also be used as STL containers to a certain degree.

Everything in the STL is in the `std` namespace. The examples in this book usually use the blanket `using namespace std;` statement in source files (never use this in header files!), but you can be more selective in your own programs about which symbols from `std` to use.

## Requirements on Elements

STL containers use _value semantics_ on elements. That is, they store a copy of the element that they are given, and return copies of elements when requested. They also assign to elements with the assignment operator and destroy elements with the destructor. Thus, when you write classes that you intend to use with the STL, make sure that it's okay to have multiple copies of an object in the program at the same time.

If you prefer reference semantics, you must implement them yourself by storing pointers to elements instead of the elements themselves. When the containers copy a pointer, the result still refers to the same element.

> If you store pointers in containers, we recommend using reference-counted smart pointers in order to handle the memory management properly. If you use C++11, you can use the new `shared_ptr` reference counted smart pointer. It's more difficult if your compiler does not yet support `shared_ptr`. You cannot use the C++ `auto_ptr` class in containers because it does not implement copying correctly (as far as the STL is concerned). See Chapter 21 for a `SuperSmartPointer` class that you can use in the STL containers without C++11 support.

The specific requirements on elements in containers are shown in the following table:

| METHOD | DESCRIPTION | NOTES |
|---|---|---|
| Copy Constructor | Creates a new element that is "equal" to the old one, but that can safely be destroyed without affecting the old one | Used every time you insert an element |
| C++11 Move Constructor | Creates a new element by moving all content from a source element to the new element | Used when the source element will be destroyed after the construction of the new element |
| Assignment Operator | Replaces the contents of an element with a copy of the source element | Used every time you modify an element |
| C++11 Move Assignment Operator | Replaces the contents of an element by moving all content from a source element | Used when the source element will be destroyed after the assignment operation |
| Destructor | Cleans up an element | Used every time you remove an element |
| Default Constructor | Constructs an element without any arguments | Required only for certain operations, such as the `vector resize()` method and the `map operator[]` access |
| operator== | Compares two elements for equality | Required only for certain operations, such as `operator==` on two containers |
| operator< | Determines if one element is less than another | Required for keys in associative containers and for certain operations, such as `operator<` on two containers |

Chapter 7 shows you how to write these methods. C++11 move semantics is discussed in Chapter 9.

> The STL containers call the copy constructor and assignment operator for elements often, so make those operations efficient. With C++11 it can be made much more efficient by implementing move semantics for your elements, as described in Chapter 9.

### Exceptions and Error Checking

The STL containers provide limited error checking. Clients are expected to ensure that their uses are valid. However, some container methods and functions throw exceptions in certain conditions such as out-of-bounds indexing. This chapter mentions exceptions where appropriate. The Standard Library Reference resource on the website attempts to catalog the possible exceptions thrown from each method. However, it is impossible to list exhaustively the exceptions that can be thrown from these methods because they perform operations on user-specified types with unknown exception characteristics.

### Iterators

The STL uses the iterator pattern to provide a generic abstraction for accessing the elements of the containers. Each container provides a container-specific iterator, which is a glorified smart pointer that knows how to iterate over the elements of that specific container. The iterators for all the different containers adhere to a specific interface defined in the C++ standard. Thus, even though the containers provide different functionality, the iterators present a common interface to code that wishes to work with elements of the containers.

You can think of an iterator as a pointer to a specific element of the container. Like pointers to elements in an array, iterators can move to the next element with `operator++`. Similarly, you can usually use `operator*` and `operator->` on the iterator to access the actual element or field of the element. Some iterators allow comparison with `operator==` and `operator!=`, and support `operator--` for moving to previous elements. Different containers provide iterators with slightly different capabilities. The standard defines five categories of iterators, summarized in the following table.

| ITERATOR CATEGORY | OPERATIONS REQUIRED | COMMENTS |
| :--- | :--- | :--- |
| Read (officially called "input" iterator) | operator++<br>operator*<br>operator-><br>copy constructor<br>operator=<br>operator==<br>operator!= | Provides read-only access, forward-only (no `operator--` to move backward),<br>Iterators can be assigned and copied with assignment operator and copy constructor.<br>Iterators can be compared for equality. |
| Write (officially called "output" iterator) | operator++<br>operator*<br>copy constructor | Provides write-only access, forward only.<br>Iterators cannot be assigned.<br>Iterators cannot be compared for equality.<br>Note the absence of `operator--`. |
| Forward | operator++<br>operator*<br>operator-><br>copy constructor<br>default constructor<br>operator=<br>operator==<br>operator!= | Provides read/write access, forward only.<br>Iterators can be assigned and copied with assignment operator and copy constructor.<br>Iterators can be compared for equality. |
| Bidirectional | Capabilities of forward iterators, plus:<br>operator-- | Provides everything forward iterator provides.<br>Iterators can also move backward to previous element. |
| Random Access | Bidirectional capability, plus:<br>operator+<br>operator-<br>operator+=<br>operator-=<br>operator<<br>operator><br>operator<=<br>operator>=<br>operator[] | Equivalent to dumb pointers: Iterators support pointer arithmetic, array index syntax, and all forms of comparison. |

The standard containers that provide iterators all furnish either random access or bidirectional iterators.

Iterators are implemented similarly to smart pointer classes in that they overload the specific desired operators. Consult Chapter 18 for details on operator overloading. See Chapter 17 for a sample iterator implementation.

The basic iterator operations are similar to those supported by dumb pointers, so a dumb pointer is a legitimate iterator for certain containers. In fact, the vector iterator is often implemented as simply a dumb pointer. However, as a client of the containers, you need not worry about the implementation details; you can simply use the iterator abstraction.

> Iterators might not be implemented internally as pointers, so this text uses the term “refers to” instead of “points to” when discussing the elements accessible via an iterator.

Chapters 13 and 17 delve into more detail about iterators and the STL algorithms that use them. This chapter shows you the basics of using the iterators for each container.

> Only the sequential containers, associative containers, and unordered associative containers provide iterators. The container adapters and bitset class do not support iteration over their elements.

## Common Iterator typedefs and Methods

Every container class in the STL that supports iterators provides public typedefs for its iterator types called iterator and const_iterator. Containers that allow you to iterate over its elements in reverse order also provide public typedefs called reverse_iterator and const_reverse_iterator. This way, clients can use the container iterators without worrying about the actual types.

> const_iterators and const_reverse_iterators provide read-only access to elements of the container.

The containers also provide a method begin() that returns an iterator referring to the first element in the container. The end() method returns a reference to the “past-the-end” value of the sequence of elements. That is, end() returns an iterator that is equal to the result of applying operator++ to an iterator referring to the last element in the sequence. Together begin() and end() provide a half-open range that includes the first element but not the last. The reason for this apparent complication is to support empty ranges (containers without any elements), in which case begin() is equal to end(). The half-open range bounded by iterators begin() and end() is often written mathematically like this: [begin,end).
