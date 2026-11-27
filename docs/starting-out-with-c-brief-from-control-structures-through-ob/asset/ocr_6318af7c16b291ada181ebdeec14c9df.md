| Member Function Example | Description |
| :--- | :--- |
| `theString.compare(str);` | Performs a comparison like the `strcmp` function (see Chapter 4), with the same return values. `str` can be a string object or a character array. |
| `theString.compare(x, n, str);` | Compares `theString` and `str`, starting at position `x`, and continuing for `n` characters. The return value is like `strcmp`. `str` can be a string object or character array. |
| `theString.copy(str, x, n);` | Copies the character array `str` to `theString`, beginning at position `x`, for `n` characters. If `theString` is too small, the function will copy as many characters as possible. |
| `theString.empty();` | Returns true if `theString` is empty. |
| `theString.end();` | Returns an iterator pointing to the last character of the string in `theString`. |
| `theString.erase(x, n);` | Erases `n` characters from `theString`, beginning at position `x`. |
| `theString.find(str, x);` | Returns the first position at or beyond position `x` where the string `str` is found in `theString`. `str` may be either a string object or a character array. |
| `theString.find('z', x);` | Returns the first position at or beyond position `x` where `'z'` is found in `theString`. |
| `theString.insert(x, n, 'z');` | Inserts `'z'` `n` times into `theString` at position `x`. |
| `theString.insert(x, str);` | Inserts a copy of `str` into `theString`, beginning at position `x`. `str` may be either a string object or a character array. |
| `theString.length();` | Returns the length of the string in `theString`. |
| `theString.replace(x, n, str);` | Replaces the `n` characters in `theString` beginning at position `x` with the characters in string object `str`. |
| `theString.resize(n, 'z');` | Changes the size of the allocation in `theString` to `n`. If `n` is less than the current size of the string, the string is truncated to `n` characters. If `n` is greater, the string is expanded and `'z'` is appended at the end enough times to fill the new spaces. |
| `theString.size();` | Returns the length of the string in `theString`. |
| `theString.substr(x, n);` | Returns a copy of a substring. The substring is `n` characters long and begins at position `x` of `theString`. |
| `theString.swap(str);` | Swaps the contents of `theString` with `str`. |