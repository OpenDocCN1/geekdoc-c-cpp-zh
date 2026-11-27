example of how to use it.

```
string state = "New York";
int size = state.length();
```

The size variable now holds the value 10. Notice that a blank space is a character and is counted just like any other character. On the other hand, notice that the '0' null character you learned about in Chapter 2 that marks the end of a string constant, is not counted.

The string class also has special operators for working with strings. One of them is the + operator.

You have already encountered the + operator to add two numeric quantities. Because strings cannot be added, when this operator is used with string operands it concatenates them, or joins them together. Assume we have the following definitions and initializations in a program.

```
string greeting1 = "Hello ";
string greeting2;
string name = "People";
```

The following statements illustrate how string concatenation works.

```
greeting1 = greeting1 + name; // greeting1 now holds
"Hello World"
greeting2 = greeting1 + name; // greeting2 now holds
"Hello People"
```

Notice that the string stored in greeting1 has a blank as its last character. If the blank were not there, greeting2 would have been assigned the string "HelloWorld".

The last statement could also have been written using the += combined assignment operator.