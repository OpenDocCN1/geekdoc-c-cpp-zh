14. What value does the find method return to indicate that the search string does not appear?

15. What are the arguments to the substr method? What happens if you omit the second argument?

16. What is the significance of the optional second argument to the find method?

17. What is the effect of each of the following calls to the <string> library:

```
string s = "ABCDE"
string t = "";
```

+   a. s.length()
+   b. t.length()
+   c. s[2]
+   d. s + t
+   e. t += 'a'
+   f. s.replace(0, 2, "Z")
+   g. s.substr(0, 3)
+   h. s.substr(4)
+   i. s.substr(3, 9)
+   j. s.substr(3, 3)

18. What is the pattern for iterating through each character in a string?

19. How does this pattern change if you want to iterate through the characters in reverse order, starting with the last character and ending with the first?

20. What is the pattern for growing a string through concatenation?

21. What is the result of each of the following calls to the <cctype> library:

+   a. isdigit(7)
+   b. isdigit('7')
+   c. isalnum('7')
+   d. toupper(7)
+   e. toupper('A')
+   f. tolower('A')

22. Why does C++ support both a string class and a more primitive string type?

23. How can you convert a primitive string value to a C++ string? How can you specify a conversion in the opposite direction?

# Exercises

1. Implement the function endsWith(str, suffix), which returns true if str ends with suffix. Like its startsWith counterpart, the endsWith function should allow the second argument to be either a string or a character.