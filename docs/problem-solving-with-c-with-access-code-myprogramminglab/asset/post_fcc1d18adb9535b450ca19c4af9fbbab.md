
the text contained in the quotes to be written to the screen. The \n at the end of the quoted string tells the computer to start a new line after writing out the text. Similarly, the next line of the program also begins with cout, and that program line causes the following line of text to be written to the screen:

Enter the number of pods:

The next program line starts with the word cin, so it is an input statement. Let's look at that line:

```
cin >> number_of_pods;
```

This line may be read, 'get number_of_pods from cin' or simply 'input number_of_pods'.

If you think of the word cin as standing for the keyboard (the input device), then the arrows say that input should be sent from the keyboard to the variable number_of_pods. Look again at the sample dialogue. The next line shown has a 10 written in bold. We use bold to indicate something typed in at the keyboard. If you type in the number 10, then the 10 appears on the screen. If you then press the Return key (which is also sometimes called the Enter key), that makes the 10 available to the program. The statement which begins with cin tells the computer to send that input value of 10 to the variable number_of_pods. From that point on, number_of_pods has the value 10; when we see number_of_pods later in the program, we can think of it as standing for the number 10.

Consider the next two program lines:

```
cout << "Enter the number of peas in a pod:\n";
cin >> peas_per_pod;
```

These lines are similar to the previous two lines. The first sends a message to the screen asking for a number. When you type in a number at the keyboard and press the Return key, that number becomes the value of the variable peas_per_pod. In the sample dialogue, we assume that you type in the number 9. After you type in 9 and press the Return key, the value of the variable peas_per_pod becomes 9.

The next nonblank program line, shown below, does all the computation that is done in this simple program:

```
total_peas = number_of_pods * peas_per_pod;
```

The asterisk symbol, *, is used for multiplication in C++. So this statement says to multiply number_of_pods and peas_per_pod. In this case, 10 is multiplied by 9 to give a result of 90. The equal sign says that the variable total_peas should be made equal to this result of 90. This is a special use of the equal sign; its meaning here is different than in other mathematical contexts. It gives the variable on the left-hand side a (possibly new) value; in this case it makes 90 the value of total_peas.

The rest of the program is basically more of the same sort of output. Consider the next three nonblank lines:

```
cout << "If you have ";
cout << number_of_pods;
cout << " pea pods\n";
```

These are just three more output statements that work basically the same as the previous statements that begin with cout. The only thing that is new is the second of these three statements, which says to output the variable number_of_pods. When a variable is output, it is the value of the variable that is output. So this statement causes a 10 to be output. (Remember that in this sample run of the program, the variable number_of_pods was set to 10 by the user who ran the program.) Thus, the output produced by these three lines is:

If you have 10 pea pods

Notice that the output is all on one line. A new line is not begun until the special instruction \n is sent to output.

The rest of the program contains nothing new, and if you understand what we have discussed so far, you should be able to understand the rest of the program.

### PITFALL: Using the Wrong Slash in \n

When you use a \n in a cout statement be sure that you use the backslash, which is written \. If you make a mistake and use / rather than \n, the compiler will not give you an error message. Your program will run, but the output will look peculiar.

### PROGRAMMING TIP: Input and Output Syntax

If you think of cin as a name for the keyboard or input device and of cout as a name for the screen or the output device, then it is easy to remember the direction of the arrows >> and <<. They point in the direction that data moves. For example, consider the statement:

```
cin >> number_of_pods;
```

In the above statement, data moves from the keyboard to the variable number_of_pods, and so the arrow points from cin to the variable.

On the other hand, consider the output statement:

```
cout << number_of_pods;
```

In this statement the data moves from the variable number_of_pods to the screen, so the arrow points from the variable number_of_pods to cout.

## Layout of a Simple C++ Program

The general form of a simple C++ program is shown in Display 1.9. As far as the compiler is concerned, the line breaks and spacing need not be as shown there and in our examples. The compiler will accept any reasonable pattern of line breaks and indentation. In fact, the compiler will even accept most unreasonable patterns of line breaks and indentation. However, a program should always be laid out so that it is easy to read. Placing the opening brace, {, on a line by itself and also placing the closing brace, }, on a line by itself will make these punctuations easy to find. Indenting each statement and placing each statement on a separate line makes it easy to see what the program instructions are. Later on, some of our statements will be too long to fit on one line and then we will use a slight variant of this pattern for indenting and line breaks. You should follow the pattern set by the examples in this book, or follow the pattern specified by your instructor if you are in a class.

In Display 1.8, the variable declarations are on the line that begins with the word int. As we will see in the next chapter, you need not place all your variable declarations at the beginning of your program, but that is a good default location for them. Unless you have a reason to place them somewhere else, place them at the start of your program as shown in Display 1.9 and in the sample program in Display 1.8. The statements are the instructions that are followed by the computer. In Display 1.8, the statements are the lines that begin with cout or cin and the one line that begins with total_peas followed by an equal sign. Statements are often called executable statements. We will use the terms statement and executable statement interchangeably. Notice that each of the statements we have seen ends with a semicolon. The semicolon in statements is used in more or less the same way that the period is used in English sentences; it marks the end of a statement.

## DISPLAY 1.9 Layout of a Simple C++ Program

```cpp
#include <iostream>

using namespace std;

int main()
{
   Variable_Declarations

   Statement_1
   Statement_2
   ...
   Statement_Last

   return 0;
}
```

For now you can view the first few lines as a funny way to say “this is the beginning of the program.” But we can explain them in a bit more detail. The first line

```
#include <iostream>
```

is called an include directive. It tells the compiler where to find information about certain items that are used in your program. In this case iostream is the name of a library that contains the definitions of the routines that handle input from the keyboard and output to the screen; iostream is a file that contains some basic information about this library. The linker program that we discussed earlier in this chapter combines the object code for the library iostream and the object code for the program you write. For the library iostream this will probably happen automatically on your system. You will eventually use other libraries as well, and when you use them, they will have to be named in directives at the start of your program. For other libraries, you may need to do more than just place an include directive in your program, but in order to use any library in your program, you will always need to at least place an include directive for that library in your program. Directives always begin with the symbol #. Some compilers require that directives have no spaces around the #, so it is always safest to place the # at the very start of the line and not include any space between the # and the word include.

The following line further explains the include directive that we just explained:

```
using namespace std;
```

This line says that the names defined in iostream are to be interpreted in the “standard way” (std is an abbreviation of standard). We will have more to say about this line a bit later in this book.

The third and fourth nonblank lines, shown next, simply say that the main part of the program starts here:

```
int main()
{
```

The correct term is main function, rather than main part, but the reason for that subtlety will not concern us until Chapter 4. The braces { and } mark the beginning and end of the main part of the program. They need not be on a line by themselves, but that is the way to make them easy to find and we will therefore always place each of them on a line by itself.

The next-to-last line

```
return 0;
```

says to “end the program when you get to here.” This line need not be the last thing in the program, but in a very simple program it makes no sense to place it anywhere else. Some compilers will allow you to omit this line and will figure out that the program ends when there are no more statements to
