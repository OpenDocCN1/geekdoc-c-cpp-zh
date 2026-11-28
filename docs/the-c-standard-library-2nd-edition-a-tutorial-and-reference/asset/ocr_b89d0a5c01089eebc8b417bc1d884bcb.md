# string& string::assign (const string& str, size_type str_idx, size_type str_num)

+   - Assigns at most str_num characters of str, starting with index str_idx.
+   - Returns *this.
+   - Throws out_of_range if str_idx > str.size().

# string& string::operator = (const char* cstr)

# string& string::assign (const char* cstr)

+   - Both operations assign the characters of the C-string cstr.
+   - They assign all characters of cstr up to but not including '\0'.
+   - Both operations returns *this.
+   - Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
+   - Both operations throw length_error if the resulting size exceeds the maximum number of characters.

# string& string::assign (const char* chars, size_type chars_len)

+   - Assigns chars.len characters of the character array chars.
+   - Returns *this.
+   - Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string& string::operator = (char c)

+   - Assigns character c as the new value.
+   - Returns *this.
+   - After this call, *this contains only this single character.

# string& string::assign (size_type num, char c)

+   - Assigns num occurrences of character c.
+   - Returns *this.
+   - Throws length_error if num is equal to string::npos.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string& string::assign (InputIterator beg, InputIterator end)

+   - Assigns all characters of the range [beg,end).
+   - Returns *this.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string& string::operator = (initializer_list)

# string& string::assign (initializer-list)

+   - Both operations assign the characters of initializer-list.