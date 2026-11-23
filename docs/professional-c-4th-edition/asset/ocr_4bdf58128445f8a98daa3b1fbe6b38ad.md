of overloaded definitions of the << operator to support outputting all kinds of different data types. You'll also find some useful public methods.

# put() and write()

put() and write() are raw output methods. Instead of taking an object or variable that has some defined behavior for output, put() accepts a single character, while write() accepts a character array. The data passed to these methods is output as is, without any special formatting or processing. For example, the following code snippet shows how to output a C-style string to the console without using the << operator:

```
const char* test = "hello there\n";
cout.write(test, strlen(test));
```

The next snippet shows how to write a single character to the console by using the put() method:

```
cout.put('a');
```

# flush()

When you write to an output stream, the stream does not necessarily write the data to its destination right away. Most output streams buffer, or accumulate data instead of writing it out as soon as it comes in. This is usually done to improve performance. Certain stream destinations, such as files, are much more performant if data is written in larger blocks, instead of for example character-by-character. The stream flushes, or writes out the accumulated data, when one of the following conditions occurs:

+   - A sentinel, such as the endl marker, is reached.
+   - The stream goes out of scope and is destroyed.
+   - Input is requested from a corresponding input stream (that is, when you make use of cin for input, cout will flush). In the section, "File Streams," you will learn how to establish this type of link.
+   - The stream buffer is full.
+   - You explicitly tell the stream to flush its buffer.

One way to explicitly tell a stream to flush is to call its flush() method, as in the following code:

```
cout << "abc";
cout.flush(); // abc is written to the console.
cout << "def";
cout << endl; // def is written to the console.
```

> **NOTE** Not all output streams are buffered. The cerr stream, for example, does not buffer its output.