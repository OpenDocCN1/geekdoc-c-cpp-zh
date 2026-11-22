
## Program 9.1 To Illustrate String I/O Using cin and cout

```cpp
#include <iostream.h>

int main(void)
{
 char s1[10], s2[20];

 cout << "Enter a string into s1\n";
 cin >> s1;
 cout << "s1 = " << s1 << "\n";
 cout << "Enter a string into s2\n";
 cin >> s2;
 cout << "s2 = " << s2 << "\n";

 return 0;
}
```

### Input-Output:

Enter a string into s1
Bangalore
s1 = Bangalore
Enter a string into s2
Mysore City
s2 = Mysore

The getchar() and putchar() functions: getchar() is basically a macro used to read a character from standard input, keyboard. The syntax of its usage is as follows: [macros will be discussed in detail later]

```cpp
c = getchar();
```

where c is a variable of char type. As a result of this, a character typed at the keyboard is assigned to the variable c.

This can be used iteratively to accept a line of text.

putchar() is the counterpart of getchar(). It is used to display a character on the standard output device, usually the screen. The syntax of using putchar() is as follows:

```cpp
putchar(c);
```

where c represents variable of type char or a character constant. It displays the character stored in c on the screen.

putchar() can be used iteratively to display a line of text.

Since both getchar() and putchar() are defined in the header file stdio.h, the header file has to be included as part of the program which uses them.

## Program 9.2 To Accept a Line of Text and Display It Using getchar() and putchar()

```cpp
#include <iostream.h>
#include <stdio.h>
int main(void)
{
   char text[80], c;
   int i;

   cout << "Enter a line of text \n";
   i = 0;
   c = getchar();
   while( c != '\n')
   {
      text[i] = c;
      c = getchar();
      i++;
   }
   text[i] = '\0'; // The line of text is now available in text
   // Displaying the line of text using putchar()
   cout << " The line of text entered is \n";
   for( i = 0; text[i] != '\0'; i++)
      putchar(text[i]);

   return 0;
}
```

### Input-Output:

Enter a line of text
Bangalore is the IT capital of India.

The line of text entered is
Bangalore is the IT capital of India.

The gets() and puts() functions: The purpose of gets() is to accept a string up to a new line character into a string variable. It automatically appends the null character '\0' to the end of the string. Prototype of gets() is as follows:

```cpp
char* gets(char*);
```

The function accepts a pointer to char type and returns a pointer to char type.

### EXAMPLE

```cpp
char str[40];
```

```cpp
gets(str);
```

Enables us to accept a string up to a new line character into str. If the string given is "I am going", the entire string gets accepted by str.

The purpose of puts() is to display a string contained in a string variable. It also adds the new-line character '\n' to the string automatically, as a result of which the cursor is moved down by one line after the string is displayed.
The prototype of puts() is as follows:

```cpp
int puts(char*);
```

### EXAMPLE

```cpp
char str[20];
```

If str has the string "I am going", puts(str) would display the entire string "I am going" and moves the cursor to the beginning of the next line. Since both the functions are declared in the header file stdio.h, the header file has to be included as part of the program.

## Program 9.3 To Accept a Line of Text Using gets() and Display It Using puts()

```cpp
#include <iostream.h>
#include <stdio.h>
int main(void)
{
    char str[40];
    cout << "Enter a line of text \n";
    gets(str);
    cout << "The line of text entered is \n";
    puts(str);
    return 0;
}
```

### Input-Output:

Enter a line of text
Mumbai is the Commercial Capital of India.
The line of text entered is
Mumbai is the Commercial Capital of India.

The sprintf() and sscanf() functions: The syntax of the sprintf() is similar to that of the printf() except the presence of buffer address as its first parameter and it is as follows:

```cpp
void sprintf(char *s, char *fmt, arguments);
```

The argument s is the buffer address, fmt represents the control string. The function writes the values of the arguments into the memory area identified by s.

