Compilers like Turbo C and Visual Studio provide function called **getch( )** to achieve this. Its prototype is present in the file **conio.h**. This function reads a single character from keyboard. But it does not use any buffer, so the entered character is immediately returned without waiting for the enter key. In Linux-based systems the same effect can be obtained by doing some terminal settings using **stty** command.

# gets( ) and puts( )

**gets( )** receives a string from the keyboard. It is terminated when an Enter key is hit. Thus, spaces and tabs are perfectly acceptable as part of the input string. More exactly, **gets( )** function gets a newline (\n) terminated string of characters from the keyboard and replaces the **\n** with a **\0**. The **puts( )** function works exactly opposite to **gets( )** function. It outputs a string to the screen.

Here is a program which illustrates the usage of these functions.

```
# include <stdio.h>
int main( )
{
    char footballer[ 40 ] ;
    puts ( "Enter name" ) ;
    gets ( footballer ) ; /* sends base address of array */
    puts ( "Happy footballing!" ) ;
    puts ( footballer ) ;
    return 0 ;
}
```

Following is the sample output:

```
Enter name
Lionel Messi
Happy footballing!
Lionel Messi
```

Why did we use two **puts( )** functions to print “Happy footballing!” and “Lionel Messi”? Because, unlike **printf( )**, **puts( )** can output only one string at a time. If we attempt to print two strings using **puts( )**, only the first one gets printed. Similarly, unlike **scanf( )**, **gets( )** can be used to read only one string at a time.

A word of caution! While using **gets( )** if the length of the input string is bigger than the size of the string passed to **gets( )** then we may end up