```
iterator string :: insert ( const_iterator pos,
InputIterator beg, InputIterator end )
```

+   - Inserts all characters of the range [beg, end) before the character to which iterator pos refers.
+   - Returns the position of the first character inserted or pos if none was inserted.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.
+   - Before C++11, pos had type iterator, and the return type was void.

```
iterator string :: insert ( const_iterator pos, initializer-list )
```

+   - Inserts all characters of initializer-list before the character to which iterator pos refers.
+   - Returns the position of the first character inserted or pos if none was inserted.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# Erasing Characters

```
void string :: clear () string & string :: erase ()
```

+   - Both functions delete all characters of the string. Thus, the string is empty after the call.
+   - erase() returns *this.

```
string & string :: erase ( size_type idx ) string & string :: erase ( size_type idx, size_type len )
```

+   - Both forms erase at most len characters of *this, starting at index idx.
+   - They return *this.
+   - If len is missing, all remaining characters are removed.
+   - Both forms throw out_of_range if idx > size().

```
iterator string :: erase ( const_iterator pos ) iterator string :: erase ( const_iterator beg, const_iterator end )
```

+   - Both forms erase the single character at iterator position pos or all characters of the range [beg, end), respectively.
+   - They return the position of the first character after the last removed character (thus, the second form returns end).
+   - Before C++11, pos, beg, and end had type iterator.

```
void string :: pop_back ()
```

+   - Erases the last character.
+   - Calling this for an empty string results in undefined behavior.
+   - Available since C++11.