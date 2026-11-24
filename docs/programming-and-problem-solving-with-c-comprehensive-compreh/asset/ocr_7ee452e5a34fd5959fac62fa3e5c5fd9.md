# Input Streams and the Extraction Operator (>>)

The concept of a stream is fundamental to input and output in C++. Similar to how we have described an output stream, you can think of an input stream as a doorway through which characters come into your program from an input device.

As we saw in Chapter 2, to use stream input/output (I/O), we write the preprocessor directive

```
#include <iostream>
```

The header file iostream contains, among other things, the definitions of two data types: istream and ostream. These data types represent input streams and output streams, respectively. The header file also contains declarations that look like this: istream cin; ostream cout;

The first declaration says that cin (pronounced “see-in”) is a variable of type istream. The second says that our old friend cout is a variable of type ostream. The stream cin is associated with the standard input device (the keyboard).

As you have already seen, you can output values to cout by using the insertion operator (<<), which is sometimes pronounced “put to”: cout << 3 * price;

In a similar fashion, you can input data from cin by using the extraction operator (>>), sometimes pronounced “get from”: cin >> cost;

When the computer executes this statement, it inputs the next number you type on the keyboard (425, for example) and stores it into the variable cost.

The extraction operator >> takes two operands. Its left-hand operand is a stream expression (in the simplest case, just the variable cin). Its right-hand operand is a variable into which we store the input data. For now, let’s assume the variable is of a simple type (char, int, float, and so forth). Later in the chapter we discuss the input of string data.

You can use the >> operator several times in a single input statement. Each occurrence extracts (inputs) the next data item from the input stream. For example, there is no difference between the statement cin >> length >> width; and the pair of statements

```
cin >> length;
cin >> width;
```