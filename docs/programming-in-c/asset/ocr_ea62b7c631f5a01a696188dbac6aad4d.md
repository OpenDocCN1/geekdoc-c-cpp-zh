```
scanf("%c", &alpha);
printf("\n the character typed by you is:- %c\n", alpha);
}
```

The program is simple to understand.

A variable alpha is declared to be of type char. The message directs the user to enter a character. The scanf() function uses the format specifier %c since we have to scan a character type variable. The (ampersand) &alpha indicates the address where the scanned character is to be stored.

There are two points to be noted here. We have to specify the format as %c and after entering the character, we have to hit the Return key. The interaction with the computer while executing the program was captured and given below:

```
Enter a character
S
The character typed by you is:- S
```

# UNFORMATTED INPUT / OUTPUT

There is another way of getting a character, by using unformatted input / output.

```
Key in Example E4x8.
/*Example E4x8*/
/*input and output of character through getchar() and puchar()*/
#include<stdio.h>
int main()
{
 char alpha;
 printf("Enter a character\n");
 alpha = getchar();
 putchar(alpha);
}
```

getchar is a library function that returns the character read from the standard input device. There is no format specifier associated with it. After entering the character the Return key has to be hit as in the case of scanf(). We have to assign the getchar function to a character variable as given in Example E4x8.

Similarly, putchar(alpha) writes the value of alpha onto the screen. There is no format or conversion character needed for using both getchar() and putchar(). The use of arguments is clear from the putchar(alpha) statement. We are invoking putchar() with an argument alpha, i.e., the putchar function is executed with the argument alpha. This will become clear when functions are discussed later in the book. The input and output of program execution follows:

```
Enter a character
w
w
```

We have avoided the complicated format specifier specification for reading or writing characters but we still have to hit the Return key.

Can we avoid hitting the Return key?