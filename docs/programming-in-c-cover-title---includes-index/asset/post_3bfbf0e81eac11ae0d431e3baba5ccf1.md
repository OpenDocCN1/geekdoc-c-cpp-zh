
If integer type takes 2 bytes in the memory, 32767 is stored as follows:

| Sign Bit 16 MSB | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Now, 32768 is 32767+1. If 1 is added in the above representation:

| Sign Bit 16 MSB | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The value that comes in the memory is given in bold. The carry generated from Bit 15 has moved into Bit 16 (i.e. sign bit). Now, the sign bit becomes 1 (i.e. number becomes negative). If bit 1 is 1, the magnitude of number is stored in two's complement form. The magnitude of number, i.e.

| Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

is in two's complement form. To get the value of magnitude, take two's complement of two's complemented representation of the magnitude. The magnitude can be found as follows:

| | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Magnitude in two's complement form (Row 1) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| One's complement | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| Two's complement of value in row 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Decimal equivalent of the value obtained is 2^15 = 32768. The sign was negative, so the number becomes -32768. Hence, whenever the value of an integral data type exceeds the range, the value wraps around to the other side of the range.

## 10. If a value assigned to an integral variable exceeds the range, the assigned value wraps around to the other side of range. Why?

A value greater than the maximum value that the magnitude field can hold makes the sign bit 1, i.e. makes the number negative and it seems like that value has wrapped around to the other side of range; e.g. for character data type, 127 (the maximum value) can be stored as follows:

| Sign Bit 8 MSB | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

If the value is further increased by 1, it becomes as follows:

| Sign Bit 8 MSB | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The sign bit turns out to be 1. Hence, the number is negative and the magnitude is in two's complement form. To get the value of magnitude, take two's complement of 0000000. It comes out to be 1000000. This is equivalent to 128 and because the sign bit was 1, the value becomes -128 (seems as the value has wrapped around to the other side of the range).

## 11. What are l-value and r-value?

> Backward Reference: Refer Section 1.10 for a description on l-value and r-value.

## 12. Are nested multi-line comments by default allowed in C? If no, how can nested comments be allowed?

No, by default nested multi-line comments `/*` are not allowed in C. Multi-line comments do not nest, i.e. we cannot have a multi-line comment within another multi-line comment. This happens because after finding `/*`, which marks the beginning of the multi-line comment, the contents of comments are examined only to find the characters `*/`, which terminates the comment. In the following example:

```
/** comment starts here
/* nested comment starts here
......this terminator gets associated with marker of the first line*/
......this line will not become comment*/
```

In the first line `/*` is encountered and the multi-line comment starts. Now only `*/` will be searched. It appears in line 3. This occurrence of `*/` gets associated with `/*` of the first line, and the comment is assumed to be finished but some part of the outer comment still persists and this leads to an error.

So in the above example, the portion that gets commented out is given in bold:

```
/** comment starts here
/* nested comment starts here
......this terminator gets associated with marker of the first line*/
......this line will not become comment*/
```

Nested comments can be allowed by making changes in IDE settings or by using pragma directive. Use #pragma option -b to allow nested multi-line comments.

> Comment is a feature provided by almost all the programming languages. It is used to increase the readability of the program.

> Forward Reference: Pragma directive (Chapter 8).

## 13. How are real floating-type numbers treated in C? Real floating-type numbers in C, by default, are treated as that of type double (i.e. using double precision), so that there should be lesser loss in precision. The following piece of code on execution (using Turbo C 3.0):

```
#include<stdio.h>
main()
{
printf("%d",sizeof(7.0));
}
```

prints 8 instead of 4. This is because 7.0 is treated as double (double precision) and not as float (single precision). To make it float, write it as 7.0f.

## 14. The following piece of code is written to get a value from the user: main() {

```
int number;
scanf("Enter a number %d",&number);
printf("The number entered is %d",number);
}
```

Irrespective of the number that I enter, I get a garbage value. Why? This problem is because the string present inside scanf function. The scanf function cannot print a string on the screen. Therefore, Enter a number will not be printed. In addition, the entered input should exactly match the format string present inside the scanf function. Therefore, if a number say 10 is entered, it does not match with the format string and the output will be garbage. However, if Enter a number 10 is given in the input, the string in input exactly matches the format string. The number then take the value 10, and the output will be The number entered is 10.

> > The format specifiers in a format string are generic terms and get matched with any value of the corresponding type. For example, %d gets matched with 10, 20, -23 or any other integer value.

## 15. I have written the following piece of code keeping in mind the fact that the format string of scanf function should only consist of format specifiers. Still, I get a garbage value. Why? main() {

```
int number;
printf("Enter a number");
scanf("%d",&number);
printf("The number entered is %d",number);
}
```

The given piece of code gives a garbage value due to the erroneous use of scanf function. Since, the second argument to the scanf function is not an l-value of the variable number, it will not be able to place the entered value at the designated memory position. The rectified statement can be written as scanf("%d",&number).

## 16. main() { int a,b; printf("Enter two numbers");

```
scanf("%d %d",&a,&b);
printf("%d + %d = %d\n",a,b,a+b);
printf("%d / %d = %d\n",a,b,a/b);
printf("%d %% %d = %d\n",a,b,a%b);
}
```

The above piece of code on giving inputs 3 and 4 prints

- 3 + 4 = 7
- 3 / 4 = 0
- 3 % 4 = 3

The last line is not printed correctly. How can I rectify the problem?

This problem can be rectified by using character stuffing. Instead of writing
printf("%d %% %d = %d\n",a,b,a%b); use printf("%d %% %d = %d\n",a,b,a%b);

## 17. What will the output of the following code snippet be and why?

```
main()
{
char *p="Hello \n";
printf(p);
printf("Hello " "Readers..");
}
```

The output of the code snippet is as follows:
Hello
Hello Readers..

The printf function requires the first argument to be of char* type (i.e. a string); hence, printf(p) is perfectly valid and on execution prints Hello.
Adjacent string literals get concatenated. Hence, "Hello ""Readers.." will get concatenated to form "Hello Readers..". It will be printed by the next printf statement.

Forward Reference: Phase of translation during which the adjacent string literals are concatenated (Chapter 8).

## 18. What will the output of the following code snippet be and why?

```
main()
{
char *p="Hello \n";
printf(p"Readers..");
}
```

There is a compilation error in this code snippet. This error is due to the fact that only adjacent string literals are concatenated. p is a variable and is not a string literal. It will not concatenate with the string literal "Readers..". Hence the error.

## 19. What will the output of the following piece of code be?

```
main()
{
int a=10,b=5,c;
c=a**/b;
printf("%d",c);
}
```

The output of the code snippet will be 2. /** is a comment and will be neglected. Hence, the expression becomes c=a/b. Its output is 2.
