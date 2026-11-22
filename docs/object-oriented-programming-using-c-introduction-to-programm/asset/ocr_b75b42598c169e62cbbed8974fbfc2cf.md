> You can omit the spaces surrounding the insertion operator and your program will still work as expected. Including spaces makes programs easier to read.

> If you think like a computer (rather than a person), the direction of the brackets used with cout makes sense. In the statement `cout << "Hi there";` the phrase is being sent to the output device, so the insertion symbol points to and inserts characters into the cout object.

The object cout is contained in the header file iostream (in ANSI/ISO C++) or iostream.h (in Standard C++). The term iostream is short for Input Output STREAM. The preprocessor directive to #include one of the iostream files must appear at the top of any program that uses cout. Two complete programs that print "Hi there" are shown in Figure 1-10. If you type one of these programs into a C++ editor, compile it, and run it, the words "Hi there" will appear on the monitor.

> A phrase such as "Hi there" that is included within a string literal is called a string. You will learn more about strings in Chapter 5.

```
// Program that displays "Hi there" using an ANSI/ISO C++ compiler
#include<iostream>
using namespace std;
int main()
{
    cout << "Hi there";
    return 0;
}
// Program that displays "Hi there" using a Standard C++ compiler
#include<iostream.h>
int main()
{
    cout << "Hi there";
    return 0;
}
```

# Figure 1-10 Programs that use cout

> With some compilers, the screen output appears but is gone so quickly that you don't get a chance to read the output message. If this happens to you, include the line #include<conio.h> or #include<conio>... as the first line in your file, and include the line getch(); immediately after the statement cout << "Hi there";. This pauses the execution of your program and waits for a character to be input from the keyboard before the output screen closes.

You can see in Figure 1-10 that the programs are very similar. The only differences are in the extension in the included filename and the addition of the using namespace std; statement in the ANSI/ISO version. To avoid much duplication, the examples in the rest of this text will use the ANSI/ISO versions.

You could replace the cout statement in Figure 1-10 with two cout statements:

```
cout << "Hi ";
cout << "there";
```

Even though this replacement version of the program uses two cout statements, nothing indicates that any output should be placed on a new line. The character string "Hi " (notice