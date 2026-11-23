```
<< ", party of " << partySize << endl;
if (partySize > 10) {
    cout << "An extra gratuity will apply." << endl;
}
}
```

Code snippet from PeekPeek.cpp

# getline()

Obtaining a single line of data from an input stream is so common that a method exists to do it for you. The `getline()` method fills a character buffer with a line of data up to the specified size. The specified size includes the `\0` character. Thus, the following code will read a maximum of `kBufferSize-1` characters from `cin`, or until an end-of-line sequence is read:

```
char buffer[kBufferSize];
cin.getline(buffer, kBufferSize);
```

Code snippet from Getline\Getline.cpp

When `getline()` is called, it reads a line from the input stream, up to and including the end-of-line sequence. However, the end-of-line character or characters do not appear in the string. Note that the end-of-line sequence is platform dependent. For example, it can be `\r\n`, or `\n`, or `\n\r`.

There is a form of `get()` that performs the same operation as `getline()`, except that it leaves the newline sequence in the input stream.

There is also a function called `getline()` that can be used with C++ strings. It is defined in the `<string>` header file and is in the `std` namespace. It takes a stream reference, a `string` reference, and an optional delimiter as parameters:

```
string myString;
std::getline(cin, myString);
```

Code snippet from Getline\Getline.cpp

# Handling Input Errors

Input streams have a number of methods to detect unusual circumstances. Most of the error conditions related to input streams occur when there is no data available to read. For example, the end of stream (referred to as _end-of-file_, even for non-file streams) may have been reached. The most common way of querying the state of an input stream is to access it within a conditional. For example, the following loop will keep looping as long as `cin` remains in a good state:

```
while (cin) { ... }
```

You can input data at the same time:

```
while (cin >> ch) { ... }
```