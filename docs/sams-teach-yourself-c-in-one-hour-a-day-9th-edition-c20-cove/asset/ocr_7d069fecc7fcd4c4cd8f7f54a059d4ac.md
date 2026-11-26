```
I love C++ strings
Copy of concatenated string:
I love C++ strings
Length of concat string: 18
```

# Analysis

Try to understand the output and correlate it to the various elements in code. Don't let new syntax features bother you at this stage. The program starts by displaying a string that has been initialized in Line 7 to “Hello std::string”. It then asks the user to enter two lines of text, which are stored in variables `firstline` and `secondline` in Lines 12 and 16. The actual concatenation is simple and looks like an arithmetic addition in Line 19, where even a space has been added to the first line. The act of copying is a simple act of assigning in Line 24. Determining the length of the string is done by invoking `length()` on it in Line 27.

> **Note**
> 
> To use a C++ string, you need to include the header `string`:
> 
> `#include <string>`
> 
> This is also visible in Line 1 in Listing 4.7.

To learn the various functions of `std::string` in detail, take a quick look at Lesson 16, “The STL `string` Class.” Because you have not learned about classes and templates yet, ignore sections that seem unfamiliar in that lesson and concentrate on understanding the gist of the samples.

# Summary

This lesson taught you about the basics of arrays: what they are and where they can be used. You learned how to declare an array, initialize an array, access elements in an array, and write values to elements in an array. You learned how important it is to avoid exceeding the limits, also called `bounds`, of an array in order to avoid `buffer overﬂows`. You also learned the importance of ensuring that input is checked before using it to index elements to ensure that the limits of an array are not crossed.

Dynamic arrays are arrays in which the programmer doesn’t need to worry about fixing the max length of an array at compile time. These arrays allow for better memory management if usage is less than the expected maximum.

You also learned that C-style strings are a special case of `char` arrays, where the end of the string is marked by the null-terminating character ‘\0’. More importantly, though, you learned that C++ offers a far better option in `std::string`, which provides convenient utility functions that enable you to determine the length, concatenate, and perform similar actions.