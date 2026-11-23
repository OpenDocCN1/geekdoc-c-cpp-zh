
With this custom formatter, you can use the modern std::print() and println() functions to print a muffin. Here is an example:

```
println("The muffin is a } -- yummy!", myMuffin);
```

Yet another option to print Muffins is to overload the << operator after which you output a Muffin just like you output a string—by providing it as an argument to operator<<. Additionally, you can overload the >> operator so that you can input muffins from an input stream. Chapter 15 covers the details of overloading the << and >> operators.

## Custom Manipulators

The Standard Library comes with a number of built-in stream manipulators, but, if need be, custom manipulators can be written.

Writing your own non-parameterized manipulator is easy. Here’s a simple example defining a tab output manipulator which outputs the tab character to a given stream:

```
ostream& tab(ostream& stream) { return stream << '\t'; }

int main()
{
    cout << "Test" << tab << "!" << endl;
}
```

Writing custom parameterized manipulators is more complicated. It involves using functionality exposed by ios_base, such as xalloc(), iword(), pword(), and register_callback(). Since such manipulators are rarely needed, this text does not further discuss this topic. Consult your favorite Standard Library reference in case you are interested.

## STRING STREAMS

String streams provide a way to use stream semantics with strings. In this way, you can have an in-memory stream that represents textual data. For example, in a GUI application you might want to use streams to build up textual data, but instead of outputting the text to the console or a file, you might want to display the result in a GUI element like a message box or an edit control. Another example could be that you want to pass a string stream around to different functions, while retaining the current read position, so that each function can process the next part of the stream. String streams are also useful for parsing text, because streams have built-in tokenizing functionality.

The std::ostringstream class is used to write data to a string, while std::istringstream is used to read data from a string. The o in ostringstream stands for output, while the i in istringstream stands for input. They are both defined in <sstream>. Because ostringstream and istringstream inherit the same behavior as ostream and istream, working with them is pleasantly similar.

The following program requests words from the user and outputs them to a single ostringstream, separated by commas and surrounded by double quotes. At the end of the program, the whole stream is turned into a string object using the str() member function and is written to the console. Input of tokens can be stopped by entering the token “done” or by closing the input stream with Control+D (Unix) or Control+Z (Windows).

```
println("Enter tokens. "
    "Control+D (Unix) or Control+Z (Windows) followed by Enter to end.");
ostringstream outStream;
bool firstLoop = true ;
while (cin) {
    string nextToken;
    print("Next Token: ");
    cin >> nextToken;
    if (!cin || nextToken == "done") { break; }
    if (firstLoop) { outStream << ""; ; }
    outStream << "" << nextToken << "\n";
    firstLoop = false;
}
println("\nThe end result is: {}." outStream.str());
```

Reading data from a string is similarly familiar. The following function creates and populates a Muffin object (see the earlier example) from a string input stream. The stream data is in a fixed format so that the function can easily turn its values into calls to muffin’s setters. This fixed format is the description of the muffin between double quotes, followed by the size, followed by true or false depending on whether the muffin has chocolate chips. For example, the following string is a valid muffin:

```
"Raspberry Muffin" 12 true
```

Here is the implementation. Note the use of the quoted manipulator to read a quoted string from the input stream.

```
Muffin createMuffin(istringstream& stream)
{
    Muffin muffin;
    // Assume data is properly formatted:
    // "Description" size chips
    string description;
    int size;
    bool hasChips;
    // Read all three values. Note that chips is represented
    // by the strings "true" and "false".
    stream >> quoted(description) >> size >> boolalpha >> hasChips;
    if (stream) { // Reading was successful.
        muffin.setSize(size);
        muffin.setDescription(description);
        muffin.setHasChocolateChips(hasChips);
    }
    return muffin;
}
```

> NOTE Turning an object into a “flattened” type, like a string, is often called marshaling. Marshaling is useful for saving objects to disk or sending them across a network.

An advantage of string streams over standard C++ strings is that, in addition to data, they know where the next read or write operation will take place, also called the current position.

