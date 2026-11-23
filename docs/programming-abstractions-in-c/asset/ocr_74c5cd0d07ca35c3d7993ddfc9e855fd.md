possible, the `string` class exports a method called `find`, which comes in several forms. The simplest form of the call is

```
str.find(search);
```

where `search` is the content you're looking for, which can be either a string or a character. When called, the `find` method searches through `str` looking for the first occurrence of the search value. If the search value is found, `find` returns the index position at which the match begins. If the character does not appear before the end of the string, `find` returns the constant `string::npos`. Unlike the constants that you saw in Chapter 1, the identifier `npos` is defined as part of the `string` class and therefore requires the `string::` qualifier whenever it appears.

The `find` method also takes an optional second argument that indicates the index position at which to start the search. The effect of both styles of the `find` method is illustrated by the following examples, which assume that the variable `str` contains the string "hello, world":

```
str.find('o') -> 4
str.find('o', 5) -> 8
str.find('x') -> string::npos
```

As with string comparison, the methods for searching a string consider uppercase and lowercase characters to be different.

# Iterating through the characters in a string

Even though the methods exported by the `string` class give you the tools you need to implement string applications from scratch, it is usually easier to write programs by adapting existing code examples that implement particularly common operations. In programming terminology, such illustrative examples are called *patterns*. When you work with strings, one of the most important patterns involves iterating through the characters in a string, which requires the following code:

```
for (int i = 0; i < str.length(); i++) {
 ... body of loop that manipulates str[i] ...
}
```

On each loop cycle, the selection expression `str[i]` refers to the i-th character in the string. Because the purpose of the loop is to process every character, the loop continues until `i` reaches the length of the string. Thus, you can count the number of spaces in a string using the following function: