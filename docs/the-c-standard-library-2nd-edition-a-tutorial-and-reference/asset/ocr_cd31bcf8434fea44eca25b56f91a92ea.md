```
while (cin >> value) {
    cout << value << endl;
}
catch (const std::exception& e) {
    cerr << "Exception: " << e.what() << endl;
    return EXIT_FAILURE;
}
```

In this example, the following statement creates an object of the class locale:

```
locale langLocale("");
```

Passing an empty string as the name of the locale has a special meaning: The “native” locale from the user’s environment is used, which is often determined by the environment variable LANG. This locale is assigned to the standard input stream with the statement

```
cout.imbue(langLocale);
```

The following expression is used to retrieve the name of the default locale, which is returned as an object of type string (see Chapter 13):

```
langLocale.name()
```

The following statements construct a locale from a name read from standard input:

```
string s;
cin >> s;
...
locale cinlocale(s); // create locale by string (since C++11)
```

To do this, a word is read from the standard input and used as the constructor’s argument. Note that before C++11, the locale constructor accepted only type const char*, so before C++11, you had to write:

```
locale cinlocale(s.c_str()); // create locale by string before C++11
```

If the read fails, the ios_base::failbit is set in the input stream, which is checked and handled in this program:

```
if (!cin) {
    if (isGerman) {
        cerr << "FEHLER beim Einlesen der Sprachumgebung"
             << endl;
    }
    else {
        cerr << "ERROR while reading the locale" << endl;
    }
    return EXIT_FAILURE;
}
```