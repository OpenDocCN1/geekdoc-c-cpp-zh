```
<< endl
<< std::setiosflags(ios::left);    // Left-justify the output
for(size_t i = 0; i < nstrings; i++)
{
    if(i % 5 == 0)
        cout << endl;
    cout << setw(maxwidth+2) << strings[i];
}
```

This outputs each element in a field of maxwidth+2 characters. Each word is left-justified in the field because of the call to the setiosflags() manipulator with the argument ios::left. Unlike setw(), the setiosflags() manipulator remains in effect until you reset it.

# Searching Strings

You have four versions of the find() function that search a string object for a given character or substring, and they are described in the following table. All the find() functions are const.

| FUNCTION PROTOTYPE | DESCRIPTION |
|---|---|
| size_t find( char ch, size_t offset=0 | Searches a string object for ch, starting at index position offset. You can omit the second argument, in which case, the default value is 0. |
| size_t find( const char* pstr, size_t offset=0 | Searches a string object for the null-terminated string pstr, starting at index position offset. You can omit the second argument, in which case, the default value is 0. |
| size_t find( const char* pstr, size_t offset, size_t count) | Searches a string object for the first count characters of the null-terminated string pstr, starting at index position offset. |
| size_t find( const string& str, size_t offset=0 | Searches a string object for the string object str, starting at index position offset. You can omit the second argument, in which case, the default value is 0. |

In each case, find() returns the index position where the character or first character of the substring was found, and returns string::npos if the item was not found. This is a constant defined in the string class that represents an illegal position in a string object; it is used generally to signal a search failure.

Here's a fragment showing some of the ways you might use find():

```
string phrase("So near and yet so far");
string str("So near");
```