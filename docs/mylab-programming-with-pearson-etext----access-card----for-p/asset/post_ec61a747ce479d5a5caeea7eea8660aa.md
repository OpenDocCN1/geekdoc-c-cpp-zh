
## SELF-TEST EXERCISES

- 12. An algorithm is approximately the same thing as a recipe, but some kinds of steps that would be allowed in a recipe are not allowed in an algorithm. Which steps in the following recipe would be allowed in an algorithm? Place 2 teaspoons of sugar in mixing bowl. Add 1 egg to mixing bowl. Add 1 cup of milk to mixing bowl. Add 1 ounce of rum, if you are not driving. Add vanilla extract to taste. Beat until smooth. Pour into a pretty glass. Sprinkle with nutmeg.

- 13. What is the first step you should take when creating a program?

- 14. The program design process can be divided into two main phases. What are they?

- 15. Explain why the problem-solving phase should not be slighted.

## 1.3 INTRODUCTION TO C++

> Language is the only instrument of science . . .
> SAMUEL JOHNSON (1709–1784)

In this section we introduce you to the C++ programming language, which is the programming language used in this book.

### Origins of the C++ Language

The first thing that people notice about the C++ language is its unusual name. Is there a C programming language, you might ask? Is there a C+ or a C- language? Are there programming languages named A and B? The answer to most of these questions is no. But the general thrust of the questions is on the mark. There is a B programming language; it was not derived from a language called A, but from a language called BCPL. The C language was derived from the B language, and C++ was derived from the C language. Why are there two pluses in the name C++? As you will see in the next chapter, ++ is an operation in the C and C++ languages, so using ++ produces a nice pun. The languages BCPL and B do not concern us. They are earlier versions of the C programming language. We will start our description of the C++ programming language with a description of the C language. The C programming language was developed by Dennis Ritchie of AT&T Bell Laboratories in the 1970s. It was first used for writing and maintaining the UNIX operating system. (Up until that time UNIX systems programs were written either in assembly language or in B, a language developed by Ken Thompson, who is the originator of UNIX. C is a general-purpose language that can be used for writing any sort of program, but its success and popularity are closely tied to the UNIX operating system. If you wanted to maintain your UNIX system, you needed to use C. C and UNIX fit together so well that soon not just systems programs, but almost all commercial programs that ran under UNIX were written in the C language. C became so popular that versions of the language were written for other popular operating systems; its use is not limited to computers that use UNIX. However, despite its popularity, C is not without its shortcomings.

The C language is peculiar because it is a high-level language with many of the features of a low-level language. C is somewhere in between the two extremes of a very high level language and a low-level language, and therein lies both its strengths and its weaknesses. Like (low-level) assembly language, C language programs can directly manipulate the computer's memory. On the other hand, C has many features of a high-level language, which makes it easier to read and write than assembly language. This makes C an excellent choice for writing systems programs, but for other programs (and in some sense even for systems programs), C is not as easy to understand as other languages; also, it does not have as many automatic checks as some other high-level languages.

To overcome these and other shortcomings of C, Bjarne Stroustrup of AT&T Bell Laboratories developed C++ in the early 1980s. Stroustrup designed C++ to be a better C. Most of C is a subset of C++, and so most C programs are also C++ programs. (The reverse is not true; many C++ programs are definitely not C programs.) Unlike C, C++ has facilities to do object-oriented programming, which is a very powerful programming technique described earlier in this chapter. The C++ language continues to evolve. Major new features were added in 2011. This version is referred to as C++11. Minor features are expected in 2014 and major features again in 2017.

### A Sample C++ Program

Display 1.8 contains a simple C++ program and the screen display that might be generated when a user runs and interacts with this program. The person who runs a program is called the user. The output when the program is run is shown in the Sample Dialogue. The text typed in by the user is shown in color to distinguish it from the text output by the program. On the actual screen both texts would look alike. The source code for the program is shown in lines 1–22. The line numbers are shown only for reference. You would not type in the line numbers when entering the program. Keywords with a predefined meaning in C++ are shown in color. These keywords are discussed in Chapter 2. The person who writes the program is called the programmer. Do not confuse the roles of the user and the programmer. The user and the programmer might or might not be the same person. For example, if you write and then run a program, you are both the programmer and the user. With professionally produced programs, the programmer (or programmers) and the user are usually different persons.

### DISPLAY 1.8 A Sample C++ Program

```
1  #include <iostream>
2  using namespace std;
3
4  int main()
5  {
6     int number_of_pods, peas_per_pod, total_peas;
7     cout << "Press return after entering a number.\n";
8     cout << "Enter the number of pods:\n";
9     cin >> number_of_pods;
10    cout << "Enter the number of peas in a pod:\n";
11    cin >> peas_per_pod;
12    total_peas = number_of_pods * peas_per_pod;
13    cout << "If you have ";
14    cout << number_of_pods;
15    cout << " pea pods\n";
16    cout << "and ";
17    cout << peas_per_pod;
18    cout << " peas in each pod, then\n";
19    cout << "you have ";
20    cout << total_peas;
21    cout << " peas in all the pods.\n";
22    return 0;
23  }
```

### Sample Dialogue

Press return after entering a number.
Enter the number of pods:
10
Enter the number of peas in a pod:
9
If you have 10 pea pods
and 9 peas in each pod, then
you have 90 peas in all the pods.

In the next chapter we will explain in detail all the C++ features you need to write programs like the one in Display 1.8, but to give you a feel for how a C++ program works, we will now provide a brief description of how this particular program works. If some of the details are a bit unclear, do not worry. In this section we just want to give you a feel for what a C++ program is. The beginning and end of our sample program contain some details that need not concern us yet. The program begins with the following lines:

```
#include <iostream>
using namespace std;
int main()
{
```

For now we will consider these lines to be a rather complicated way of saying "The program starts here."

The program ends with the following two lines:

```
return 0;
}
```

For a simple program, these two lines simply mean "The program ends here."

The lines in between these beginning and ending lines are the heart of the program. We will briefly describe these lines, starting with the following line:

```
int number_of_pods, peas_per_pod, total_peas;
```

This line is called a variable declaration. This variable declaration tells the computer that number_of_pods, peas_per_pod, and total_peas will be used as names for three variables. Variables will be explained more precisely in the next chapter, but it is easy to understand how they are used in this program. In this program the variables are used to name numbers. The word that starts this line, int, is an abbreviation for the word integer and it tells the computer that the numbers named by these variables will be integers. An integer is a whole number, like 1, 2, -1, -7, 0, 205, -103, and so forth.

The remaining lines are all instructions that tell the computer to do something. These instructions are called statements or executable statements. In this program each statements fits on exactly one line. That need not be true, but for very simple programs, statements are usually listed one per line.

Most of the statements begin with either the word cin or cout. These statements are input statements and output statements. The word cin, which is pronounced "see-in," is used for input. The statements that begin with cin tell the computer what to do when information is entered from the keyboard. The word cout, which is pronounced "see-out," is used for output, that is, for sending information from the program to the terminal screen. The letter c is there because the language is C++. The arrows, written << or >>, tell you the direction that data is moving. The arrows << and >>, are called "insert" and "extract," or "put to" and "get from," respectively. For example, consider the line:

```
cout << "Press return after entering a number.\n";
```

This line may be read, "put 'Press ...number.\n' to cout" or simply "output "Press ...number.\n'". If you think of the word cout as a name for the screen (the output device), then the arrows tell the computer to send the string in quotes to the screen. As shown in the sample dialogue, this causes
