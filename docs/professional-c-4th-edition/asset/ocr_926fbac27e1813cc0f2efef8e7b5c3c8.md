# # Output Basics

Output streams are defined in the `<ostream>` header file. Most programmers include `<iostream>` in their programs, which in turn includes the headers for both input streams and output streams. The `<iostream>` header also declares all predefined stream instances: `cout`, `cin`, `cerr`, `clog`, and the wide versions.

The `<<` operator is the simplest way to use output streams. C++ basic types, such as `int`s, pointers, doubles, and characters, can be output using `<<`. In addition, the C++ `string` class is compatible with `<<`, and C-style strings are properly output as well. Following are some examples of using `<<`:

```
```cpp
int i = 7;
cout << i << endl;

char ch = 'a';
cout << ch << endl;

string myString = "Hello World.";
cout << myString << endl;
```
```

The output is as follows:

```
```
7
a
Hello World.
```
```

The `cout` stream is the built-in stream for writing to the console, or _standard output_. You can "chain" uses of `<<` together to output multiple pieces of data. This is because the `<<` operator returns a reference to the stream as its result so you can immediately use `<<` again on the same stream. Here is an example:

```
```cpp
int j = 11;
cout << "The value of j is " << j << "!" << endl;
```
```

The output is as follows:

```
```
The value of j is 11!
```
```

C++ streams correctly parse C-style escape sequences, such as strings that contain `\n`. You can also use `std::endl` to start a new line. The difference between using `\n` and `endl` is that `\n` just starts a new line while `endl` also flushes the buffer. Watch out with `endl` because too many flushes might hurt performance. The following example uses `endl` to output and flush several lines of text with just one line of code:

```
```cpp
cout << "Line 1" << endl << "Line 2" << endl << "Line 3" << endl;
```
```

The output is as follows:

```
```
Line 1
Line 2
Line 3
```
```

# ## Methods of Output Streams

The `<<` operator is, without a doubt, the most useful part of output streams. However, there is additional functionality to be explored. If you look at the `<ostream>` header file, you'll see many lines