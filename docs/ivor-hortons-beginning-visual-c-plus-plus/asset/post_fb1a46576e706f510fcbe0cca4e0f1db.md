
The source string and the destination buffer can each accommodate a string containing 21 characters plus the terminating null. You copy the source string to destination in the last statement. The output statement makes use of the fact that the strcpy() function returns a pointer to the destination string, so the output is:

The destination string is: The more the merrier!

You must ensure that the destination string has sufficient space to accommodate the source string. If you don't, something will get overwritten in memory, and disaster is the likely result.

The strcpy_s() function is a more secure version of strcpy(). It requires an extra argument between the destination and source arguments that specifies the size of the destination string buffer. The strcpy_s() function returns an integer value of type errno_t that indicates whether an error occurred. Here's how you might use this function:

```cpp
const size_t LENGTH = 22;
const char source[LENGTH] = "The more the merrier!";
char destination[LENGTH];

errno_t error = strcpy_s(destination, LENGTH, source);

if(error == EINVAL)
    cout << "Error: The source or the destination is nullptr." << endl;
else if(error == ERANGE)
    cout << "Error: The destination is too small." << endl;
else
    cout << "The destination string is: " << destination << endl;
```

You need to include the cstring and cerrno headers for this to compile. The strcpy_s() function verifies that the source and destination are not nullptr and that the destination buffer has sufficient space to accommodate the source string. When either or both the source and destination are nullptr, the function returns the value EINVAL. If the destination buffer is too small, the function returns ERANGE. If the copy is successful, the return value is 0.

You have analogous wide-character versions of these copy functions; these are wcscpy() and wcscpy_s().

## Comparing Null-Terminated Strings

The strcmp() function compares two null-terminated strings that you specify by arguments that are pointers of type char*. The function returns a value of type int that is less than zero, zero, or greater than 0, depending on whether the string pointed to by the first argument is less than, equal to, or greater than the string pointed to by the second argument. Here's an example:

```cpp
char* str1("Jill");
char* str2("Jacko");
int result = strcmp(str1, str2);
if(result < 0)
    cout << str1 << " is less than " << str2 << '.' << endl;
else if(0 == result)
    cout << str1 << " is equal to " << str2 << '.' << endl;
else
    cout << str1 << " is greater than " << str2 << '.' << endl;
```

This fragment compares the strings str1 and str2, and uses the value returned by strcmp() to execute one of three possible output statements.

Comparing the strings works by comparing the character codes of successive pairs of corresponding characters. The first pair of characters that are different determines whether the first string is less than or greater than the second string. Two strings are equal if they contain the same number of characters, and the corresponding characters are identical. Of course, the output is:

> Jill is greater than Jacko.

The wcscmp() function is the wide-character string equivalent of strcmp().

## Searching Null-Terminated Strings

The strspn() function searches a string for the first character that is *not* contained in a given set and returns the index of the character found. The first argument is a pointer to the string to be searched, and the second argument is a pointer to a string containing the set of characters. You could search for the first character that is not a vowel like this:

```cpp
char* str = "I agree with everything.";
char* vowels = "aeiouAEIOU ";
size_t index = strspn(str, vowels);
cout << "The first character that is not a vowel is '" << str[index]
     << "' at position " << index << endl;
```

This searches str for the first character that is not contained in vowels. Note that I included a space in the vowels set, so a space will be ignored so far as the search is concerned. The output from this fragment is:

> The first character that is not a vowel is 'g' at position 3

Another way of looking at the value the strspn() function returns is that it represents the length of the substring, starting from the first character in the first argument that consists entirely of characters in the second argument string. In the example it is the first three characters "I a".

The wcsspn() function is the wide-character string equivalent of strspn().

The strstr() function returns a pointer to the position in the first argument of a substring specified by the second argument. Here's a fragment that shows this in action:

