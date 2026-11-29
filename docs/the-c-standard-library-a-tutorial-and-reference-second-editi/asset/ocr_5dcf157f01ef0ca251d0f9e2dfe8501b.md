```
std::locale::classic()
```

Using the following expression instead would yield the same result:

```
std::locale("C")
```

This last expression constructs a locale object from a given name. The name "C" is a special name and is the only one a C++ implementation is required to support. There is no requirement to support any other locale, although it is assumed that C++ implementations also support other locales.

Alternatively, you could use the default constructor of class locale, which initializes a locale according to the current global locale of the program, which by default is also the "classic" C locale:

```
cin.imbue(locale()); // use global locale (classic C locale by default)
```

Or you could use an empty string as locale name, which means that the "native" locale according to the environment of the program is used:

```
cin.imbue(locale("")); // use native locale according to the environment
```

The next imbue() statements assign a German locale to the standard output channel using de_DE in a POSIX and deu_deu.1252 in a Windows environment:⁴

```
#ifdef _MSC_VER
cout.imbue(locale("deu_deu.1252"));
#else
cout.imbue(locale("de_DE"));
#endif
```

This is, of course, successful only if the system supports this locale. If the name used to construct a locale object is unknown to the implementation, an exception of type runtime_error is thrown. For this reason, this call is surrounded by a try-catch clause.

If everything was successful, input is read according to the classic C conventions, and output is written according to the German conventions. The loop thus reads floating-point values in the classic English format:

47.11

and prints them using the German format:

47,11

(Yes, the Germans really use a comma as a "decimal point".)

Normally, a program does not predefined a specific locale except when writing and reading data in a fixed format. Instead, the locale is determined using the environment variable LANG. Another possibility is to read the name of the locale to be used. The following program demonstrates this:

```
// i18n/loc2.cpp
#include <iostream>
#include <locale>
#include <string>
```