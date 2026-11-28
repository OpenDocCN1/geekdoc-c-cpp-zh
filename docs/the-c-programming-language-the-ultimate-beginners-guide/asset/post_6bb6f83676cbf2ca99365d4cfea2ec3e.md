
## Chapter 5: Character I/O Functions in C

Programs are both known for input and output. Output goes to the standard output device, which is usually the screen or terminal window. Input comes from the standard input device, which is normally the keyboard. In this chapter, we'll explore input and output concepts in C. These involve character I/O, which is the reading of single characters, as well as the output of a single character. We'll also touch upon the concept of stream input and output.

The two most common C language character I/O functions are getchar() and putchar(). Getchar() fetches the standard input. Putchar() sends a character to standard output. Both of these functions require the inclusion of the stdio.h header file for their prototypes and such.

Although they are character functions, they work with integer values. Yes, that's weird, but so are many things in the C language. In fact, you may find yourself frequently using char variables with these functions. When you do, the compiler may gently warn you about the mistake. Finally, these functions are stream oriented, which is something we'll discuss in the later chapters.

Take a look at the code below:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int c;
6
7      printf("Type a letter: ");
8      c = getchar();
9      printf("You typed '%c'\n", c);
10
11     return(0);
12 }
13
```

Integer variable c is declared at line 5. It is used with the getchar() function at line eight, storing a single character from the input stream. In this example, that would be a character typed at the keyboard. The character is displayed at line nine. The int variable c is used, but the character placeholder %c is specified. This ensures that the character is displayed, not its code value. Build and run the code.

Note that the prompt in the output keeps the cursor at the same line, and we've added a space to make it more readable. Type a letter, such as a big letter 'Z', and press the Enter key. As you can see in the output, it will immediately specify the letter that you typed.

Now, modify the code so that the putchar() function outputs the character you typed. To do that, you need to split the printf function in two, like so:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int c;
6
7      printf("Type a letter: ");
8      c = getchar();
9      printf("You typed ");
10     putchar(c);
11     putchar('\'');
12     printf(".\n");
13
14     return(0);
15 }
16
```

Edit it to where it says, “You typed” and notice how we kept that single quote after that string. Close the string in parenthesis and end the statement with a semi-colon. Then add putchar() on line ten, and then display the rest of the string by using printf. The argument c is no longer needed. Instead, it appears in line ten with the putchar() function where it is output directly. Save, build and run the source code file.

The solution provides for the putchar() function to generate output. But it also makes the code longer and less readable. That is actually okay in C, and you’ll discover that the output is unchanged. Save, build and run the code.

You can also use the putchar() function with immediate values. At this point in the code, the statement at line 11 really just outputs three characters: the single quote, period, and the new line. We could change line 11 to read:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int c;
6
7      printf("Type a letter: ");
8      c = getchar();
9      printf("You typed ");
10     putchar(c);
11     putchar('\'');
12     printf(".\n");
13
14     return(0);
15 }
16
```

At line 11, type a single quote, a backslash, a single quote, and then another single quote. That looks odd, but you have to escape the single quote character. Otherwise, the compiler becomes confused. A second `putchar()` function would display the period. The final `putchar()` function would display the escape sequence, which is specified in the original `printf` function as a new line.

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int c;
6
7      printf("Type a letter: ");
8      c = getchar();
9      printf("You typed ");
10     putchar(c);
11     putchar('\'');
12     putchar('.');
13     putchar('\n');
14
15     return(0);
16 }
17
```

We have three `putchar()` functions instead of a single `printf` function that displays a three character string. Save the changes, build and run. As you will see, the output is the same. Now take a look at the code below:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int a, b;
6
7      printf("Type two letters: ");
8      a = getchar();
9      b = getchar();
10     printf("You typed ");
11     putchar(a);
12     printf(" and ");
13     putchar(b);
14     printf("\n");
15
16     return(0);
17 }
```

Here, two *getchar()* functions fetch two characters. These characters are then displayed using a series of *printf* and *putchar()* functions. Build and run the code. Type any two letters that you like. The two characters you type are stored in variables *a* and *b*, and they are displayed.

Note that the *getchar()* functions do not pause and wait for input. They simply look for all input coming from the standard input device like a stream of characters flowing out of a hose. To demonstrate this phenomenon, run the previous code again. But this time, just type the letter ‘z’ and press the Enter key.

The weird output that you will see is the code displaying the new-line character, which was stored in variable *b*. Run the code again. But this time, type several letters and then press the Enter key. For the sake of an example, let’s say you typed the letters *a, b, c, d, and e* respectively.

The entire stream of characters—a through e—that you will see on your screen are fed into the program via the standard input. The *getchar()* function reads only the first two. But our input persisted until we pressed the Enter key. The stream input could also be demonstrated by examining the code below:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int a, b, c;
6
7      printf("Type three letters: ");
8      a = getchar();
9      putchar(a);
10     b = getchar();
11     putchar(b);
12     c = getchar();
13     putchar(c);
14
15     return(0);
16 }
17
```

Here, it looks like one character is fetched by *getchar()* and then immediately gets displayed by *putchar()*. That’s logical because C programs run top down, and they do. That’s exactly what happens in this program, but it’s not what you see when the code runs. Build and run the code. Type a, b, c, or any other three letters and press the Enter key.

The output happens all at once because of the stream. The characters you typed are actually sent to output as you type them, which is how the code runs. However, stream output is buffered. That means that the computer waits until the buffer is full or flushed before sending out the characters. In this case, the buffer is flushed once the program is finished. We'll explore stream input and output further in the later chapters. But for now, remember that the standard C I/O library functions are stream oriented.

### The String

A character is a single letter or symbol. Put two characters together and you have a string. But strings are funky things in the C programming language. They are not a variable type, just a clutch or array of characters all marching together in a line.

In this section, we'll introduce you to the string. You'll see how strings are created in C—how they can be filled by using string input functions. You'll also meet the scanf() function, which is used to pull in all sorts of input. Take a look at the code below:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      char password[] = "spatula";
6
7      printf("The password is \"%s\"\n", password);
8
9      return(0);
10 }
11
```

Line 5 probably looks a little odd to you. It is a variable declaration. A char variable named password is created, then the string "spatula" is assigned to the password variable. This is known as an immediate assignment, which is possible with other variables as well. When declaring a string, immediate assignments are an absolute necessity.

By the way, line 5 of the code is an array declaration, which is a topic for a later chapter. The square brackets indicate that more than one char variable is present. How many? The compiler figures that out based on the size of the string. Otherwise, the value would appear between the brackets.

In line 7, a printf function displays the string's value. The %s placeholder is used—it is difficult to see because of the escaped double quotes and the new line. Build and run this code. The output properly shows the contents of the string. Change the word "spatula" in your editor to the words, "fuzzy wuzzy".