Another advantage is that string streams support manipulators and locales to enable more powerful formatting compared to strings.

Finally, if you need to build up a string by concatenating several smaller strings, using a string stream will be more performant compared to concatenating string objects directly.

## SPAN-BASED STREAMS

C++23 introduces span-based streams, defined in <spanstream>, which allow you to use the stream metaphor on any fixed memory buffer you have available. How memory was allocated for that buffer is not important. The most important classes in this context that you’ll use are ispanstream for input, ospanstream for output, and spanstream for input and output. Technically, these are char instantiations for the class templates basic_ispanstream, basic_ospanstream, and basic_spanstream. There are also wide-character, wchar_t instantiations available called wispanstream, wospanstream, and wspanstream. Wide characters are mentioned earlier in this chapter and covered in more detail in Chapter 21. This section gives examples of the non-wide-character classes, as the others work very similarly.

The constructors of the span-based stream classes require an std::span. Chapter 18, “Standard Library Containers,” discusses span in detail and explains why and when you want to use it, but those details are not important for this section. The use of span in the context of span-based streams is straightforward, as you’ll see. In a nutshell, a span allows you to make a view over a contiguous block of memory. It’s a bit similar to how std::string_view allows you to create a read-only view over any kind of string, as discussed in Chapter 2. The difference is that a span can be a read-only view, but it can also be a writable view allowing modifications to the underlying buffer.

Here is an example of using an ispanstream to parse data stored in a fixed memory buffer called fixedBuffer. To construct a span over that buffer, you simply use the span constructor and pass it the location of the buffer.

```
char fixedBuffer[] { "11 2.222 Hello" };
ispanstream stream { span { fixedBuffer } };
int i; double d; string str;
stream >> i >> d >> str;
println("Parsed data: int: {}, double: {}, string: {}", i, d, str);
```

The output is as follows:

Parsed data: int: 11, double: 2.222, string: Hello

Using an `ospanstream` is similarly straightforward. The following code creates a fixed buffer of 32 chars, constructs a writable `ospanstream` view over that buffer, uses standard stream insertion operations to output some data to the buffer, and finally prints out the result:

```
char fixedBuffer[32] {};
ospanstream stream { span { fixedBuffer } };
stream << "Hello " << 2.22 << ' ' << 11;
print("Buffer contents: \"{}\"\n", fixedBuffer);
```

The output is:

Buffer contents: "Hello 2.222 11"

## FILE STREAMS

Files lend themselves well to the stream abstraction because reading and writing files always involves a position in addition to the data. In C++, the `std::ofstream` and `ifstream` classes provide output and input functionality for files. They are defined in `<fstream>`.

When dealing with the filesystem, it is especially important to detect and handle error cases. The file you are working with could be on a network file store that just went offline, or you may be trying to write to a file that is located on a disk that is full. Maybe you are trying to open a file for which the current user does not have permissions. Error conditions can be detected by using the standard error handling mechanisms described earlier.

The only major difference between output file streams and other output streams is that the file stream constructor can take the name of the file and the mode in which you would like to open it. The default mode is write, `ios_base::out`, which starts writing to a file at the beginning, overwriting any existing data. You can also open an output file stream in append mode by specifying the constant `ios_base::app` as the second argument to the file stream constructor. The following table lists the different constants that are available:

| CONSTANT | DESCRIPTION |
| :--- | :--- |
| `ios_base::app` | Open, and go to the end before each write operation. |
| `ios_base::ate` | Open, and go to the end once immediately after opening. |
| `ios_base::binary` | Perform input and output in binary mode as opposed to text mode. See the next section. |
| `ios_base::in` | Open for input, start reading at the beginning. |
| `ios_base::out` | Open for output, start writing at the beginning, overwriting existing data. |
| `ios_base::trunc` | Option for `out`. Delete all existing data (truncate). |
| `ios_base::noreplace` | Option for `out`. Open in exclusive mode. Open will fail if the file already exists. |
