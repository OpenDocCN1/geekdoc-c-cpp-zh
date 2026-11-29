```
// convert wstring to UTF-8 string
std::string wstring_to_utf8 (const std::wstring& str)
{
    std::wstring_convert<std::codecvt_utf8<wchar_t>> myconv;
    return myconv.to_bytes(str);
}
```

The following program demonstrates the application of these functions, converting a string into a wstring using to_wstring(), which is introduced in Section 16.4.4, page 892) and transforming this wstring into a multibyte string, which is written to standard output:

```
// i18n/wstring2utf8.cpp
#include <locale>
#include <string>
#include <iostream>
#include <exception>
#include <cstdlib>
#include "wstring2String.hpp"
#include "wstring2utf8.hpp"

int main()
{
    try {
#if defined _MSC_VER
    // string with German umlaut and euro symbol (in Windows encoding):
    std::string s = "n: ä + \x80 1';
    // convert to wide-character string (using Windows encoding):
    std::wstring ws = to_wstring(s, std::locale("deu_DEU.1252"));
#else
    // string with German umlaut and euro symbol (in ISO Latin-15 encoding):
    std::string s = "n: ä + \xA4 1';
    // convert to wide-character string (using ISO Latin-15 encoding):
    std::wstring ws = to_wstring(s, std::locale("de_DE.ISO-8859-15"));
#endif
    // print string as UTF-8 sequence:
    std::cout << wstring_to_utf8(ws) << std::endl;
    }
    catch (const std::exception& e) {
    std::cerr << "Exception: " << e.what() << std::endl;
    return EXIT_FAILURE;
    }
}
```