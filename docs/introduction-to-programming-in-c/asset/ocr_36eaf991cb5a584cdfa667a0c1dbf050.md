One more operator that has been overloaded for the string library is the square brackets [ ] operator, which is commonly associated with access to elements of arrays. The overload allows us to access any character position which has been previously defined for a named string object. For example, the instantiation of the string object B is as follows:

```
string B ("Mary had a little lamb ");
```

This string has twenty-three non-null characters, including the M in the initial position, which is position 0, through the final " ", which occurs immediately prior to its final double quote in position 22. The final space character can be changed to a period (.) using the following statement

```
A[22] = '.';
```

We need to be aware that the next position, i.e., 23, would contain the null terminator of the string. Overwriting that position would place another character in place of that null-terminator. Consequently, a display of the string using the cout statement

```
cout << A << endl;
```

will have unexpected results because the << operator will be looking for a subsequent null-terminator at the end of the string.

In addition, there is another method of the string class, called length, which will give the length in characters of a string, and another called at, which will retrieve the elements of the string character by character and will issue a status code when the termination of the string has been reached. The charAt method allows us to retrieve the a character at a specified position in a string. Also, there is a method that will locate the beginning