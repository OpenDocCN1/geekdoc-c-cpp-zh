The name itemsOrdered gives anyone reading the program an idea of the variable’s use. This way of coding helps produce self-documenting programs, which means you get an understanding of what the program is doing just by reading its code. Because real-world programs usually have thousands of lines, it is important that they be as self-documenting as possible.

You probably have noticed the mixture of uppercase and lowercase letters in the name itemsOrdered. Although all of C++’s key words must be written in lowercase, you may use uppercase letters in variable names.

The reason the 0 in itemsOrdered is capitalized is to improve readability. Normally “items ordered” is two words. Unfortunately you cannot have spaces in a variable name, so the two words must be combined into one. When “items” and “ordered” are stuck together you get a variable definition like this:

```
int itemsOrdered;
```

Capitalization of the first letter of the second word and succeeding words makes itemsOrdered easier to read. It should be mentioned that this style of coding is not required. You are free to use all lowercase letters, all uppercase letters, or any combination of both. In fact, some programmers use the underscore character to separate words in a variable name, as in the following.

```
int item_ordered;
```

# Legal Identifiers

Regardless of which style you adopt, be consistent and make your variable names as sensible as possible. Here are some specific rules that must be followed with all identifiers.

+   - The first character must be one of the letters a through z, A through Z, or an underscore character (_).
+   - After the first character you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.
+   - Uppercase and lowercase characters are distinct. This means itemsOrdered is not the same as itemsordered.

Table 5 lists variable names and tells whether each is legal or illegal in C++.

| Variable Name | Legal or Illegal? |
|---|---|
| dayOfWeek | Legal. |
| 3dGraph | Illegal. Variable names cannot begin with a digit. |
| _employee_num | Legal. |
| June1997 | Legal. |
| Mixture#3 | Illegal. Variable names may only use letters, digits, or underscores. |

# Integer Data Types

CONCEPT: There are many different types of data. Variables are classified according to their data type, which determines the kind of information that may be stored in them. Integer variables can only hold whole numbers.