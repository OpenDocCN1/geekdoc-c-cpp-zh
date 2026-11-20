than zero, depending on whether the string pointed to by the first argument is less than, equal to, or greater than the string pointed to by the second argument. Here's an example:

```
const char* str1 { "Jill" };
const char* str2 { "Jacko" };
int result { std::strcmp(str1, str2) };
if (result < 0)
    std::cout << str1 << " is less than " << str2 << '.' << std::endl;
else if (0 == result)
    std::cout << str1 << " is equal to " << str2 << '.' << std::endl;
else
    std::cout << str1 << " is greater than " << str2 << '.' << std::endl;
```

This fragment compares the strings str1 and str2, and uses the value returned by strcmp() to execute one of three possible output statements.

Comparing strings works by comparing the character codes of successive pairs of corresponding characters. The first pair of characters that are different determines whether the first string is less than or greater than the second string. Two strings are equal if they contain the same number of characters, and the corresponding characters are identical. Of course, the output is:

> Jill is greater than Jacko.

The wcscmp() function is the wide-character string equivalent of strcmp().

# Searching Null-terminated Strings

The strspn() function searches a string for the first character that is not in a given set and returns the index of the character found. The first argument is a pointer to the string to be searched, and the second is a pointer to a string containing the set of characters. You could search for the first character that is not a vowel like this:

```
char str1[] { "I agree with everything." };
const char* vowels { "aeiouAEIOU" };
size_t index { std::strspn(str1, vowels) };
std::cout << "The first character that is not a vowel is '" << str1[index]
          << "' at position " << index << std::endl;
```

This searches str for the first character that is not contained in vowels. Note that I included a space in the vowels set, so a space will be ignored so far as the search is concerned. The output from this fragment is:

> The first character that is not a vowel is 'g' at position 3

Another way of looking at the return value from strspn() is that it represents the length of the substring, starting from the first character in the first argument string that consists entirely of characters in the second argument string. In the example it is the first three characters "I a". The wcspn() function is the wide-character string equivalent of strspn().

The strpbrk() function returns a pointer to the position in the first argument of a substring specified by the second argument. Here's a fragment that shows this in action:

```
char str1[] { "I agree with everything." };
const char* substring { "ever" };
```