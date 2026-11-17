
## Syntax 1.2 Output Statement

![](img/a735f9b626e35f219906b2e4385b73b7_40_0.png)

- Enclose text strings in quotation marks.

The statement `cout << "Hello";` displays the string Hello. A string is a sequence of characters. You must enclose the contents of a string inside quotation marks so that the compiler knows you literally mean the text "Hello" and not a function with the same name.

- Use + to add two numbers and * to multiply two numbers.

You can send more than one item to cout. Use a `<` before each one of them. For example,

```
cout << "The answer is " << 6 * 7;
```

- Send endl to cout to start a line of displayed output.

displays The answer is 42 (in C++, the * denotes multiplication).

The endl symbol denotes an end of line marker. When this marker is sent to cout, the cursor is moved to the first column in the next screen row. If you don't use an end of line marker, then the next displayed item will simply follow the current string on the same line. In this program we only printed one item, but in general we will want to print multiple items, and it is a good habit to end all lines of output with an end of line marker.

- End each statement with a semicolon.

Finally, note that each statement in C++ ends in a semicolon, just as every English sentence ends in a period.

![](img/a735f9b626e35f219906b2e4385b73b7_40_1.png)

12. How do you modify the hello.cpp program to greet you instead?

13. What is wrong with this program?

```
#include <iostream>
using namespace std;
int main()
{
    cout << "Goodbye, World!" << endl;
    return 0;
}
```

14. What does the following sequence of statements print?

```
cout << "Hello";
cout << "World";
```

15. What does the following statement print?

```
cout << 2 * 2 << 2;
```

16. What does the following statement print?

```
cout << "Hello" << endl << "World";
```

Practice It Now you can try these exercises at the end of the chapter: R1.7, P1.1, P1.2.

## Omitting Semicolons

In C++ every statement must end in a semicolon. Forgetting to type a semicolon is a common error. It confuses the compiler because the compiler uses the semicolon to find where one statement ends and the next one starts. The compiler does not use line ends or closing braces to recognize the ends of statements. For example, the compiler considers

```
cout << "Hello, World!" << endl
return 0;
```

a single statement, as if you had written

```
cout << "Hello, World!" << endl return 0;
```

and then it doesn't understand that statement, because it does not expect the word return in the middle of an output command. The remedy is simple. Just scan every statement for a terminating semicolon, just as you would check that every English sentence ends in a period.

## Escape Sequences

How can you display a string containing quotation marks, such as
Hello, "World"

You can't use

```
cout << "Hello, "World"";
```

As soon as the compiler reads "Hello, ", it thinks the string is finished, and then it gets all confused about World. Compilers have a one-track mind, and if a simple analysis of the input doesn't make sense to them, they just refuse to go on, and they report an error. In contrast, a human would probably realize that the second and third quotation marks were supposed to be part of the string.

Well, how do we then display quotation marks on the screen? The designers of C++ provided an escape hatch. Mark each quotation mark with a backslash character (\), like this:

```
cout << "Hello, \"World\"";
```

The sequence "\"" denotes a literal quote, not the end of a string. Such a sequence is called an escape sequence.

There are a few other escape sequences. If you actually want to show a backslash on the display, you use the escape sequence \\. The statement

```
cout << "Hello\\World";
```

prints
Hello\World

Finally, the escape sequence \n denotes a newline character that starts a new line on the screen. The command `cout << "Hello, World!\n";` has exactly the same effect as `cout << "Hello, World!" << endl;`

## 1.6 Errors

Programming languages follow very strict conventions. When you talk to another person, and you scramble or omit a word or two, your conversation partner will usually still understand what you have to say. But when you make an error in a C++ program, the compiler will not try to guess what you meant. (This is actually a good thing. If the compiler were to guess wrongly, the resulting program would do the wrong thing—quite possibly with disastrous effects.) In this section, you will learn how to cope with errors in your program.

![](img/a735f9b626e35f219906b2e4385b73b7_42_0.png)

Programmers spend a fair amount of time fixing compile-time and run-time errors.

