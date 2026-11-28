
// write all elements without any delimiter
copy (coll.cbegin(), coll.cend(),
        ostream_iterator<int>(cout));
cout << endl;

// write all elements with " " as delimiter
copy (coll.cbegin(), coll.cend(),
        ostream_iterator<int>(cout," < "));
cout << endl;
}

```

The output of the program is as follows:

```
42
77
-5
123456789
1 < 2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 <
```

Note that the delimiter has type const char*. Thus, if you pass an object of type string, you must call its member function c_str() (see Section 13.3.6, page 700) to get the correct type. For example:

```
string delim;
...
ostream_iterator<int>(cout,delim.c_str());

```

## Istream Iterators

Istream iterators are the counterparts of ostream iterators. An istream iterator reads elements from an input stream. By using istream iterators, algorithms can read from streams directly. However, istream iterators are a bit more complicated than ostream iterators (as usual, reading is more complicated than writing).

At creation time, the istream iterator is initialized by the input stream from which it reads. Then, by using the usual interface of input iterators (see Section 9.2.2, page 435), the istream iterator reads element-by-element, using operator >>. However, reading might fail (due to end-of-file or an error), and source ranges of algorithms need an "end position." To handle both problems, you can use an end-of-stream iterator, which is created with the default constructor for istream iterators. If a read fails, every istream iterator becomes an end-of-stream iterator. Thus, after any read access, you should compare an istream iterator with an end-of-istream iterator to check whether the iterator has a valid value. Table 9.10 lists all operations of istream iterators.

| Expression | Effect |
|:---|:---|
| `istream_iterator<T>()` | Creates an end-of-stream iterator |
| `istream_iterator<T>(istream)` | Creates an istream iterator for `istream` (and might read the first value) |
| `*iter` | Returns the value, read before (reads first value if not done by the constructor) |
| `iter->member` | Returns a member, if any, of the actual value, read before |
| `++iter` | Reads next value and returns its position |
| `iter++` | Reads next value but returns an iterator for the previous value |
| `iter1==iter2` | Tests `iter1` and `iter2` for equality |
| `iter1!=iter2` | Tests `iter1` and `iter2` for inequality |

Table 9.10. Operations of istream Iterators

Note that the constructor of an istream iterator opens the stream and usually reads the first element. Otherwise, it could not return the first element when operator * is called after the initialization. However, implementations may defer the first read until the first call of operator *. So, you should not define an istream iterator before you need it.

Istream iterators are defined for a certain element type T:

```
namespace std {
    template <typename T,
              typename charT = char,
              typename traits = char_traits<charT>,
              typename Distance = ptrdiff_t>
    class istream_iterator;
}
```

The optional second and third template arguments specify the type of stream that is used (see Section 15.2.1, page 749, for their meaning). The optional fourth template argument specifies the difference type for the iterators.

Two istream iterators are equal if

- both are end-of-stream iterators and thus can no longer read, or
- both can read and use the same stream.

The following example demonstrates the operations provided for `istream` iterators:

```
// iter/istreamiter1.cpp
#include <iostream>
#include <iterator>
using namespace std;

int main()
{
	// create istream iterator that reads integers from cin
	istream_iterator<int> intReader(cin);

	// create end-of-stream iterator
	istream_iterator<int> intReaderEOF;

	// while able to read tokens with istream iterator
	// - write them twice
	while (intReader != intReaderEOF) {
		cout << "once:      " << *intReader << endl;
		cout << "once again: " << *intReader << endl;
		++intReader;
	}
}
```

If you start the program with the following input:

```
1 2 3 f 4
```

the output of the program is as follows:

```
once:       1
once again: 1
once:       2
once again: 2
once:       3
once again: 3
```

As you can see, the input of character $f$ ends the program. Due to a format error, the stream is no longer in a good state. Therefore, the `istream` iterator `intReader` is equal to the end-of-stream iterator `intReaderEOF`. So, the condition of the loop yields `false`.

## 9.4 *Iterator Adapters*

465

### Example of Stream Iterators and advance()

The following example uses both kinds of stream iterators and the advance() helper function:

```
// iterator/advance2.cpp

#include <iterator>
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

int main()
{
	istream_iterator<string> cinPos(cin);
	ostream_iterator<string> coutPos(cout, " ");

	// while input is not at the end of the file
	// write every third string
	while (cinPos != istream_iterator<string>()) {
		//ignore the following two strings
		advance (cinPos, 2);

		// read and write the third string
		if (cinPos != istream_iterator<string>()) {
			*coutPos++ = *cinPos++;
		}
	}
	cout << endl;
}
```

The advance() iterator function is provided to advance the iterator to another position (see Section 9.3.1, page 441). Used with stream iterators, advance() skips input tokens. For example, if you have the following input:⁴

```
No one objects if you are doing
a good programming job for
someone whom you respect.
```

the output is as follows:

```
objects are good for you
```

⁴ Thanks to Andrew Koenig for the nice input of this example.

www.it-ebooks.info

Don't forget to check whether the istream iterator is still valid after calling advance() and before accessing its value with *cinPos. Calling operator * for an end-of-stream iterator results in undefined behavior.

For other examples that demonstrate how algorithms use stream iterators to read from and write to streams, see Section 6.5.2, page 212; Section 11.6.1, page 560; and Section 11.7.2, page 582.

### 9.4.4 Move Iterators

Since C++11, an iterator adapter is provided that converts any access to the underlying element into a move operation. For example:

```
std::list<std::string> s;
...
std::vector<string> v1(s.begin(), s.end());    // copy strings into v1
std::vector<string> v2(make_move_iterator(s.begin()),
                      make_move_iterator(s.end()));   // move strings into v2
```

One application of these iterators is to let algorithms move instead of copy elements from one range to another. However, note that in general, the move() algorithm also does that (see Section 11.6.2, page 561).

In general, using a move iterator in algorithms only makes sense when the algorithm transfers elements of a source range to a destination range. In addition, you have to ensure that each element is accessed only once. Otherwise, the contents would be moved more than once, which would result in undefined behavior.

Note that the only iterator category that guarantees that elements are read or processed only once is the input iterator category (see Section 9.2, page 435). Thus, using move iterators usually makes sense only when an algorithm has a source where the input iterator category is required and a destination that uses the output iterator category. The only exception is for_each(), which can be used to process the moved elements of the passed range (for example, to move them into a new container).

### 9.5 Iterator Traits

The various iterator categories (see Section 9.2, page 433) represent special iterator abilities. It might be useful or even necessary to be able to overload behavior for different iterator categories. By using iterator tags and iterator traits (both provided in <iterator>), such an overloading can be performed.

For each iterator category, the C++ standard library provides an *iterator tag* that can be used as a "label" for iterators:
