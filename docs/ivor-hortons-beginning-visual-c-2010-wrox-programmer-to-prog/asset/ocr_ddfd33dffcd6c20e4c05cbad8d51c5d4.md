(continued)

| FUNCTION | DESCRIPTION |
|---|---|
| find_last_not_of(
 char ch,
 size_t offset=npos) | Searches backward through a string object for the last occurrence of a character that is not the character, ch, starting at position offset. The index position where the character is found is returned as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |
| find_last_not_of(
 const char* pstr,
 size_t offset=npos) | Searches backward through a string object for the last occurrence of any character that is not in the null-terminated string, pstr, starting at position offset. The index position where the character is found is returned as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |
| find_last_not_of(
 const char* pstr,
 size_t offset,
 size_t count) | Searches backward through a string object for the last occurrence of a character that is not among the first count characters in the null-terminated string, pstr, starting at position offset. The function returns the index position where the character is found as a value of type size_t. |
| find_last_not_of(
 const string& str,
 size_t offset=npos) | Searches backward through a string object for the last occurrence of any character not in the string, str, starting at position offset. The function returns the index position where the character is found as a value of type size_t. If you omit the second argument, the default value of offset is npos, which is the end of the string. |

As with previous search functions, string::npos will be returned if the search does not find a character. These functions have many uses, typically finding tokens in a string that may be separated by characters of various kinds. For example, text consists of words separated by spaces and punctuation characters, so you could use these functions to find the words in a block of text. Let’s see that working in an example.

# ## TRY IT OUT Sorting Words from Text

This example will read a block of text, and then extract the words and output them in ascending sequence. I’ll use the somewhat inefficient bubble sort function that you saw in Ex8_11 here. In Chapter 10, you will use a library function for sorting that would be much better, but you need to learn about some other stuff before you can use that. The program will also figure out how many times each word occurs and output the count for each word. Such an analysis is called a collocation. Here’s the code:

```
```cpp
// Ex8_14.cpp
// Extracting words from text
#include <iostream>
#include <iomanip>
#include <string>
using std::cin;
```
```

![](bbox=[0.04, 0.85, 0.11, 0.95])