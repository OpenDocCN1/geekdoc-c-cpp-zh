```
#include <string>
#include <vector>

// convert string to wstring
std::wstring to_wstring (const std::string& str,
    const std::locale& loc = std::locale())
{
    std::vector<wchar_t> buf(str.size());
    std::use_facet<std::ctype<wchar_t>>(loc).widen(str.data(),
        str.data()+str.size(),
        buf.data());
    return std::wstring(buf.data(), buf.size());
}
```

```
// convert wstring to string with '?' as default character
std::string to_string (const std::wstring& str,
    const std::locale& loc = std::locale())
{
    std::vector<char> buf(str.size());
    std::use_facet<std::ctype<wchar_t>>(loc).narrow(str.data(),
        str.data()+str.size(),
        '?', buf.data());
    return std::string(buf.data(), buf.size());
}
```

You call these functions as follows:

```
// i18n/wstring2string.cpp
#include <string>
#include <iostream>
#include "wstring2string.hpp"

int main()
{
    std::string s = "hello, world\n";
    std::wstring ws = to_wstring(s);
    std::wcout << ws;
    std::cout << to_string(ws);
}
```

Class ctype derives from the class ctype_base. This class is used only to define an enumeration called mask. This enumeration defines values that can be combined to form a bitmask used for testing character properties. The values defined in ctype_base are shown in Table 16.23. The functions