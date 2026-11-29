(such as 16/32-bit int, 64-byte double).

+   - In unformatting input, such as get(), getlin(), read(), it reads the characters as they are, without conversion.

# **Formatting Input via the Overloaded Stream Extraction >> Operator**

The istream class overloads the extraction >> operator for each of the C++ fundamental types (char, unsigned char, signed char, short, unsigned short, int, unsigned int, long, unsigned long, long long (C++11), unsigned long long (C++11), float, double and long double. It performs formatting by converting the input texts into the internal representation of the respective types.

```
```cpp
istream & operator<< (type &)   // type of int, double etc.
```
```

The >> operator returns a reference to the invokind istream object. Hence, you can concatenate >> operations, e.g., cin >> number1 << number2 <<...

The >> operator is also overloaded for the following pointer types:

+   - const char *, const signed char *, const unsigned char *: for inputting C-strings. It uses whitespace as delimiter and adds a terminating null character to the C-string.

# **Flushing the Input Buffer - ignore()**

You can use the ignore() to discard characters in the input buffer:

```
```cpp
istream & ignore (int n = 1, int delim = EOF);
// Read & discard up to n characters or delim, whichever comes first

// Examples
cin.ignore(numeric_limits<streamsize>::max());       // Ignores to the end-of-file
cin.ignore(numeric_limits<streamsize>::max(), '\n');  // Ignores to the end-of-line
```
```