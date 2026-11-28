If a new buffer was just read, another problem arises: Not even one character can be put back if the old data is not saved in the buffer. Thus, the implementation of underflow() often moves the last few characters (for example, four characters) of the current buffer to the beginning of the buffer and appends the newly read characters thereafter. This allows some characters to be moved back before pbackfail() is called.

The following example demonstrates how such an implementation might look. In the class inbuf, an input buffer with ten characters is implemented. This buffer is split into a maximum of four characters for the putback area and six characters for the 'normal' input buffer:

```
```cpp
// io/snbuf1.hpp

#include <cstdio>
#include <cstring>
#include <streambuf>

// for read():
#if defined _MSC_VER
# include <io.h>
#else
# include <unistd.h>
#endif

class inbuf : public std::streambuf {

protected:
// data buffer:
//   at most, four characters in putback area plus
//   at most, six characters in ordinary read buffer
static const int bufferSize = 10;    // size of the data buffer
char buffer[bufferSize];             // data buffer

public:
// constructor
// - initialize empty data buffer
// - no putback area
// == force underflow()
inbuf() {
    setg (buffer+4,      // beginning of putback area
          buffer+4,      // read position
          buffer+4);     // end position
}
```
```