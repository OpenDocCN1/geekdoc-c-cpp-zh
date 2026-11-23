experienced C++ programmers recognize that successful programs are used throughout the world. Even if you don't initially write your program with international audiences in mind, you shouldn't prevent yourself from _localizing_, or making the software local aware, at a later date.

# Localizing String Literals

A critical aspect of localization is that you should never put any native-language literal strings in your source code, except maybe for debug strings targeted at the developer. In Microsoft Windows applications, this is accomplished by putting the strings in `STRINGTABLE` resources. Most other platforms offer similar capabilities. If you need to translate your application to another language, translating those resources should be all that needs to be done, without requiring any source changes. There are tools available that help you with this translation process.

To make your source code localizable, you should not use `cout` to compose sentences out of string literals, even if the individual literals can be localized. For example:

```
cout << "Read " << n << " bytes" << endl;
```

This `cout` statement cannot be localized to Dutch because it requires a reordering of the words. The Dutch statement is as follows:

```
cout << n << " bytes gelezen" << endl;
```

To make sure you can properly localize this `cout` statement, you could implement something as follows:

```
cout << Format(IDS_TRANSFERRED, n) << endl;
```

`IDS_TRANSFERRED` is the name of an entry in a string resource table. For the English version, `IDS_TRANSFERRED` could be defined as "Read $1 bytes", while the Dutch version of the resource could be defined as "$1 bytes gelezen". The `Format()` function loads the string resource and substitutes $1 with the value of `n`.

# Wide Characters

The problem with viewing a character as a byte is that not all languages, or _character sets_, can be fully represented in 8 bits, or 1 byte. C++ has a built-in type called `wchar_t` that holds a _wide character_. Languages with non-ASCII (U.S.) characters, such as Japanese and Arabic, can be represented in C++ with `wchar_t`. However, the C++ standard does not define a size for `wchar_t`. Some compilers use 16 bits while others use 32 bits. To write portable software, it is not safe to assume that `sizeof(wchar_t)` is any particular numerical value.

If there is any chance that your program will be used in a non-Western character set context (hint: there is!), you should use wide characters from the beginning. When working with `wchar_t`, string and character literals are prefixed with the letter `L` to indicate that a wide-character encoding should be used. For example, to initialize a `wchar_t` character to be the letter `m`, you would write it like this:

```
wchar_t myWideCharacter = L'm';
```