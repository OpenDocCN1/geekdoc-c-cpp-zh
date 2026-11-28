# 15.5.3 Example Uses

The classic C/UNIX filter framework that simply writes all read characters looks like this in C++:

```
// io/charcat1.cpp
#include <iostream>
using namespace std;

int main()
{
    char c;

    // while it is possible to read a character
    while (cin.get(c)) {
        // print it
        cout.put(c);
    }
}
```

With each call of the following expression, the next character is simply assigned to c, which is passed by reference:

cin.get(c)

The return value of get() is the stream; thus, while tests whether cin is still in a good state.10

For a better performance, you can operate directly on stream buffers. See Section 15.13.2, page 831, for a version of this example that uses stream buffer iterators for I/O and Section 15.14.3, page 846, for a version that copies the whole input in one statement.

# 15.5.4 sentry Objects

The I/O stream operators and functions use a common scheme for providing their functionality: First, some preprocessing prepares the stream for I/O. Then the actual I/O is done, followed by some postprocessing.

To implement this scheme, classes basic_istream and basic_ostream each define an auxiliary class sentry. The constructor of these classes does the preprocessing, and the destructor

10 Note that this interface is better than the usual C interface for filters. In C, you have to use getchar() or getc(), which return both the next character or whether end-of-file was reached. This causes the problem that you have to process the return value as int to distinguish any char value from the value for end-of-file.