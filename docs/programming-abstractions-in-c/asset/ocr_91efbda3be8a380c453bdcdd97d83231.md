# TABLE 4-3 Useful methods in the stream classes

| Methods supported by all streams | |
|---|---|
| `stream.fail()` | Returns `true` if the stream is in a failure state. This condition usually occurs when you try to read data past the end of the file, but may also indicate an integrity error in the data. |
| `stream.eof()` | Returns `true` if the stream is positioned at the end of the file. Given the semantics of the C++ stream library, the `eof` method is useful _only_ after a call to `fail`. At that point, calling `eof` allows you to test whether the failure indication was caused by the end of file or some other data error. |
| `stream.clear()` | Resets the status bits associated with the stream. You need to call this method whenever you need to reuse a stream after a failure has occurred. |
| Methods supported by all file streams | |
| `stream.open(filename)` | Attempts to open the named file and attach it to the stream. The direction of file transfer is determined by the stream type: input streams are opened for input, output streams are opened for output. The `filename` parameter is a C-style string, which means that you will need to call `c_str` on any C++ string. You can check whether the `open` method fails by calling the `fail` method. |
| `stream.close()` | Closes the file attached to the stream. |
| Methods supported by all input streams | |
| `stream >> variable` | Reads formatted data into a variable. The data format is controlled by the variable type and whatever input manipulators are in effect. |
| `stream.get()` | Returns the next character in the stream. The return value is an integer, which makes it possible to identify the end-of-file character, which is represented by the constant `EOF`. |
| `stream.unget()` | Backs up the internal pointer of the stream so that the last character read will be read again by the next call to `get`. |
| `getline(stream, str)` | Reads the next line of input from `stream` into the string `str`. |
| Methods supported by all output streams | |
| `stream << expression` | Writes formatted data to an output stream. The data format is controlled by the expression type and whatever output manipulators are in effect. |
| `stream.put(ch)` | Writes the character `ch` to the output stream. |

If the requested file is missing, the stream will record that error and let you check for it by calling the predicate method `fail`. It is your responsibility as a programmer to recover from such failures, and you will see various strategies for doing so later in this chapter.