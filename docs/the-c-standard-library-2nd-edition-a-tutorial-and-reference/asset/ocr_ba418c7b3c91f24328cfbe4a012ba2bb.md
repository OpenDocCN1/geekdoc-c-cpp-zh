The application of the manipulator is very simple:

```
```cpp
// ignore the rest of the line
std::cin >> ignoreline;
```
```

Applying this manipulator multiple times enables you to ignore multiple lines:

```
```cpp
// ignore two lines
std::cin >> ignoreLine >> ignoreLine;
```
```

This works because a call to the function ignore(max, c) ignores all characters until the c is found in the input stream, or max characters are read or the end of the stream was reached. However, this character is discarded, too, before the function returns.

As written, there are multiple ways to define your own manipulator taking arguments. For example, the following code ignores n lines:

```
```cpp
// ignore n lines.hpp
#include <istream>
#include <limits>
class ignoreLine
{
private:
    int num;
public:
    explicit ignoreLine (int n=1) : num(n) {
    }
template <typename charT, typename traits>
friend std::basic_istream<charT,traits>&
operator>> (std::basic_istream<charT,traits>& strm,
const ignoreLine& ign)
{
    // skip until end-of-line num times
    for (int i=0; i<ign.num; ++i) {
        strm.ignore(std::numeric_limits<std::streamsize>::max(),
        strm.widen('\n'));
    }
    // return stream for concatenation
    return strm;
}
};
```
```

Here, the manipulator ignoreLine is a class, which takes the argument to get initialized, and the input operator is overloaded for objects of this class.