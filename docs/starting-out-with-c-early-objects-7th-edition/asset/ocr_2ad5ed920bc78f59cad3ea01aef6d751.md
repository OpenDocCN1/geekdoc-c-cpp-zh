```
greeting = name;
```

You will learn about other useful string class functions and operators in Chapter 12.

# 3.10 Using C-Strings

CONCEPT: C-strings provide another way to store and work with strings.

In C, and in C++ prior to the introduction of the string class, strings were stored as a set of individual characters. A group of contiguous 1-byte memory cells was set up to hold them, with each cell holding just one character of the string. A group of memory cells like this is called an array. You will learn more about arrays in Chapter 7, but for now you just need to know how to set up and use them to hold words with the characters that make up a string.

Because this was the way to create a string variable in C, a string defined in this manner is called a C-string. Here is a statement that defines word to be an array of characters that will hold a C-string and initializes it to “Hello”:

```
char word[6] = "Hello";
```

Notice that the way we define word is similar to the way we define any other variable. The data type is specified first and then the variable name is given. The only difference is the [10] that follows the name of the variable. This is called a size declarator. It tells how many memory cells to set up to hold the characters in the C-string.

As with string constants, the null character is automatically appended to the end of a C-string to mark its end. Figure 3-4 shows what the contents of the word variable would look like in memory.