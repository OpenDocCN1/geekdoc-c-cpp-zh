and many nice programming features. It’s important to understand that an IDE and a compiler are two separate computer programs. The first simply provides the programmer with a nice environment for programming while the other does the physical work of translation to the computer’s native language. The translation can be done without the nice user-interface of an IDE, and one can have an IDE without the capability of translating their code to the machine’s native language.

To simplify things, most downloadable IDEs give the user simple directions to download the compiler in addition to the IDE, or just make the user press one button to download both. As long as the user properly downloads both the IDE and the compiler, most IDEs provide a single button that invokes the compiler to translate their program into a file the computer can understand.

We typically create files with extensions. For example, to signify that a document uses the 2007 Word format, we add the extension .docx to its name. We designate C programs with the .c extension. The compiler “translates” a .c file into a .exe file, which is also known as an executable file. Executable files are the ones the computer can directly run, because they are written in the computer’s native language.

Thus, a highly simplified version of the development process involves creating a new .c file in an IDE, saving it, compiling it, and then running the executable file the compiler creates. If there are syntax errors in your program, meaning that you did not follow the rules of the C language, then the compiler will alert you to where these errors are, roughly. You must fix these errors before the compiler will create a corresponding executable file. Unlike English, where we still understand grammatically incorrect sentences, the compiler simply cannot translate a file that does not follow all the syntax rules for the C language.

# First C Program

Most introductory C books start with a program that simply prints out, “Hello World!” Let’s look at an ever so slightly modified version of that program:

```
// Arup Guha
// 11/22/2010
// My Very First C Program!

#include <stdio.h>

int main() {
    printf("I love C programming!!!
");
    return 0;
}
```