```cpp
char* str = "I agree with everything.";
char* substring = "ever";
char* psubstr = strstr(str, substring);
if(!psubstr)
    cout << "\"" << substring << "\" not found in \"" << str << "\"" << endl;
else
    cout << "The first occurrence of \"" << substring
         << "\" in \"" << str << "\" is at position "
         << psubstr-str << endl;
```

The third statement calls the `strstr()` function to search `str` for the first occurrence of the substring. The function returns a pointer to the position of the substring if it is found, or `NULL` when it is not found. The `if` statement outputs a message, depending on whether or not `substring` was found in `str`. The expression `psubstr - str` gives the index position of the first character in the substring. The output produced by this fragment is:

The first occurrence of “ever” in “I agree with everything.” is at position 13

## TRY IT OUT Searching Null-Terminated Strings

This example searches a given string to determine the number of occurrences of a given substring.

![](img/285328c3dc38864544b261ce1963585c_255_0.png)

```cpp
// Ex4_12.cpp
// Searching a string
#include <iostream>
#include <cstring>
using std::cout;
using std::endl;
using std::strstr;

int main()
{
   char* str("Smith, where Jones had had \"had had\" had had \"had\"." 
             "\n\"Had had\" had had the examiners' approval.*");
   char* word("had");
   cout << "The string to be searched is: *"
        << endl << str << endl;

   int count(0);
   char* pstr(str); // Pointer to search start position in str
   char* found(nullptr); // Pointer to occurrence of word in str

   while(true)
   {
      found = strstr(pstr, word);
      if(!found)
         break;
      ++count;
      pstr = found+strlen(word); // Set next search start as 1 past the word found
   }

   cout << "\"" << word << "\" was found *"
        << count << " times in the string." << endl;
   return 0;
}
```

The output from this example is:

```
The string to be searched is: Smith, where Jones had had “had had” had had “had”.
“Had had” had had the examiners’ approval.
“had” was found 10 times in the string.
```

## How It Works

All the action takes place in the indefinite while loop:

```cpp
while(true)
{
    found = strstr(pstr, word);
    if(!found)
        break;
    ++count;
    pstr = found+strlen(word); // Set next search start as 1 past the word found
}
```

The first step is to search the string for word starting at position pstr, which initially is the beginning of the string. You store the address that strstr() returns in found; this will be nullptr if word was not found in pstr, so the if statement ends the loop in that case.

If found is not nullptr, you increment the count of the number of occurrences of word, and update the pstr pointer so that it points to one character past the word instance that was found in pstr. This will be the starting point for the search on the next loop iteration.

From the output, you can see that word was found ten times in str. Of course, “Had” doesn’t count because it starts with an uppercase letter.

## C++/CLI PROGRAMMING

Dynamic memory allocation works differently with the CLR, and the CLR maintains its own memory heap that is independent of the native C++ heap. The CLR automatically deletes memory that you allocate on the CLR heap when it is no longer required, so you do not need to use the delete operator in a program written for the CLR. The CLR may also compact memory to avoid fragmentation from time to time. Thus, at a stroke, the CLR greatly reduces the possibility of memory leaks and memory fragmentation. The management and clean-up of heap that the CLR provides is described as garbage collection — the garbage being your discarded variables and objects. The heap that is managed by the CLR is called the garbage-collected heap. You use the gcnew operator instead of new to allocate memory in a C++/CLI program; the ‘gc’ prefix is a cue to the fact that you are allocating memory on the garbage-collected heap, and not the native C++ heap, where all the housekeeping is down to you.

The CLR garbage collector is able to delete objects and release the memory that they occupy when they are no longer required. An obvious question arises: How does the garbage collector know when an object on the heap is no longer required? The answer is quite simple. The CLR keeps track of every variable that references each object in the heap; when there are no variables containing the address of a given object, the object can no longer be referred to in a program, and therefore can be deleted.

Because the garbage collection process can involve compacting the heap memory area to remove fragmented unused blocks of memory, the addresses of data items that you have stored in the heap can change. Consequently, you cannot use ordinary native C++ pointers with the garbage-collected heap, because if the location of the data that is pointed to changes, the pointer will no longer be
