
## TABLE 3-1 Common methods in the <string> library

| String operators | |
| :--- | :--- |
| `str1 + str2` | Concatenates `str1` and `str2`, end to end and returns a new string containing the combined characters. Either string can be replaced by a character, but numeric types are not allowed. |
| `str += str2` | Appends a copy of `str2` to the end of `str`. C++ overloads this operator so that `str2` can be a character value as well. |
| `str1 == str2`, `str1 != str2`, `str1 < str2`, `str1 <= str2`, `str1 > str2`, `str1 >= str2` | C++ overloads the relational operators so that they compare strings using *lexicographic order*, which is based on the underlying character codes. |
| `str[k]` | Returns the character at index position `k` in `str` as an assignable value. The `[]` operator does not check to see if `k` is in range. |
| Methods that leave the receiver string unchanged | |
| `str.length()` | Returns the number of characters in `str`. |
| `str.at(k)` | Return the character at index position `k` in `str`. In contrast to the `[]` operator, `at` generates an exception if `k` is out of range. |
| `str.substr(pos, n)` | Returns a new string made of characters starting at `pos` in `str` and extending for `n` characters or up to the end of the string. The second parameter is optional. If `n` is missing, the substring always extends through the end of the string. |
| `str.compare(str2)` | Compares the receiver string `str` with `str2`, and returns an integer that is 0 if the two strings are equal, negative if `str` precedes `str2`, and positive if `str` follows `str2`, in lexicographic order. Because C++ overloads the relational operators, programmers rarely call `compare` explicitly. |
| `str.find(pattern, pos)` | Searches the receiver string `str` for `pattern`, starting at position `pos`. The function returns the first index at which `pattern` (which can be either a character or a string) appears; if `pattern` does not appear, `find` returns the constant `string::npos`. The second argument is optional; if it is missing, `find` starts at the beginning of the string. |
| Methods that destructively modify the receiver string | |
| `str.erase(pos, n)` | Deletes `n` characters from `str` starting at `pos`. |
| `str.insert(pos, str2)` | Inserts a copy of `str2` into `str` starting at `pos`. |
| `str.replace(pos, n, str2)` | Replaces the `n` characters in `str` starting at `pos` with a copy of `str2`. |
| Methods for creating C++ and C-style strings | |
| `string(carray)` | Returns a C++ string containing the same characters as `carray`. |
| `string(n, ch)` | Returns a C++ string containing `n` copies of the character `ch`. |
| `str.c_str()` | Returns a C-style character array containing the same characters as `str`. |

## Operator overloading

As you can see from the first section of Table 3-1, the <string> library redefines several of the standard operators using an extremely powerful C++ feature called operator overloading, which redefines the behavior of operators depending on the types of their operands. In the <string> library, the most important overloaded operator is the + sign. When + is applied to numbers, it performs addition. When + is applied to strings, it performs concatenation, which is just a fancy word for joining the two strings together end to end.

You can also use the shorthand += form to concatenate new text to the end of an existing string. Both the + and += operators allow concatenation of strings or single characters, as illustrated by the following example, which sets the string variable str to the string "abcd":

```
string str = "abc";
str += 'd';
```

Those of you who are familiar with Java may expect the + operator to support values of other types by converting those values to strings and then concatenating them together. That feature is not available in C++, which treats any attempt to use the + operator with incompatible operands as an error.

C++ also overloads the relational operators so that you can compare string values much more conveniently than you can in many other languages, including C and Java. Like this example, you can check to see whether the value of str is equal to "quit":

```
if (str == "quit") . . .
```

The relational operators compare strings using lexicographic order, which is the order defined by the underlying ASCII codes. Lexicographic order means that case is significant, so "abc" is not equal to "ABC".

## Selecting characters from a string

In C++, positions within a string are numbered starting from 0. For example, the characters in the string "hello, world" are numbered as in the following diagram:

| h | e | l | l | o | , |   | w | o | r | l | d |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10| 11|

The position number written underneath each character is called its index.

The <string> library offers two different mechanisms for selecting individual characters from a string. One approach is to supply the index inside square brackets after the string. For example, if the string variable `str` contains "hello, world", the expression

```
str[0]
```

selects the character 'h' at the beginning of the string. Although C++ programmers tend to use the square-bracket syntax for its expressiveness, it is arguably better to call the `at` method instead. The expressions `str[1]` and `str.at(1)` have almost the same meaning in C++; the only difference is that `at` checks to make sure the index is in range.

No matter which syntax you use, selecting an individual character in a string returns a direct reference to the character in the string, which allows you to assign a new value to that character. For example, you can use either the statement

```
str[0] = 'H';
```

or the statement

```
str.at(0) = 'H';
```

to change the value of the string from "hello, world" to "Hello, world". Partly because the second form generates confusion by suggesting that it is possible to assign a value to the result of any function and partly because experience has shown that students have more trouble understanding examples written using `at`, I have chosen to use bracket selection for the programming examples in this book, despite the lack of range-checking.

Although index positions in strings are conceptually integers, the `string` class complicates matters by using the type `size_t` to represent both index positions and lengths in a string. If you want to be slavishly correct in your coding, you should use that type (which is automatically defined when you include the `<string>` header file) every time you store a string index in a variable. At Stanford, we have found that the additional conceptual complexity of using `size_t` gets in the way of student understanding and have chosen to use `int` for this purpose. Using `int` works just fine unless your strings are longer than 2,147,483,647 characters long, although you may get a warning message from some compilers.

## String assignment

C++ does take some steps to mitigate the conceptual problems that follow from allowing the client to change individual characters in an existing string. In particular, C++ redefines assignment for strings so that assigning one string to another copies the underlying characters. For example, the assignment statement

```
str2 = str1;
```

overwrites any previous contents of `str2` with a copy of the characters contained in `str1`. The variables `str1` and `str2` therefore remain independent, which means that changing the characters in `str1` does not affect `str2`. Similarly, C++ copies the characters in any string passed as a value parameter. Thus, if a function makes changes to an argument that happens to be a string, those changes are not reflected in the calling function unless the string parameter is passed by reference.

## Extracting parts of a string

Concatenation makes longer strings from shorter pieces. You often need to do the reverse: separate a string into the shorter pieces it contains. A string that is part of a longer string is called a **substring**. The string class exports a method called `substr` that takes two parameters: the index of the first character you want to select and the desired number of characters. Calling `str.substr(start, n)` creates a new string by extracting `n` characters from `str` starting at the index position specified by `start`. For example, if `str` contains the string "hello, world", the method call

```
str.substr(1, 3)
```

returns the three-character substring "ell". Because indices in C++ begin at 0, the character at index position 1 is the character 'e'.

The second argument in the `substr` method is optional. If it is missing, `substr` returns the substring that starts at the specified position and continues through the end of the string. Thus, calling

```
str.substr(7)
```

returns the string "world". Similarly, if `n` is supplied but fewer than `n` characters follow the specified starting position, `substr` returns characters only up to the end of the original string.

The following function uses `substr` to return the second half of the parameter `str`, which is defined to include the middle character if the length of `str` is odd:

```
string secondHalf(const string str) {
    return str.substr(str.length() / 2);
}
```

## Searching within a string

From time to time, you will find it useful to search a string to see whether it contains a particular character or substring. To make such search operations
