
```
string& string::assign (const string& str, size_type str_idx, size_type str_num)
```
- Assigns at most str_num characters of str, starting with index str_idx.
- Returns *this.
- Throws out_of_range if str_idx > str.size().

```
string& string::operator= (const char* cstr)
string& string::assign (const char* cstr)
```
- Both operations assign the characters of the C-string cstr.
- They assign all characters of cstr up to but not including '\0'.
- Both operations return *this.
- Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::assign (const char* chars, size_type chars_len)
```
- Assigns chars_len characters of the character array chars.
- Returns *this.
- Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator= (char c)
```
- Assigns character c as the new value.
- Returns *this.
- After this call, *this contains only this single character.

```
string& string::assign (size_type num, char c)
```
- Assigns num occurrences of character c.
- Returns *this.
- Throws length_error if num is equal to string::npos.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::assign (InputIterator beg, InputIterator end)
```
- Assigns all characters of the range [beg,end).
- Returns *this.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator= (initializer-list)
string& string::assign (initializer-list)
```
- Both operations assign the characters of initializer-list.
- Both operations return *this.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.
- Available since C++11.

```
void string::swap (string& str)
```

```
void swap (string& str1, string& str2)
```

Both forms swap the value of two strings, either of *this and str or of str1 and str2.

- You should prefer these functions over copy assignment, if possible, because they are faster. In fact, they are guaranteed to have constant complexity. See Section 13.2.8, page 674, for details.

## Appending Characters

```
string& string::operator+= (const string& str)
```

```
string& string::append (const string& str)
```
- Both operations append the characters of str.
- They return *this.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (const string& str, size_type str_idx, size_type str_num)
```
- Appends at most str_num characters of str, starting with index str_idx.
- Returns *this.
- Throws out_of_range if str_idx > str.size().
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator+= (const char* cstr)
```

```
string& string::append (const char* cstr)
```
- Both operations append the characters of the C-string cstr.
- They return *this.
- Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (const char* chars, size_type chars_len)
```
- Appends chars_len characters of the character array chars.
- Returns *this.
- Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (size_type num, char c)
```
- Appends num occurrences of character c.
- Returns *this.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator+= (char c)
```

```
void string::push_back (char c)
```
- Both operations append character c.
- Operator += returns *this.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.

```
string& string::append (InputIterator beg, InputIterator end)
```
- Appends all characters of the range [beg,end).
- Returns *this.
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::operator+= (initializer-list)
```

```
void string::append (initializer-list)
```
- Both operations append all characters of initializer-list.
- Both operations return *this.
- Both operations throw length_error if the resulting size exceeds the maximum number of characters.
- Available since C++11.

## Inserting Characters

```
string& string::insert (size_type idx, const string& str)
```
- Inserts the characters of str so that the new characters start with index idx.
- Returns *this.
- Throws out_of_range if idx > size().
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::insert (size_type idx, const string& str, size_type str_idx, size_type str_num)
```
- Inserts at most str_num characters of str, starting with index str_idx, so that the new characters start with index idx.
- Returns *this.
- Throws out_of_range if idx > size().
- Throws out_of_range if str_idx > str.size().
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::insert (size_type idx, const char* cstr)
```
- Inserts the characters of the C-string cstr so that the new characters start with index idx.
- Returns *this.
- Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
- Throws out_of_range if idx > size().
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::insert (size_type idx, const char* chars, size_type chars_len)
```
- Inserts chars_len characters of the character array chars so that the new characters start with index idx.
- Returns *this.
- Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
- Throws out_of_range if idx > size().
- Throws length_error if the resulting size exceeds the maximum number of characters.

```
string& string::insert (size_type idx, size_type num, char c)
```

```
iterator string::insert (const_iterator pos, size_type num, char c)
```
- Insert num occurrences of character c at the position specified by idx or pos, respectively.
- The first form inserts the new characters so that they start with index idx.
- The second form inserts the new characters before the character to which iterator pos refers.
- The first form returns *this.
- The second form returns the position of the first character inserted or pos if none was inserted.
- Note that the overloading of these two functions results in a possible ambiguity. If you pass 0 as the first argument, it can be interpreted as an index, which is typically a conversion to unsigned, or as an iterator, which is typically a conversion to char*. In this case, you should pass an index with its exact type. For example:
```
std::string s;
...
s.insert(0, 1, ' '); // ERROR: ambiguous
s.insert(std::string::size_type(0), 1, ' '); // OK
```
- Both forms throw out_of_range if idx > size().
- Both forms throw length_error if the resulting size exceeds the maximum number of characters.
- Before C++11, pos had type iterator, and the return type of the second form was void.

```
iterator string::insert (const_iterator pos, char c)
```
- Inserts a copy of character c before the character to which iterator pos refers.
- Returns the position of the character inserted.
- Throws length_error if the resulting size exceeds the maximum number of characters.
- Before C++11, pos had type iterator.
