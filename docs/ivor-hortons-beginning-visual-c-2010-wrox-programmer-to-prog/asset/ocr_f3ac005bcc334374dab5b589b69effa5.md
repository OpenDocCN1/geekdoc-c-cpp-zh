```
```cpp
cout << str1 << " is equal to " << str2 << '.' << endl;
else
cout << str1 << " is greater than " << str2 << '.' << endl;
```
```

This fragment compares the strings str1 and str2, and uses the value returned by strcmp() to execute one of three possible output statements.

Comparing the strings works by comparing the character codes of successive pairs of corresponding characters. The first pair of characters that are different determines whether the first string is less than or greater than the second string. Two strings are equal if they contain the same number of characters, and the corresponding characters are identical. Of course, the output is:

Jill is greater than Jacko.

The wcscmp() function is the wide-character string equivalent of strcmp().

# # Searching Null-Terminated Strings

The strspn() function searches a string for the first character that is _not_ contained in a given set and returns the index of the character found. The first argument is a pointer to the string to be searched, and the second argument is a pointer to a string containing the set of characters. You could search for the first character that is not a vowel like this:

```
```cpp
char* str = "I agree with everything.";
char* vowels = "aeioiuAEIOU";
size_t index = strspn(str, vowels);
cout << "The first character that is not a vowel is '" << str[index]
     << "' at position " << index << endl;
```
```

This searches str for the first character that is not contained in vowels. Note that I included a space in the vowels set, so a space will be ignored so far as the search is concerned. The output from this fragment is:

The first character that is not a vowel is 'g' at position 3

Another way of looking at the value the strspn() function returns is that it represents the length of the substring, starting from the first character in the first argument that consists entirely of characters in the second argument string. In the example it is the first three characters “I a”.

The wcsspn() function is the wide-character string equivalent of strspn().

The strstr() function returns a pointer to the position in the first argument of a substring specified by the second argument. Here’s a fragment that shows this in action:

```
```cpp
char* str = "I agree with everything.";
char* substring = "ever";
char* psubstr = strstr(str, substring);
if(!psubstr)
  cout << "\"" << substring << "\" not found in \"" << str << "\"" << endl;
else
  cout << "The first occurrence of \"" << substring
       << "\"" << " in \"" << str << "\"" << " is at position "
       << psubstr-str << endl;
```
```