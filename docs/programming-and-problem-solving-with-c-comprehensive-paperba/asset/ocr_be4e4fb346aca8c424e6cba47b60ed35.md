The length and size functions return an unsigned integer value of type string::size_type. Most C++ compilers, however, allow you to declare the results to be of type int.³

```
string firstName;
int len;
```

```
firstName = "Alexandra";
len = firstName.length();
```

Before leaving the length and size functions, we should remark on capitalization conventions for identifiers. In the guidelines given in Chapter 2, we said that in this book we begin the names of programmer-defined functions and data types with uppercase letters. We follow this convention when we write our own functions and data types in later chapters. However, we have no control over the capitalization of items supplied by the C++ standard library. Identifiers in the standard library generally use all lowercase letters.

# The find Function

The find function searches a string to find the first occurrence of a particular substring and returns an unsigned integer value (of type string::size_type) giving the result of the search. The substring, passed as an argument to the function, can be a literal string or a string expression. If str1 and str2 are of type string, all of the following function calls:

```
str1.find("the") str1.find(str2) str1.find(str2 + "abc")
```

In each of the three cases, str1 is searched to see if the specified substring can be found within it. If so, the function returns the position in str1 where the match begins. (Positions are numbered starting at 0, so the first character in a string is in position 0, the second is in position 1, and so on.) For a successful search, the match must be exact, including identical capitalization. If the substring could not be found, the function returns the special value string::npos, a named constant meaning “not a position within the string.” (string::npos is the largest possible value of type string::size_type, a number like 4294967295 on many machines. This value is suitable for “not a valid position” because the string operations do not let any string become this long.)

Given the code segment
string phrase;
string::size_type position;
phrase = "The dog and the cat";
the statement
position = phrase.find("the");
assigns to position the value 12, whereas the statement
position = phrase.find("rat");
assigns to position the value string::npos, because there was no match.

The argument to the find function can also be a char value. In this case, find searches for the first occurrence of that character within the string and returns its position