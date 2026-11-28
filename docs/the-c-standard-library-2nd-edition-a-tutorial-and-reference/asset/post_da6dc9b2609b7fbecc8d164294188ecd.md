
- 1. If an element gets inserted with push_back() and an exception occurs, this function has no effect.
- 2. insert(), emplace(), emplace_back(), and push_back() either succeed or have no effect, provided that the copy/move operations (constructors and assignment operators) of the elements do not throw.
- 3. pop_back() does not throw any exceptions.
- 4. erase() does not throw if the copy/move operations (constructors and assignment operators) of the elements do not throw.
- 5. swap() and clear() do not throw.
- 6. If elements are used that never throw exceptions on copy/move operations (constructors and assignment operators), every operation is either successful or has no effect. Such elements might be "plain old data" (POD). POD describes types that use no special C++ feature. For example, every ordinary C structure is POD.

All these guarantees are based on the requirements that destructors don't throw. See Section 6.12.2, page 248, for a general discussion of exception handling in the STL.

## 7.3.5 Examples of Using Vectors

The following example shows a simple use of vectors:

// cont/vector1.cpp

#include <vector>
#include <iostream>
#include <string>
#include <algorithm>
#include <iterator>
using namespace std;

int main()
{
    // create empty vector for strings
    vector<string> sentence;

    // reserve memory for five elements to avoid reallocation
    sentence.reserve(5);

    // append some elements
    sentence.push_back("Hello,");
    sentence.insert(sentence.end(), {"how","are","you","?"});

    // print elements separated with spaces
    copy (sentence.cbegin(), sentence.cend(),
          ostream_iterator<string>(cout, " "));
cout << endl;

// print "technical data"
cout << " max_size(): " << sentence.max_size() << endl;
cout << " size(): " << sentence.size() << endl;
cout << " capacity(): " << sentence.capacity() << endl;

// swap second and fourth element
swap(sentence[1], sentence[3]);

// insert element "always" before element "??"
sentence.insert (find(sentence.begin(),sentence.end()),"??",
                 "always");

// assign "!" to the last element
sentence.back() = "!";

// print elements separated with spaces
copy (sentence.cbegin(), sentence.cend(),
      ostream_iterator<string>(cout," "));
cout << endl;

// print some "technical data" again
cout << " size(): " << sentence.size() << endl;
cout << " capacity(): " << sentence.capacity() << endl;

// delete last two elements
sentence.pop_back();
sentence.pop_back();

// shrink capacity (since C++11)
sentence.shrink_to_fit();

// print some "technical data" again
cout << " size(): " << sentence.size() << endl;
cout << " capacity(): " << sentence.capacity() << endl;
}

The output of the program might look like this:

Hello, how are you ?
max_size(): 1073741823
size(): 5
capacity(): 5
Hello, you are how always !
size(): 6
capacity(): 10
size(): 4
capacity(): 4

Note my use of the word might. The values of max_size() and capacity() are unspecified and may vary from platform to platform. Here, for example, you can see that the implementation seems to double the capacity if the capacity no longer fits and not necessarily shrinks if there is a request to do so.

## 7.3.6 Class vector<bool>

For Boolean elements, the C++ standard library provides a specialization of vector<. The goal is to have a version that is optimized to use less size than a usual implementation of vector<> for type bool. Such a usual implementation would reserve at least 1 byte for each element. The vector<bool> specialization usually uses internally only 1 bit for an element, so it is typically eight times smaller. But such an optimization also has a snag: In C++, the smallest addressable value must have a size of at least 1 byte. Thus, such a specialization of a vector needs special handling for references and iterators.

As a result, a vector<bool> does not meet all requirements of other vectors. For example, a vector<bool>::reference is not a true value and vector<bool>::iterator is not a random access iterator. Therefore, template code might work for vectors of any type except bool. In addition, vector<bool> might perform worse than normal implementations, because element operations have to be transformed into bit operations. However, how vector<bool> is implemented is implementation specific. Thus, the performance (speed and memory) might differ.

Note that class vector<bool> is more than a specialization of vector<> for bool. It also provides some special bit operations. You can handle bits or flags in a more convenient way. vector<bool> has a dynamic size, so you can consider it a bitfield with dynamic size. Thus, you can add and remove bits. If you need a bitfield with static size, you should use bitset rather than a vector<bool>. Class bitset is covered in Section 12.5, page 650.

The additional operations of vector<bool> are shown in Table 7.15.

| Operation | Effect |
| :--- | :--- |
| c.flip() | Negates all Boolean elements (complement of all bits) |
| c[idx].flip() | Negates the Boolean element with index idx (complement of a single bit) |
| c[idx] = val | Assigns val to the Boolean element with index idx (assignment to a single bit) |
| c[idx1] = c[idx2] | Assigns the value of the element with index idx2 to the element with index idx1 |

Table 7.15. Special Operations of vector<bool>

The operation flip(), which processes the complement, can be called for all bits and a single bit of the vector. The latter is remarkable because you might expect the operator [] to return a bool and that calling flip() for such a fundamental type is not possible. Here, the class vector<bool> uses a common trick, called a proxy.7 For vector<bool>, the return type of the subscript operator (and other operators that return an element) is an auxiliary class. If you need the return value to be bool, an automatic type conversion is used. For other operations, the member functions are provided. The relevant part of the declaration of vector<bool> looks like this:

namespace std {
    template <typename Allocator> class vector<bool,Allocator> {
        public:
        // auxiliary proxy type for element modifications:
        class reference {
            ...
        public:
            reference& operator= (const bool) noexcept; // assignments
            reference& operator= (const reference&) noexcept;
            operator bool() const noexcept; // automatic type conversion to bool
            void flip() noexcept; // bit complement
        };
        ...
        // operations for element access return reference proxy instead of bool:
        reference operator[] (size_type idx);
        reference at(size_type idx);
        reference front();
        reference back();
        ...
    };
}

As you can see, all member functions for element access return type reference. Thus, you could program something like the following statements:

- c.front().flip(); // negate first Boolean element
- c[5] = c.back(); // assign last element to element with index 5

As usual, to avoid undefined behavior, the caller must ensure that the first, sixth, and last elements exist here.

Note that the internal proxy type reference is used only for nonconstant containers of type vector<bool>. The constant member functions for element access return values of type const_reference, which is a type definition for bool.

7 A proxy allows you to keep control where usually no control is provided. This is often used to get more security. In this case, the proxy maintains control to allow certain operations, although, in principle, the return value behaves as bool.

## 7.4 Deques

A deque (pronounced 'deck') is very similar to a vector. It manages its elements with a dynamic array, provides random access, and has almost the same interface as a vector. The difference is that with a deque, the dynamic array is open at both ends. Thus, a deque is fast for insertions and deletions at both the end and the beginning (Figure 7.3).

![](img/8a9501e41ef5a1a81950dd243b7e272b_311_0.png)

To provide this ability, the deque is typically implemented as a bunch of individual blocks, with the first block growing in one direction and the last block growing in the opposite direction (Figure 7.4).

![](img/8a9501e41ef5a1a81950dd243b7e272b_311_1.png)

To use a deque, you must include the header file `<deque>`:

#include <deque>

There, the type is defined as a class template inside namespace `std`:

namespace std {
  template <typename T,
            typename Allocator = allocator<T> >
  class deque;
}
