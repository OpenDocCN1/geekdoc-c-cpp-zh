The correct way to assign a string variable or a string literal to an array-based string is to use the library function strcpy(s1, p1). In statement 6, string p1 is copied into string s1 correctly and printed correctly in statement 7.

Statement 8 copies q1 into s1. String s1 and its length strlen(s1) are correctly printed in statement 9 (see output of the program). Please note that the length of s1 is declared to be 6. How can the program put 24 characters in 6 places? This is in fact a semantic error that the compiler does not check. The runtime system could handle the error by checking the sizes and lengths of the two arrays in strcpy and prevent a longer array to be string-copied into a shorter array. However, these kinds of checks will slow down the execution of the program, and the designers of C decided to leave the responsibility to the programmers! As a programmer, you should know the lengths of the two arrays. If you really do not, you can always use the strlen function to find the lengths; for example, you can use the following statement to replace statement 6:

```
if (sizeof(s1) >= strlen(p1)) strcpy(s1, p1); else printf("error\n");
```

We still have not answered the question of how to put 24 characters in 6 places. What has happened is that the 18 extra characters are appended to the 6 declared memory locations, as shown in Figure 2.11.

![](bbox=[0.105, 0.365, 0.835, 0.475])

Figure 2.11. A strcpy operation may illegally use more space than what is declared.

Before we perform the strcpy, s1 contains 5 characters and the size of s1 is 6, as specified in the declaration. After we have performed the strcpy, a 23-character string is copied to the memory location starting from address s1. Obviously, the string goes beyond the limit of the size of s1. That is why we can still print the string s1 with all characters, because the printf function starts from s1 and stops when the character '\0' is detected.

The problem is that the use of memory beyond the declared boundary is unknown to the compiler and the runtime system. Please note that in the output of print-statement 10, the size of s1 is still 6, even if a 23-character long string has been copied into s1. There are three possibilities:

+   (1) The locations are not allocated to any variable and you are lucky;
+   (2) The locations are allocated to other variables and you have overwritten the values of those variables;
+   (3) The locations are allocated to other variables and your values will be overwritten later.

In cases (2) and (3), your program may crash or, even worse, still behave normally but produce incorrect results that go undetected and cause much more damaging consequences. We explained in Chapter 1 that C/C++ use weak type checking. As you can see here, C/C++ are also weak in runtime checking, which leaves a huge responsibility entrusted to the programmers.

Now we continue to discuss the example. In statement 11, “temp = s1;” means to assign the address of s1 (or the address of the first element s1[0]) to a pointer variable temp. Note that we use &x to obtain the address of a simple variable x, and we simply use the array name s1 to obtain the address of an array s1