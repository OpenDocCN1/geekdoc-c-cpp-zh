character argument, you can use getline() to read token by token, where the tokens are separated by that special delimiter.

Inside the outer loop, the individual words are searched and printed. The first statement searches for the beginning of the first word:

```
begIdx = line.find_first_not_of(delims);
```

The find_first_not_of() function returns the first index of a character that is not part of the passed string argument. Thus, this function returns the position of the first character that is not one of the separators in delims. As usual for find functions, if no matching index is found, string::npos is returned.

The inner loop iterates as long as the beginning of a word can be found:

```
while (begIdx != string::npos) {
 ...
}
```

The first statement of the inner loop searches for the end of the current word:

```
endIdx = line.find_first_of (delims, begIdx);
```

The find_first_of() function searches for the first occurrence of one of the characters passed as the first argument. In this case, an optional second argument is used that specifies where to start the search in the string. Thus, the first delimiter after the beginning of the word is searched. If no such character is found, the end-of-line is used:

```
if (endIdx == string::npos) {
 endIdx = line.length();
}
```

Here, length() is used, which does the same thing as size(). It returns the number of characters. In the next statement, all characters of the word are printed in reverse order:

```
for (int i=endIdx-1; i>=static_cast<int>(begIdx); --i) {
 cout << line[i];
}
```

Accessing a single character of the string is done with operator []. Note that this operator does not check whether the index of the string is valid. Thus, the programmer has to ensure that the index is valid, as was done here. A safer way to access a character is to use the at() member function. However, such a check costs runtime, so the check is not provided for the usual accessing of characters of a string.

Note that for operator [], the number of characters is a valid index, returning a character representing the end of the string. This end-of-string character is initialized by the default constructor of the character type ('\0' for class string):3

```
string s;
s[s.length()] // yields '\0'
```

3 Before C++11, for the nonconstant version of operator [], the current number of characters was an invalid index. Using it did result in undefined behavior.