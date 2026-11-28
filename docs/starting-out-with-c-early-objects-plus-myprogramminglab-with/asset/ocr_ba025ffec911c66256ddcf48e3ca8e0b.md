two words must be combined into one. When “items” and “ordered” are stuck together you get a variable definition like this:

```
int itemsordered;
```

Capitalization of the first letter of the second word and any succeeding words makes variable names like `itemsOrdered` easier to read and is the convention we use for naming variables in this book. However, this style of coding is not required. You are free to use all lowercase letters, all uppercase letters, or any combination of both. In fact, some programmers use the underscore character to separate words in a variable name, as in the following,

```
int items_ordered;
```

# Legal Identifiers

Regardless of which style you adopt, be consistent and make your variable names as sensible as possible. Here are some specific rules that must be followed with all C++ identifiers.

+   - The first character must be one of the letters a through z, A through Z, or an underscore character (_).
+   - After the first character you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.
+   - Uppercase and lowercase characters are distinct. This means `itemsOrdered` is not the same as `itemsordered`.

Table 2-5 lists variable names and indicates whether each is legal or illegal in C++.

| Variable Name | Legal or Illegal |
|---|---|
| dayOfWeek | Legal. |
| 3dGraph | Illegal. Variable names cannot begin with a digit. |
| _employee_num | Legal. |
| June1997 | Legal. |
| Mixture#3 | Illegal. Variable names may only use letters, digits, and underscores. |

# 2.7 Integer Data Types

> **CONCEPT:** There are many different types of data. Variables are classified according to their data type, which determines the kind of information that may be stored in them. Integer variables can only hold whole numbers.

Computer programs collect pieces of data from the real world and manipulate them in various ways. There are many different types of data. In the realm of numeric information, for example, there are whole numbers and fractional numbers. There are negative numbers and positive numbers. Then there is textual information. Names and addresses, for instance,