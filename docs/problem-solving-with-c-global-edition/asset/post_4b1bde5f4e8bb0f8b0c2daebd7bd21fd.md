
```cpp
#include <iostream>
using namespace std;
int main()
{
```

For now we will consider these lines to be a rather complicated way of saying “The program starts here.”

The program ends with the following two lines:

```cpp
} return 0;
```

For a simple program, these two lines simply mean “The program ends here.”

The lines in between these beginning and ending lines are the heart of the program. We will briefly describe these lines, starting with the following line:

```cpp
int number_of_pods, peas_per_pod, total_peas;
```

This line is called a variable declaration. This variable declaration tells the computer that number_of_pods, peas_per_pod, and total_peas will be used as names for three variables. Variables will be explained more precisely in the next chapter, but it is easy to understand how they are used in this program. In this program the variables are used to name numbers. The word that starts this line, int, is an abbreviation for the word integer and it tells the computer that the numbers named by these variables will be integers. An integer is a whole number, like 1, 2, -1, -7, 0, 205, -103, and so forth.

The remaining lines are all instructions that tell the computer to do something. These instructions are called statements or executable statements. In this program each statement fits on exactly one line. That need not be true, but for very simple programs, statements are usually listed one per line.

Most of the statements begin with either the word cin or cout. These statements are input statements and output statements. The word cin, which is pronounced “see-in,” is used for input. The statements that begin with cin tell the computer what to do when information is entered from the keyboard. The word cout, which is pronounced “see-out,” is used for output, that is, for sending information from the program to the terminal screen. The letter c is there because the language is C++. The arrows, written << or >>, tell you the direction that data is moving. The arrows, << and >>, are called “insert” and “extract,” or “put to” and “get from,” respectively. For example, consider the line:

```cpp
cout << "Press return after entering a number.\n";
```

This line may be read, ‘put “Press ... number.\n” to cout’ or simply ‘output “Press ... number.\n”. If you think of the word cout as a name for the screen (the output device), then the arrows tell the computer to send the string in quotes to the screen. As shown in the sample dialogue, this causes the text contained in the quotes to be written to the screen. The \n at the end of the quoted string tells the computer to start a new line after writing out the text. Similarly, the next line of the program also begins with cout, and that program line causes the following line of text to be written to the screen:

```
Enter the number of pods:
```

The next program line starts with the word cin, so it is an input statement. Let's look at that line:

```cpp
cin >> number_of_pods;
```

This line may be read, 'get number_of_pods from cin' or simply 'input number_of_pods'.

If you think of the word cin as standing for the keyboard (the input device), then the arrows say that input should be sent from the keyboard to the variable number_of_pods. Look again at the sample dialogue. The next line shown has a 10 written in bold. We use bold to indicate something typed at the keyboard. If you type in the number 10, then the 10 appears on the screen. If you then press the Return key (which is also sometimes called the Enter key), that makes the 10 available to the program. The statement which begins with cin tells the computer to send that input value of 10 to the variable number_of_pods. From that point on, number_of_pods has the value 10; when we see number_of_pods later in the program, we can think of it as standing for the number 10.

Consider the next two program lines:

```cpp
cout << "Enter the number of peas in a pod:\n";
cin >> peas_per_pod;
```

These lines are similar to the previous two lines. The first sends a message to the screen asking for a number. When you type in a number at the keyboard and press the Return key, that number becomes the value of the variable peas_per_pod. In the sample dialogue, we assume that you type in the number 9. After you type in 9 and press the Return key, the value of the variable peas_per_pod becomes 9.

The next nonblank program line, shown below, does all the computation that is done in this simple program:

```cpp
total_peas = number_of_pods * peas_per_pod;
```

The asterisk symbol, *, is used for multiplication in C++. So this statement says to multiply number_of_pods and peas_per_pod. In this case, 10 is multiplied by 9 to give a result of 90. The equal sign says that the variable total_peas should be made equal to this result of 90. This is a special use of the equal sign; its meaning here is different than in other mathematical contexts. It gives the variable on the left-hand side a (possibly new) value; in this case it makes 90 the value of total_peas.

The rest of the program is basically more of the same sort of output.

Consider the next three nonblank lines:

```cpp
cout << "If you have ";
cout << number_of_pods;
cout << " pea pods\n";
```

These are just three more output statements that work basically the same as the previous ones that begin with cout. The only thing that is new is the second of these three statements, which says to output the variable number_of_pods. When a variable is output, it is the value of the variable that is output. So this statement causes a 10 to be output. (Remember that in this sample run of the program, the variable number_of_pods was set to 10 by the user who ran the program.) Thus, the output produced by these three lines is:

If you have 10 pea pods

Notice that the output is all on one line. A new line is not begun until the special instruction \n is sent as output.

The rest of the program contains nothing new, and if you understand what we have discussed so far, you should be able to understand the rest of the program.

## PITFALL Using the Wrong Slash in \n

When you use a \n in a cout statement be sure that you use the backslash, which is written `\`. If you make a mistake and use / rather than `\`, the compiler will not give you an error message. Your program will run, but the output will look peculiar.

## PROGRAMMING TIP Input and Output Syntax

If you think of cin as a name for the keyboard or input device and think of cout as a name for the screen or the output device, then it is easy to remember the direction of the arrows >> and <<. They point in the direction that data moves. For example, consider the statement:

```cpp
cin >> number_of_pods;
```

In the above statement, data moves from the keyboard to the variable number_of_pods, and so the arrow points from cin to the variable.

On the other hand, consider the output statement:

```cpp
cout << number_of_pods;
```

In this statement data moves from the variable number_of_pods to the screen, so the arrow points from the variable number_of_pods to cout.

## Layout of a Simple C++ Program

The general form of a simple C++ program is shown in Display 1.9. As far as the compiler is concerned, the line breaks and spacing need not be as shown there and in our examples. The compiler will accept any reasonable pattern of line breaks and indentation. In fact, the compiler will even accept most unreasonable patterns of line breaks and indentation. However, a program should always be laid out so that it is easy to read. Placing the opening brace, {, on a line by itself and also placing the closing brace, }, on a line by itself will make these punctuations easy to find. Indenting each statement and placing each statement on a separate line makes it easy to see what the program instructions are. Later on, some of our statements will be too long to fit on one line and then we will use a slight variant of this pattern for indenting and line breaks. You should follow the pattern set by the examples in this book, or follow the pattern specified by your instructor if you are in a class.

In Display 1.8, the variable declarations are on the line that begins with the word int. As we will see in the next chapter, you need not place all your variable declarations at the beginning of your program, but that is a good default location for them. Unless you have a reason to place them somewhere else, place them at the start of your program as shown in Display 1.9 and in the sample program in Display 1.8. The statements are the instructions that are followed by the computer. In Display 1.8, the statements are the lines that begin with cout or cin and the one line that begins with total_peas followed by an equal sign. Statements are often called executable statements. We will use the terms statement and executable statement interchangeably. Notice that each of the statements we have seen ends with a semicolon. The semicolon in statements is used in more or less the same way that the period is used in English sentences; it marks the end of a statement.

DISPLAY 1.9 Layout of a Simple C++ Program

| Line | Code |
|------|------|
| 1 | #include <iostream> |
| 2 | using namespace std; |
| 3 | |
| 4 | int main() |
| 5 | { |
| 6 | Variable_Declarations |
| 7 | |
| 8 | Statement_1 |
| 9 | Statement_2 |
| 10 | ... |
| 11 | Statement_Last |
| 12 | |
| 13 | return 0; |
| 14 | } |
