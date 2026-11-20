In each case, the output of the statements is:

Hello there.
My name is James.

# EXAMPLE 2-24

The output of the C++ statements:

```cpp
cout << "Count...\n...\1\n...\2\n...\3";
```

or:

```cpp
cout << "Count.." << endl << "....1" << endl << "....2" << endl << "....3";
```

is:

```
Count...
...1
...2
....3
```

# EXAMPLE 2-25

Suppose that you want to output the following sentence in one line as part of a message:

It is sunny, warm, and not a windy day. We can go golfing.

Obviously, you will use an output statement to produce this output. However, in the programming code, this statement may not fit in one line as part of the output statement. Of course, you can use multiple output statements as follows:

```cpp
cout << "It is sunny, warm, and not a windy day. ";
cout << "We can go golfing." << endl;
```

Note the semicolon at the end of the first statement and the identifier cout at the beginning of the second statement. Also, note that there is no manipulator endl at the end of the first statement. Here, two output statements are used to output the sentence in one line. Equivalently, you can use the following output statement to output this sentence:

```cpp
cout << "It is sunny, warm, and not a windy day. " << "We can go golfing." << endl;
```

In this statement, note that there is no semicolon at the end of the first line, and the identifier cout does not appear at the beginning of the second line. Because there is no semicolon at the end of the first line, this output statement continues at the second line. Also, note the double quotation marks at the beginning and end of the sentences on each line. The string is broken into two strings, but both strings are part of the same output statement.