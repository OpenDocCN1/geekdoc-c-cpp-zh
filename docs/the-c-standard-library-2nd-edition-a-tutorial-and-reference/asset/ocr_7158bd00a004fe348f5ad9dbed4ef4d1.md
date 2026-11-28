# Member Functions for Searching and Finding

All search functions have the word find inside their name. They try to find a character position given a value that is passed as an argument. How the search proceeds depends on the exact name of the find function. Table 13.5 lists all the search functions for strings.

| String Function | Effect |
| :--- | :--- |
| find() | Finds the first occurrence of value |
| rfind() | Finds the last occurrence of value (reverse find) |
| find_first_of() | Finds the first character that is part of value |
| find_last_of() | Finds the last character that is part of value |
| find_first_not_of() | Finds the first character that is not part of value |
| find_last_not_of() | Finds the last character that is not part of value |

# Table 13.5. Search Functions for Strings

All search functions return the index of the first character of the character sequence that matches the scheme. If the search fails, they return npos. The search functions use the following argument scheme:

+   - The first argument is always the value that is searched for.
+   - The second optional value indicates an index at which to start the search in the string.
+   - The optional third argument is the number of characters of the value to search.

Unfortunately, this argument scheme differs from that of the other string functions. With the other string functions, the starting index is the first argument, and the value and its length are adjacent arguments. In particular, each search function is overloaded with the following set of arguments:

+   - const string& value
+     searches against the characters of the string value.
+   - const string& value, size_type idx
+     searches against the characters of value, starting with index idx in *this.
+   - const char* value
+     searches against the characters of the C-string value.
+   - const char* value, size_type idx
+     searches against the characters of the C-string value, starting with index idx in *this.
+   - const char* value, size_type idx, size_type value_len
+     searches against the value_len characters of the character array value, starting with index idx in *this. Thus, the null character ('\0') has no special meaning here inside value.
+   - const char value
+     searches against the character value.
+   - const char value, size_type idx
+     searches against the characters value, starting with index idx in *this.

For example: