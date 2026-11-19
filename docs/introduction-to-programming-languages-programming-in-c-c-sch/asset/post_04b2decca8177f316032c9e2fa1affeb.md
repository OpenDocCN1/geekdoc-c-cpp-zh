
![](img/2d62ff58ee858b9744f03ead2bbceaf2_75_0.png)

## Figure 2.10. Memory allocation and initialization of six strings.

A number of string functions have been defined in the string package <string.h> and related library packages. A list of useful string and character manipulation functions is given in Table 2.3.

Having introduced the string functions, we can use the strlen(str) to replace the sizeof(str) in the previous example. In fact, sizeof(str) worked in that example because each character takes exactly one byte and sizeof(str) returns the number of bytes. The program would not work if we had used the wchar_t (two bytes per character) type instead. However, strlen(str) will work in both cases. Another difference, sizeof will include the byte used to store the null terminator '\0', while strlen does not.

Notice that some environment, such as Visual Studio, implemented a new set of string library functions with an extended name, such as strcpy_s(str1, str2) and strcp_s(str1, str2). These functions added security features to prevent code attacks at the instruction level, such as the return-oriented programming (ROP) attacks. An ROP attack combines code sequences in library functions to create malicious functions by changing the return address of function calls. This kind of attack does not need to inject malicious code into a system; instead, it modifies the return addresses on system stack.

So far, we have discussed the string as an array of characters. A string can also be defined by a pointer to a character or, more accurately, a pointer to the first character of a string. For example, the declaration

```
char *p = "hello", *q = "world", *s;
```

declares three pointer variables p, q, and s, each pointing to a character type variable. Pointer variables p and q are initialized to values that point to a string, while s is not initialized. Now the question is, what is the difference between the array-based strings and the pointer-based strings?

| Library | Function | Description | Example |
| :--- | :--- | :--- | :--- |
| stdlib.h | atoi(str) | Convert a numeric string into an integer | atoi("356") returns 356 as an integer |
| | itoa(i, str, base) | Convert an integer i to a string using the specified base and link the result to pointer str | itoa(356, str, 10) results in pointer str pointing to string "356". |
| stdio.h | getc(stdin) | Read a character from keyboard | ch = getc(stdin); |
| | gets(str) | Read a string from keyboard | gets(s); strcpy(str, s); |
| | putc(ch, stdout) | Print a character onto screen | ch = 'a'; putc(ch, stdout); |
| string.h | strcat(str1, str2) | Concatenate str2 to the end of str1 | strcat (str, "hello world"); |
| | strncat(str1, str2, n) | Concatenate the first n characters (substring) of str2 to the end of str1 | strncat (str, "hello world", 3); |
| | strcmp(str1, str2) | Return 0 if str1 == str2, Return <0 if str1 < str2, Return >0 if str1 > str2, | if (strcmp(s1, s2)) y = x+1; |
| | strncmp(str1, str2, n) | Same as strcmp, except only compare the first n characters | if (strncmp(s1, s2, 3)) y = x+1; |
| | stricmp(str1, str2) | Same as strcmp, except letter comparisons are case insensitive | if (stricmp(s1, s2)) y = x+1; |
| | strcpy(str1, str2) | Copy str2 into str1 | strcpy(str, "hello world"); |
| | strlen(str) | Return the length of str | L = strlen(str); |
| ctype.h | tolower(ch) | Return the lowercase equivalent | tolower('D') returns 'd' |
| | toupper(ch) | Return the uppercase equivalent | toupper('b') returns 'B' |

## Table 2.3. Useful library functions for string and character manipulation.

We can examine the following example to see in detail the differences and similarities between array-based strings and pointer-based strings.

```
#include <stdio.h>
#include <string.h>
void main (void) {
    char p1[] = "hello", q1[] = "this is an array-string", s1[6]; //1
    char *p2 = "Hi", *q2 = "this is a pointer-string", *s2=0; //2
    char *temp; //3
    // s1 = p1; // Array name cannot be a L-value //4
    // s1 = "hi"; // Array name cannot be a L-value //5
    strcpy(s1, p1); // We must use string-copy function //6
    printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //7
    strcpy(s1, q1); //8
    printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //9
}
```

```
printf("s1 = %s\t size-s1 = %d\n", s1, sizeof(s1)); //10
for (temp = s1; temp < s1+strlen(s1); temp++) //11
*temp += 1; //12
printf("s1 = %s\n", s1); //13
for (temp = &s1[0]; temp < &s1[0] + strlen(s1); temp++) //14
*temp -= 1; //15
printf("s1 = %s\n", s1); //16
// strcpy(s2, p2); //17
s2 = q2; //18
printf("s2 = %s\t len-s2 = %d\n", s2, strlen(s2)); //19
printf("s2 = %s\t size-s2 = %d\n", s2, sizeof(s2)); //20
for (temp = s2; temp < s2+strlen(s2); temp++) { //21
*temp += 1; //22
strcpy(s1, q2); //23
for (temp = s1; temp < s1+strlen(s1); temp++) //24
*temp += 1; //25
printf("s1 = %s\t len-s1 = %d\n", s1, strlen(s1)); //26
}
```

All incorrect statements are commented out so that the program can be compiled and executed. The output of the program is

| s1 = hello | len-s1 = 5 |
| --- | --- |
| s1 = this is an array-string | len-s1 = 23 |
| s1 = this is an array-string | size-s1 = 6 |
| s1 = uijt!jt!bo!bssbz.tusjoh | |
| s1 = this is an array-string | |
| s2 = this is a pointer-string | len-s2 = 24 |
| s2 = this is a pointer-string | size-s2 = 4 |
| s1 = uijt!jt!b!qpjojufs.tusjoh | len-s1 = 24 |

Now we explain each statement in the program.

Statement 1 declares three array-based strings p1, q1, and s1. Variables p1 and q1 are initialized to a string while s1 is not initialized.

Statement 2 declares three pointer variables p2, q2, and s2, each pointing to a character type variable. Variables p2 and q2 are initialized to values pointing to a string while s2 is not initialized.

Statement 3 declares a pointer variable “temp,” to be used as a temporary pointer variable.

Statement 4 tries to assign the string variable p1 to string variable s1. A compilation error occurs, because s1 is in fact an array name. We cannot assign anything to an array name. We can assign a value only to an element of an array (e.g., “s1[0] = ’a’;” is a valid assignment).

Statement 5 tries to assign a string literal (value) to s1. For the same reason stated above, the statement causes a compilation error.

The correct way to assign a string variable or a string literal to an array-based string is to use the library function strcpy(s1, p1). In statement 6, string p1 is copied into string s1 correctly and printed correctly in statement 7.

Statement 8 copies q1 into s1. String s1 and its length strlen(s1) are correctly printed in statement 9 (see output of the program). Please note that the length of s1 is declared to be 6. How can the program put 24 characters in 6 places? This is in fact a semantic error that the compiler does not check. The runtime system could handle the error by checking the sizes and lengths of the two arrays in strcpy and prevent a longer array to be string-copied into a shorter array. However, these kinds of checks will slow down the execution of the program, and the designers of C decided to leave the responsibility to the programmers! As a programmer, you should know the lengths of the two arrays. If you really do not, you can always use the strlen function to find the lengths; for example, you can use the following statement to replace statement 6:

```
if (sizeof(s1) >= strlen(p1)) strcpy(s1, p1); else printf("error\n");
```

We still have not answered the question of how to put 24 characters in 6 places. What has happened is that the 18 extra characters are appended to the 6 declared memory locations, as shown in Figure 2.11.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_78_0.png)

## Figure 2.11. A strcpy operation may illegally use more space than what is declared.

Before we perform the strcpy, s1 contains 5 characters and the size of s1 is 6, as specified in the declaration. After we have performed the strcpy, a 23-character string is copied to the memory location starting from address s1. Obviously, the string goes beyond the limit of the size of s1. That is why we can still print the string s1 with all characters, because the printf function starts from s1 and stops when the character '\0' is detected.

The problem is that the use of memory beyond the declared boundary is unknown to the compiler and the runtime system. Please note that in the output of print-statement 10, the size of s1 is still 6, even if a 23-character long string has been copied into s1. There are three possibilities:

- (1) The locations are not allocated to any variable and you are lucky;
- (2) The locations are allocated to other variables and you have overwritten the values of those variables;
- (3) The locations are allocated to other variables and your values will be overwritten later.

In cases (2) and (3), your program may crash or, even worse, still behave normally but produce incorrect results that go undetected and cause much more damaging consequences. We explained in Chapter 1 that C/C++ use weak type checking. As you can see here, C/C++ are also weak in runtime checking, which leaves a huge responsibility entrusted to the programmers.

Now we continue to discuss the example. In statement 11, “temp = s1;” means to assign the address of s1 (or the address of the first element s1[0]) to a pointer variable temp. Note that we use &x to obtain the address of a simple variable x, and we simply use the array name s1 to obtain the address of an array s1
