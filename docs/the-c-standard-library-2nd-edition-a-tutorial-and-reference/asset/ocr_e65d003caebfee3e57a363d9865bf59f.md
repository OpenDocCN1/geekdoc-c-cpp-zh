# string::string (string&& str)

+   - The move constructor.
+   - Creates a new string initialized with the elements of the existing string str.
+   - The contents of str is undefined afterward.
+   - Available since C++11.

# string::string (const string& str, size_type str_idx)
string::string (const string& str, size_type str_idx, size_type str_num)

+   - Create a new string that is initialized by at most the first str_num characters of str, starting with index str_idx.
+   - If str_num is missing, all characters from str_idx to the end of str are used.
+   - Throws out_of_range if str_idx > str.size().

# string::string (const char* cstr)

+   - Creates a string that is initialized by the C-string cstr.
+   - The string is initialized by all characters of cstr up to but not including '\0'.
+   - Note that passing a null pointer (nullptr or NULL) results in undefined behavior.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string::string (const char* chars, size_type chars_len)

+   - Creates a string that is initialized by chars_len characters of the character array chars.
+   - Note that chars must have at least chars_len characters. The characters may have arbitrary values. Thus, '\0' has no special meaning.
+   - Throws length_error if chars_len is equal to string::npos.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string::string (size_type num, char c)

+   - Creates a string that is initialized by num occurrences of character c.
+   - Throws length_error if num is equal to string::npos.
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string::string (InputIterator beg, InputIterator end)

+   - Creates a string that is initialized by all characters of the range [beg,end).
+   - Throws length_error if the resulting size exceeds the maximum number of characters.

# string::string (InputIterator beg, InputIterator end)

+   - Creates a string that is initialized by all characters of the range [beg,end).
+   - Throws length_error if the resulting size exceeds the maximum number of characters.