The syntax of the sscanf() is similar to that of the scanf() except the presence of buffer address as its first parameter and it is as follows:

```cpp
void sscanf(char *s, char *fmt, arguments);
```

The argument s is the buffer address, fmt represents the control string. The function reads the values in s into the arguments.

## Program 9.4 To Illustrate sscanf() and sprintf() Functions

```cpp
#include <iostream.h>
#include <stdio.h>
int main(void)
{
 char str[100];
 int a;
 float f;
 char s[10];
 sprintf(str, "%d %f %s", 12, 23.4, "Mysore");
 cout << str;
 sscanf(str, "%d %f %s", &a, &f, s);
 cout << "a = " << a << " f = " << f << " s = " << s << "\n";
 return 0;
}
```

### Input-Output:

12 23.400000 Mysore
a = 12 f = 23.4 s = Mysore

## 9.3 Initialization of Arrays of char Type

The syntax of initializing a string variable has two variations:

### Variation 1:

```cpp
char str1[5] = { 'a', 's', 'd', 'f', '\0' };
```

Here, str1 is declared to be a string variable with size five. It can accommodate maximum five characters. The initializer-list consists of comma separated character constants. Note that the null character '\0' is explicitly listed. This is required in this variation.

### Variation 2:

```cpp
char str2[5] = { "asdf" };
```

Here, str2 is also declared to be a string variable of size five. It can accommodate maximum five characters including null character. The initializer-list consists of a string constant. In this variation, null character '\0' will be automatically appended to the end of string by the compiler.

In either of these variations, the size of the character array can be skipped, in which case, the size, the no. of characters in the initializer-list would be automatically supplied by the compiler.

### EXAMPLE

```cpp
char s1[] = { "abcd" };
```

The size of s1 would be five, four characters plus one for the null character '\0'.

```cpp
char s2[] = { 'a', 'b', 'c', '\0' };
```

The size of s2 would be four, three characters plus one for null character '\0'.

The strings being initialized can have white spaces ( blank spaces, new line character and tab space character etc).

```cpp
char s[20] = { "Programming with strings \n" };
```

Note the presence of the blank spaces and a new line character as part of the string.

## Program 9.5 To Illustrate Strings Initialization

```cpp
#include <iostream.h>

int main(void)
{
   char s1[10] = { "welcome" };
   char s2[10] = { 'a', 'd', 'f', 'f', 'g', '\0' };
   char s3[] = { "Welcome" };
   char s4[] = {"Programming with strings \n"};

   cout << "s1 = " << s1 << "\n";
   cout << "s2 = " << s2 << "\n";
   cout << "s3 = " << s3 << "\n";
   cout << "s4 = " << s4 << "\n";

   return 0;
}
```

### Input-Output:

s1 = welcome
s2 = adffg
s3 = Welcome
s4 = Programming with strings

## 9.4 Arithmetic and Relational Operations on Characters

Character variables and character constants can be included as part of arithmetic and relational expressions. When included, the ASCII values of the characters participate during their evaluation. For example, consider the arithmetic expression 5 + 'a'. This is certainly valid in C++. The value of the expression would be 5 + 97 = 104 where 97 is the ASCII value of 'a'.

Now, consider the arithmetic expression 'b' - 'a'. The value of this expression turns out to be 1. Since ASCII value of 'b' is 98 and that of 'a' is 97.

Similarly, consider the relational expression 'a' > 50. The expression evaluates to true since the ASCII value of 'a' is 97 and > 50 is certainly true. Consider another relational expression 'a' > 'z'. This expression evaluates to false since the ASCII value of 'z' is 122.

We know that a string is nothing but an array of char type. Similar to arrays of numeric type (int, float), individual characters of a string can be accessed by using the array name and the appropriate subscript values. The characters can be subjected to arithmetic and relational operations.

## Program 9.6 To Encrypt and Decrypt a String

```cpp
#include <iostream.h>

int main(void)
{
   char name[20];
   int i;
```
