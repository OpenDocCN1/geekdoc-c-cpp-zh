A string stream can be created with the flags for the file open modes (see Section 15.9.3, page 796)
and/or an existing string. With the flag `ios::ate`, the characters written to a string stream can be
appended to an existing string:15

std::string s("value : ");
...
std::ostringstream os (s, std::ios::out|std::ios::ate);
os << 77 << " " << std::hex << 77 << std::endl;
std::cout << os.str(); //writes: value: 77 4d
std::cout << s; //writes: value :

As you can see, the string returned from `str()` is a copy of the string `s`, with a decimal and a
hexadecimal version of 77 appended. The string `s` itself is not modified.

# ## 15.10.2 Move Semantics for String Streams

Since C++11, string streams provide rvalue and move semantics. In fact, ostreams provide an output
operator, and istreams provide an input iterator that accepts an rvalue reference for the stream. The
effect is that you can use temporarily created stream objects. For example, you can insert into a
temporarily created stream object:16

```
```cpp
// io/sstream2.cpp

#include <iostream>
#include <sstream>
#include <string>
#include <tuple>
#include <utility>
using namespace std;

tuple<string,string,string> parseName(string name)
{
    string s1, s2, s3;
    istringstream(name) >> s1 >> s2 >> s3;
    if (s3.empty()) {
        return tuple<string,string,string>(move(s1),"",move(s2));
    } else {
        return tuple<string,string,string>(move(s1),move(s2),move(s3));
    }
}
```
```

15 Whether the flag `ios::app` has the same effect is currently not clear; so using it here instead is not portable.
16 Thanks to Daniel Krügler for providing this example.