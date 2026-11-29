```
string& string::append (size_type num, char c)
```

+   - Appends num occurrences of character c.
+   - Returns *this.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator+= (char c)
```

```
void string::push_back (char c)
```

+   - Both operations append character c.
+   - Operator += returns *this.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (InputIterator beg, InputIterator end)
```

+   - Appends all characters of the range [beg,end).
+   - Returns *this.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator+= (initializer-list)
```

```
void string::append (initializer-list)
```

+   - Both operations append all characters of initializer-list.
+   - Both operations return returns *this.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.
+   - Available since C++11.

# Inserting Characters

```
string& string::insert (size_type idx, const string& str)
```

+   - Inserts the characters of str so that the new characters start with index idx.
+   - Returns *this.
+   - Throws out_of_range if idx > size().
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::insert (size_type idx, const string& str, size_type str_idx, size_type str_num)
```

+   - Inserts at most str_num characters of str, starting with index str_idx, so that the new characters start with index idx.
+   - Returns *this.
+   - Throws out_of_range if idx > size().
+   - Throws out_of_range if str_idx > str.size().
+   - Throws length_error if the resulting size exceeds the maximum number of characters.