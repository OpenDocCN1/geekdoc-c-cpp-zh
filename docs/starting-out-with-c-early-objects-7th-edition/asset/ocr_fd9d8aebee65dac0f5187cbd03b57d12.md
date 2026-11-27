| File Mode Flag | Meaning |
| :--- | :--- |
| `ios::app` | Append mode. If the file already exists, its contents are preserved and all output is written to the end of the file. By default, this flag causes the file to be created if it does not exist. |
| `ios::ate` | Initial output to the file will take place at the end of the file. |
| `ios::binary` | Binary mode. When a file is opened in binary mode, its contents are written to disk exactly as they appear in memory. (The default mode is text.) |
| `ios::in` | Input mode. Information will be read from the file. If the file does not exist, it will not be created and the open operation will fail. |
| `ios::out` | Output mode. Information will be written to the file. By default, the file's contents are discarded if it already exists. |
| `ios::trunc` | If the file already exists, its contents will be deleted (truncated). This is the default mode used by `ios::out`. |

# Using File Stream Constructors to Open Files

The ifstream, ofstream, and fstream classes all have constructors that can take a filename as an argument and open a file as well as associate it with the stream. This mode flags and automatically open the file. This eliminates the need for a separate call to open member function. Here are some examples:

```
ifstream infile("name.dat");
fstream iofile("name.dat", ios::in | ios::out);
```

# Testing for File Operation Errors

A call to open a file, such as `infile.open("name.dat", ios::in);` will fail if the names.dat file does not exist, or if the file is write protected and you attempt to open a file was successful before attempting to use the file. Testing for a successful file open operation is accomplished by calling the fail member function of the stream object immediately after the call to open the file (or after the call to the constructor). The value returned by the stream object's fail member function will be false (or zero) if the open operation was successful (or zero) if the open fails. Thus the expression `infile.fail()` will be true if the open will fail.

```
ifstream infile("customer.dat", ios::in);
```