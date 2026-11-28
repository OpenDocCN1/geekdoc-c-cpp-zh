
## Keywords

The keywords are the language part of the C language. They accomplish very basic tasks. The good news is that, unlike English which has tens of thousands of words, there are only 44 words in the C language. In practice, you may only use about half of these keywords.

| _Alignas | break | float | signed |
| :--- | :--- | :--- | :--- |
| _Alignof | case | for | sizeof |
| _Atomic | char | goto | static |
| _Bool | const | if | struct |
| _Complex | continue | inline | switch |
| _Generic | default | int | typedef |
| _Imaginary | do | long | union |
| _Noreturn | double | register | unsigned |
| _Static_assert | else | restrict | void |
| _Thread_local | enum | return | volatile |
| auto | extern | short | while |

## Functions

The real workhorses of the C language are functions. What the keywords do is really basic. To do more in C, you rely upon a function. The functions are held in libraries. The linker’s job is to combine the library with your program’s object code; knitting the two together to make a program.

To use a function in a program, you must incorporate a header file, which defines the function. You will see how that’s done in the later chapters.

## Operators

Operators are symbols used to manipulate data in the program. These include the traditional math operators, as well as a host of other special symbols.

- Mathematical: + - * / % ++ --
- Comparison: == != > <
- Assignment: = += -= *= /=
- Logical: && || !
- Bitwise: & | ^ << >>
- Unary: + - ~ ! *

## Values and Variables

Values and variables are similar. Values include characters and numeric values. The numeric values are divided between integers or whole numbers, and floating-point values which contain a decimal part or fraction. All of them can be very, very large values, or very, very small values.

A variable, on the other hand, is a container for a value. Its contents can change or vary, which is why they are called variables. The values that go into the variables are the same types of values you use directly in a program.

## Structure

Every piece of the C programming language must be utilized in a particular order or manner. This is what's called as the C programming language structure. To assist in controlling the program flow, the C programming language makes use of preprocessor directives. The first function that is run in every C language program is the main function. The main function is a major requirement in every C language program. Without it, the program will not compile, much less run.

Curly braces/brackets are utilized to enclose the contents of the function. What amounts to sentences in the C programming language are what we call "Statements". Statements include but are not limited to C language functions, keywords, logical comparisons, math, and so on.

Finally, we have the "comments." Comments are notes for other programmers, or yourself, who will be looking at the source code. Comments serve as general information or reminders and are not compiled as part of the source code by the compiler. Now since you now have a little background, let us put it to use by completing the dummy C language program that we wrote previously.

Return to the dummy.c program's source code in the IDE's editor. The main function is defined as an integer function. That means it returns an integer value to the operating system. Therefore, some editing is necessary. In your editor, type the C language keyword "int" before the word "main" and ensure that a space separates both like so:

```
1   int main() {}
2
```

Next, clean up the curly brackets, which most veteran programmers prefer to put each on a line by itself.

```
1  int main()
2  {
3  }
```

Now, let’s add a statement to the main function. Note how the editor automatically indents the line. That’s the traditional way C code is formatted. Next, type the word “return” and a number. Go ahead and pick any number, although it must be an integer. In our example, we’ll type the number 3.

```
1  int main()
2  {
3     return(3);
4  }
5
```

You can type the number in parenthesis, as what we’ve done in the example shown above, or you can just specify the value. If so, you need to put a space between return and the value like so:

```
1  int main()
2  {
3     return 3;
4  }
5
```

Don’t forget to type a semi-colon to end the statement. Save the file and then click Build. As long as your code looks like the example shown above, no errors or warnings will appear. Go ahead and click Run.

On the Mac or Linux, you may see no output other than the build log, and it says the program terminated with status zero. On the PC, the terminal window shows you the return value as 3, which is the integer value specified in the return statement.

To add output to the dummy program, you need to use an output function. C language keywords don’t output anything. They are just basic vocabulary, words like return and int. As an example of an output function, you can use *puts*, which sends text to the standard output device. In this case, it is the terminal window.

Program code in the C language is read top-down because the return statement ends the main function. Add the *puts* function at line 3 of our dummy program by inserting a new line into the editor.

In the *puts* function’s parenthesis, you place a string of text, which consists of characters snuggled between double quotes. Go ahead and type any string of text that you want.

```
1  int main()
2  {
3  	puts("I am the King of the C programming world");
4  	return 3;
5  }
6
```

Again, don’t forget to put a semi-colon at the end of the puts function’s line. Save the source code and then click Build. At this point, you may or may not see a warning. Even if you don’t, you need to know that the puts function requires a definition before it can be used. Otherwise, the compiler becomes confused.

The definition is held in the standard I/O header file. You must include that header file in your source code by using the include preprocessor directive. To do that, first you must insert a line at the top of the source code. Then, type “#,” the word “include”, a left angled bracket, the word “stdio.h,” and a right angled bracket. Put another line for readability. Your code should now look like the one below:

```
1	#include <stdio.h>
2
3	int main()
4	{
5		puts("I am the King of the C Programming world");
6		return 3;
7	}
8
```

This preprocessor directive includes the definition for the puts function. Save the file, but this time, click the Build and Run button near the top right of the editor, which is two steps in one. If you type everything correctly, there will be no warnings or errors. On the output terminal window, you’ll see the string that you specified for the puts function and the return value 3.

## Chapter 3: The Old I/O

The best way to get started on your programming journey is to write some simple programs that are easy to understand and change. To handle that task, it helps to know the basics of input and output, or I/O.

In this chapter, we introduce you to the concept of I/O, and how that plays into programming. You will get to explore some basic I/O functions, and use one of those functions to create tiny programs that output interesting text.

A program has to do something. That something involves taking input and generating output. This is how a typical C program works: it’s a machine that does something to input, and then generates output.

![](img/3153fa5c6ce1fa309a29f2dd5b218dde_18_0.png)

If the program does not do anything, then it is basically plumbing; what comes in, goes out. The C library offers a host of output functions. Of the lot, these three are the most popular. They are:

- printf()
- putchar()
- puts()

### Puts Function

Each function is designed to send one or more characters to the standard output device, which is the screen or terminal window. The puts function puts, or sends a string of text to standard output. “Puts” is put string, and a string is a collection of characters enclosed in double quotes. This function is defined in the stdio.h header file, which is included at line one of your dummy program.
