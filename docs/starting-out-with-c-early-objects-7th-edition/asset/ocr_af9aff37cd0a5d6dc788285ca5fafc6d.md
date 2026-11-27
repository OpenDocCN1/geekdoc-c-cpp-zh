The reason this is in italics is to improve readability. Normally “items ordered” is two words. However, you cannot have spaces in a variable name, so the two words must be combined into one. When “items” and “ordered” are stuck together you get a variable definition like this:

```
int itemOrdered;
```

Capitalization of the first letter of the second word and any succeeding words makes variable names like itemOrdered easier to read and is the convention we use for naming variables in this book. However, this style of coding is not universal. You are free to use all lowercase letters, all uppercase letters, or any combination thereof. In fact, some programmers use the underscore character to separate words in a variable name, as in the following:

```
int item_ordered;
```

# Legal Identifiers

Regardless of which style you adopt, be consistent and make your variable names as sensible as possible. Here are some specific rules that must be followed with all C++ identifiers.

+   - The first character must be one of the letters a through z, A through Z, or an underscore character (_).
+   - After the first character you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.
+   - Uppercase and lowercase characters are distinct. This means ItemsOrdered is not the same as itemOrdered.

Table 2-5 lists variable names and indicates whether each is legal or illegal in C++.