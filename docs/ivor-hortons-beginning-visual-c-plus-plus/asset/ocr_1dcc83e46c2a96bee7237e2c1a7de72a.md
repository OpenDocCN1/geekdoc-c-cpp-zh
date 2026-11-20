```
cout << endl << " Characters from the string " << substr << "\" were found " << count << " times in the string above." << endl;
```

This time, you are searching backward starting at index position string::npos, the end of the string, because this is the default starting position. The output from this fragment is:

```
The string to be searched is:
Smith, where Jones had had "had had", 'had had' had had
the examiners' approval.
Characters from the string "had" were found 38 times in the string above.
```

The result should not be a surprise. Remember, you are searching for occurrences of *any* of the characters in "had" in the string str. There are 32 in the "had" and "had" words, and 6 in the remaining words. Because you are searching backward through the string, you decrement offset within the loop when you find a character.

The last set of search facilities are versions of the find_first_not_of() and find_last_not_of() functions. All of the functions in the following table are const and return a value of type size_t.

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| find_first_not_of( char ch, size_t offset = 0) | Searches a string object for the first occurrence of a character that is not the character, ch, starting at position offset. The function returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is 0. |
| find_first_not_of( const char* pstr, size_t offset = 0) | Searches a string object for the first occurrence of a character that is not in the null-terminated string, pstr, starting at position offset, and returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is 0. |
| find_first_not_of( char* pstr, size_t offset, size_t count) | Searches a string object for the first occurrence of a character that is not in the first count characters of the null-terminated string, pstr, starting at position offset. The function returns the index position where the character is found as a value of type size_t. |
| find_first_not_of( const string& str, size_t offset = 0) | Searches a string object for the first occurrence of any character that is not in the string, pstr, starting at position offset. The function returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is 0. |