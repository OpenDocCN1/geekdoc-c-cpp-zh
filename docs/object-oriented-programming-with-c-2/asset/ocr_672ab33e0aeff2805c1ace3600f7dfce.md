# # Chapter 9 C-Strings

# ## 9.1 Introduction

Consider the statement cout << "Welcome"; the cout statement displays the message "Welcome" on the screen. Let us now understand how the message "welcome" is stored in memory and how it is displayed. The message "Welcome" is stored in memory as follows:

| w | e | l | c | o | m | e | \0 |

Note that the last location in the memory block has the special character '\0'. The special character is automatically appended to the end of the message by the compiler.

In the statement cout << "Welcome"; the cout statement is provided with the starting address of the memory block. That is, the address of the first character 'w'. It will then continue to pick each character from the block and displays it till the '\0' is reached. This is how the message is displayed. Here, the message "Welcome" is a string. To be precise, it is a string constant.

A string in C is defined to be a sequence of characters terminated by the special character '\0'. The special character '\0' is called the null character and it is to indicate the end of a string.

Strings constitute the major part of data used by many C programs. In real programming environment, we need to perform many more operations over strings like accepting strings through keyboard, extracting a part of a string etc. String I/O operations and other manipulations over strings need variables to store them. The type of the variables inarguably happens to be an array of char type.

An array of char type to store the above string is to be declared as follows:

```
char s[8];
```

| s[0] | s[1] | s[2] | s[3] | s[4] | s[5] | s[6] | s[7] |
|---|---|---|---|---|---|---|---|
| w | e | l | c | o | m | e | \0 |