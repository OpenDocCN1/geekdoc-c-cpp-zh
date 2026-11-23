```
// 7. Confirm that the value is 54021.
const int expected { 54021 };
if (testVal == expected) {
    print("Test passed: Value is {}.", expected);
} else {
    print("Test failed: Value is not {} (it was {}).", expected, testVal);
}
```

# Linking Streams Together

A link can be established between any input and output streams to give them flush-on-access behavior. In other words, when data is requested from an input stream, its linked output stream is automatically flushed. This behavior is available to all streams but is particularly useful for file streams that may be dependent upon each other.

Stream linking is accomplished with the tie() member function. To tie an output stream to an input stream, call tie() on the input stream, and pass the address of the output stream. To break the link, pass nullptr.

The following program ties the input stream of one file to the output stream of an entirely different file. You could also tie it to an output stream on the same file, but bidirectional I/O (covered in the next section) is perhaps a more elegant way to read and write the same file simultaneously.

```
ifstream inFile { "input.txt" };    // Note: input.txt must exist.
ofstream outFile { "output.txt" };

// Set up a link between inFile and outFile.
inFile.tie(outFile);

// Output something to outFile. Normally, this would
// not be flushed until end-of-stream is not sent.
outFile << "Hello there!";

// outFile has NOT been flushed.

// Read some text from inFile. This will trigger flush() on outFile.
string nextToken;
inFile >> nextToken;

// outFile HAS been flushed.
```

The flush() member function is defined on the ostream base class, so you can also link an output stream to another output stream. Here's an example:

```
outFile.tie(anotherOutputFile);
```

Such a relationship means that every time you write to one file, the buffered data that has been sent to the other file is flushed. You can use this mechanism to keep two related files synchronized.

One example of this stream linking is the link between cout and cin. Whenever you try to input data from cin, cout is automatically flushed. There is also a link between cerr and cout, meaning that any output to cerr causes cout to flush. The clog stream, on the other hand, is not linked to cout. The wide versions of these streams have similar links.

# Read an Entire File

You can use getline() to read the entire contents of a file by specifying \0 as the delimiter. This works only as long as the file doesn't contain any \0 characters in its contents. For example:

```
ifstream inputFile { "some_data.txt" };
```