A compile-time error is a violation of the programming language rules that is detected by the compiler.

Experiment a little with the hello.cpp program. What happens if you make a typing error such as

```
cout << "Hello, World!" << endl;
cout << "Hello, World!" << endl;
cout << "Hello, World!" << endl;
```

In the first case, the compiler will complain that it has no clue what you mean by cot. The exact wording of the error message is dependent on the compiler, but it might be something like "Undefined symbol cot". This is a compile-time error or syntax error. Something is wrong according to the language rules, and the compiler finds it. When the compiler finds one or more errors, it will not translate the program to machine code, and as a consequence there is no program to run. You must fix the error and compile again. It is common to go through several rounds of fixing compile-time errors before compilation succeeds for the first time.

If the compiler finds an error, it will not simply stop and give up. It will try to report as many errors as it can find, so you can fix them all at once. Sometimes, however, one error throws it off track. This is likely to happen with the error in the second line. Since the programmer forgot the closing quote, the compiler will keep looking for the end of the string. In such cases, it is common for the compiler to emit bogus error reports for neighboring lines. You should fix only those error messages that make sense to you and then recompile.

A run-time error causes a program to take an action that the programmer did not intend.

The error in the third line is of a different kind. The program will compile and run, but its output will be wrong. It will print

Hello, World!

This is a run-time error. The program is syntactically correct and does something, but it doesn't do what it is supposed to do. The compiler cannot find the error, and it must be flushed out when the program runs, by testing it and carefully looking at its output. Because run-time errors are caused by logical flaws in the program, they are often called logic errors. Some kinds of run-time errors are so severe that they generate an exception: a signal from the processor that aborts the program with an error message. For example, if your program includes the statement cout << 1 / 0; your program may terminate with a “divide by zero” exception.

The programmer is responsible for inspecting and testing a program and to guard against run-time errors.

During program development, errors are unavoidable. Once a program is longer than a few lines, it requires superhuman concentration to enter it correctly without slipping up once. You will find yourself omitting semicolons or quotes more often than you would like, but the compiler will track down these problems for you.

Run-time errors are more troublesome. The compiler will not find them—in fact, the compiler will cheerfully translate any program as long as its syntax is correct—but the resulting program will do something wrong. It is the responsibility of the program author to test the program and find any run-time errors. Program testing is an important topic that you will encounter many times in this book.

![](img/a735f9b626e35f219906b2e4385b73b7_43_0.png)

- 17. Suppose you omit the ( ) characters after main from the hello.cpp program. Will you get a compile-time error or a run-time error?

- 18. When you used your computer, you may have experienced a program that “crashed” (quit spontaneously) or “hung” (failed to respond to your input). Is that behavior a compile-time error or a run-time error?

- 19. Why can’t you test a program for run-time errors when it has compiler errors?

Practice It Now you can try these exercises at the end of the chapter: R1.10, R1.11.

## Common Error 1.2

### Misspelling Words

![](img/a735f9b626e35f219906b2e4385b73b7_43_1.png)

If you accidentally misspell a word, strange things may happen, and it may not always be completely obvious from the error messages what went wrong. Here is a good example of how simple spelling errors can cause trouble:

```
#include <iostream>
using namespace std;
int Main()
{
    cout << "Hello, World!" << endl;
    return 0;
}
```

This code defines a function called Main. The compiler will not consider this to be the same as the main function, because main starts with an uppercase letter and the C++ language is case-sensitive. Upper- and lowercase letters are considered to be completely different from each other, and to the compiler Main is no better match for main than Train. The compiler will compile your Main function, but when the linker is ready to build the executable file, it will complain about the missing main function and refuse to link the program. Of course, the message “missing main function” should give you a clue where to look for the error.

If you get an error message that seems to indicate that the compiler is on the wrong track, it is a good idea to check for spelling and capitalization. In C++, most names use only lowercase letters. If you misspell the name of a symbol (for example out instead of cout), the compiler will complain about an “undefined symbol”. This error message is usually a good clue that you made a spelling error.
