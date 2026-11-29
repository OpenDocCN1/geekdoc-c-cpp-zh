isgraph(c) isalpha(c) or isdigit(c) or ispunct(c)? note: not space In addition, the standard library provides two useful functions for removing case differences: Upper- and Lowercase

+   toupper(c) c or c's uppercase equivalent

+   tolower(c) c or c's lowercase equivalent

The equivalent functions for wide characters are provided in <cwctype>.

The character classification functions are sensitive to the "C" locale (§39.5.1, §39.5.2). Equivalent functions for other locales are provided in <locale> (§39.5.1).

One reason that these character classification functions are useful is that character classification can be trickier than it might appear. For example, a novice might write:

```
ptg10564057
```

```
if ('a' < ch && ch < 'z') // a character
```

This is more verbose (and most likely slower) than:

```
if (islower(ch))
```

```
// a low ercase character
```

Also, there is no guarantee that the characters are contiguous in a code space. Furthermore, the use of standard character classifications are far easier to convert to another locale: if (islower,danish) // a low ercase character in Danish

```
// (assuming "danish" is the name for a Danish locale)
```

Note that Danish has three more lowercase characters than English, so that the initial explicit test using 'a' and 'z' would be flat wrong.