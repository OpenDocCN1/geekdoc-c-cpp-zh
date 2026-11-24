```
if theString.startswith(theSubString) :
    print(" The string starts with the substring.")
else :
    print(" The string does not start with the substring.")

if theString.endswith(theSubString) :
    print(" The string ends with the substring.")
else :
    print(" The string does not end with the substring.")

else :
    print("The string does not contain the substring.")
```

# Program Run

Enter a string: The itsy bitsy spider went up the water spout
Enter a substring: itsy
The string does contain the substring.
It contains 2 instance(s)
The first occurrence starts at position 4
The string does not start with the substring.
The string does not end with the substring.

![](bbox=[0.1, 0.45, 0.25, 0.53])

+   36. How do you determine the number of blank spaces contained in a string?
+   37. How do you test whether the first character of a string is an uppercase letter?
+   38. Consider the following statements
+   userStr = "A test question."
+   index = userStr.find('u')
+   What is the value of index?
+   39. Assuming variable userStr contains the string "Monty Python", what is printed after the following code is executed?
+   print(userStr.isalpha())
+   40. Suppose userStr contains a string. How do you test whether the string only contains lowercase letters?
+   41. How do you test whether a filename (given as a string) has the extension ".jpg" or ".jpeg"?

**Practice It** Now you can try these exercises at the end of the chapter: P3.17, P3.19.

# # 3.9 Application: Input Validation

An important application for the if statement is input validation. Whenever your program accepts user input, you need to make sure that the user-supplied values are valid before you use them in your computations.