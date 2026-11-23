| LANGUAGE | POSIX | WINDOWS | WINDOWS OLD |
|---|---|---|---|
| Great Britain English | en_GB | en-GB | English_Great Britain |

Most operating systems have a mechanism to determine the locale as defined by the user. In C++, you can pass an empty string to the `std::locale` constructor to create a `locale` from the user's environment. Once this object is created, you can use it to query the `locale`, possibly making programmatic decisions based on it.

# Global Locale

The `std::locale::global()` function can be used to replace the global C++ locale in your application with a given locale. The default constructor of `std::locale` returns a copy of this global locale. Keep in mind, though, that the C++ Standard Library objects that use locales, for example streams such as `cout`, store a copy of the global locale at construction time. Changing the global locale afterwards does not impact objects that were already created before. If needed, you can use the `imbue()` member function on streams (see the next section) to change their locale after construction.

Here is an example outputting a number with the default locale, changing the global locale to US English and outputting the same number again:

```
void print()
{
    stringstream stream;
    stream << 32767;
    printIn("", stream.str());
}

int main()
{
    print();
    locale::global(locale { "en-US" }); // "en_US" for POSIX
    print();
}
```

The output is as follows:

```
32767
32,767
```

# Using Locales

The following code demonstrates how to use the user's locale for a stream by calling the `imbue()` member function on the stream. The result is that everything that is sent to `cout` is formatted according to the formatting rules of the user's environment:

```
cout.imbue(locale { "" });
cout << "User's locale: " << 32767 << endl;
```

This means that if your system locale is English United States and you output the number 32767, the number is displayed as 32,767; however, if your system locale is Dutch Belgium, the same number is displayed as 32.767.