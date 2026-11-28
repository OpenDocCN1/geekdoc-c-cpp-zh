you can return it as follows since C++11 (see Section 3.1.5, page 22, for details about returning values with move semantics):

```
std::ofstream openFile (const std::string& filename)
{
    std::ofstream file(filename);
    ...
    return file;
}
```

```
std::ofstream file;
file = openFile("xyz.tmp"); // use returned file stream (since C++11)
file << "hello, world" << std::endl;
```

Before C++11, you had to — and as an alternative you still can — allocate the file object on the heap and delete it later when it is no longer needed:

```
std::ofstream* filePtr = new std::ofstream("xyz.tmp");
...
delete filePtr;
```

For such a case, some smart pointer classes (see Section 5.2, page 76) should be used.

# 15.9.3 File Flags

A set of flags is defined in the class ios_base for precise control over the processing mode of a file (Table 15.33). These flags are of type openmode, which is a bitmask type similar to fmtflags.

| Flag | Meaning |
|---|---|
| in | Opens for reading (default for ifstream) |
| out | Opens for writing (default for ofstream) |
| app | Always appends at the end when writing |
| ate | Positions at the end of the file after opening ("at end") |
| trunc | Removes the former file contents |
| binary | Does not replace special characters |

Table 15.33. Flags for Opening Files

The flag binary configures the stream to suppress conversion of special characters or character sequences, such as end-of-line or end-of-file. In operating systems, such as Windows or OS/2, a line end in text files is represented by two characters (CR and LF). In normal text mode (binary is not set), newline characters are replaced by the two-character sequence, and vice versa, when reading or writing to avoid special processing. In binary mode (binary is set), none of these conversions take place.

The flag binary should always be used if the contents of a file do not consist of a character sequence but are processed as binary data. An example is the copying of files by reading the file to