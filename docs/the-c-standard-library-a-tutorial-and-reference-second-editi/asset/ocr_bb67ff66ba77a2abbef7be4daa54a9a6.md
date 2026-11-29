never clears any state flags. Thus, if a stream was not in a good state after closing and reopening it, you still have to call clear() to get to a good state. This is also the case if you open different file.

Instead of processing character by character, you could also print the entire contents of the file in one statement by passing a pointer to the stream buffer of the file as an argument to operator <<:

```
// write file contents to cout
std::cout << file.rdbuf();
```

See Section 15.14.3, page 846, for details.

# ## 15.9.4 Random Access

| Class | Member Function | Meaning |
| :--- | :--- | :--- |
| basic_istream<> | tellg() | Returns the read position |
| | seekg(pos) | Sets the read position as an absolute value |
| | seekg(offset,pos) | Sets the read position as a relative value |
| basic_ostream<> | tellp() | Returns the write position |
| | seekp(pos) | Sets the write position as an absolute value |
| | seekp(offset,pos) | Sets the write position as a relative value |

Table 15.36. Member Functions for Stream Positions

Table 15.36 lists the member functions defined for positioning within C++ streams. These functions distinguish between read and write position (g stands for get and p stands for put). Read-positioning functions are defined in basic_istream<>, and write-position functions are defined in basic_ostream<>. However, not all stream classes support positioning. For example, positioning the streams cin, cout, and cerr is not defined. The positioning of files is defined in the base classes because, usually, references to objects of type iostream and ostream are passed around.

The functions seekg() and seekp() can be called with absolute or relative positions. To handle absolute positions, you must use tellg() and tellp(), which return an absolute position as a value of type pos_type. This value is not an integral value or simply the position of the character as an index, because the logical position and the real position can differ. For example, in Windows text files, newline characters are represented by two characters in the file, even though it is logically only one character. Things are even worse if the file uses some multibyte representation for the characters.

The exact definition of pos_type is a bit complicated: The C++ standard library defines a global class template fpos<> for file positions. Class fpos<> is used to define types streampos for char and wstreampos for wchar_t streams. These types are used to define the pos_type of the corresponding character traits (see Section 16.1.4, page 855), and this pos_type member of the traits is used to define pos_type of the corresponding stream classes. Thus, you could also use streampos as the type for the stream positions. However, using long or unsigned long is wrong because streampos is not an integral type (anymore). For example:

14 Formerly, streampos was used for stream positions, and it was simply defined as unsigned long.