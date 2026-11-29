```
// overwrite with octal value
os.seekp(0);
os << "oct: " << oct << 15;
cout << os.str() << endl;
}
```

The output of this program is as follows:

```
dec: 15 hex: f

oct: 17 hex: f
float: 4.67 bitset: 0010110010011101
```

First, a decimal and a hexadecimal value are written to os. Next, a floating-point value and a bitset (written in binary) are appended. Using seekp(), the write position is moved to the beginning of the stream. So, the following call of operator << writes at the beginning of the string, thus overwriting the beginning of the existing string stream. However, the characters that are not overwritten remain valid. To remove the current contents from the stream, you can use the function str() to assign new contents to the buffer:

```
strm.str("");
```

The first lines written to os are each terminated with endl. This means that the string ends with a newline character. Because the string is printed followed by endl, two adjacent newline characters are written. This explains the empty lines in the output.

Before C++11, a typical programming error when dealing with string streams was to forget to extract the string with the function str() and to write to the stream directly instead. This was, from a compiler's point of view, a possible and reasonable thing to do because there was an implicit conversion to void* (see Section 15.4.3, page 760). As a result, instead of its value the state of the stream was written in the form of an address (see Section 15.3.3, page 756). With C++11, this conversion was replaced by an explicit conversion to bool, so passing a string stream with the output operator << without calling str() is no longer possible.

A typical use for writing to an output string stream is to define output operators for user-defined types (see Section 15.11.1, page 810).

Input string streams are used mainly for formatted reading from existing strings. For example, it is often easier to read data line by line and then analyze each line individually. The following lines read the integer x with the value 3 and the floating-point f with the value 0.7 from the string s:

```
int x;
float f;
std::string s = "3.7";
std::istringstream is(s);
is >> x >> f;
```