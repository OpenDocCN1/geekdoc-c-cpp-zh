| FUNCTION | DESCRIPTION |
|---|---|
| find_first_of( const string& str, size_t offset = 0 ) | Searches a string object for the first occurrence of any character in the string, str, starting at position offset, and returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is 0. |
| find_last_of( char ch, size_t offset=npos ) | Searches backward through a string object for the last occurrence of the character, ch, starting at position offset, and returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |
| find_last_of( const char* pstr, size_t offset=npos ) | Searches backward through a string object for the last occurrence of any character in the null-terminated string, pstr, starting at position offset, and returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |
| find_last_of( const char* pstr, size_t offset, size_t count ) | Searches backward through a string object for the last occurrence of any of the first count characters in the null-terminated string, pstr, starting at position offset, and returns the index position where the character is found as a value of type size_t. |
| find_last_of( const string& str, size_t offset=npos ) | Searches backward through a string object for the last occurrence of any character in the string, str, starting at position offset, and returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |

With all versions of the `find_first_of()` and `find_last_of()` functions, `string::npos` will be returned if no matching character is found.

With the same search as the last fragment, you could see what the `find_last_of()` function does with the same search string “had”.

```
size_t count(0);
size_t offset(string::npos);
while(true)
{
    offset = str.find_last_of(substr, offset);
    if(string::npos == offset)
        break;
    --offset;
    ++count;
}
```