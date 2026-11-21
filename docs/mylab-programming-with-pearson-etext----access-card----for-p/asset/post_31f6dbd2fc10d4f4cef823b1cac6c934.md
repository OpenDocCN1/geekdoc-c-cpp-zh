
execute. However, other compilers will insist that you include this line, so it is best to get in the habit of including it, even if your compiler is happy without it. This line is called a return statement and is considered to be an executable statement because it tells the computer to do something; specifically, it tells the computer to end the program. The number 0 has no intuitive significance to us yet, but must be there; its meaning will become clear as you learn more about C++. Note that even though the return statement says to end the program, you still must add a closing brace, }, at the end of the main part of your program.

## PITFALL Putting a Space Before the #include File Name

Be certain that you do not have any extra space between the < and the iostream file name (Display 1.9) or between the end of the file name and the closing >. The compiler #include directive is not very smart. It will search for a file name that starts or ends with a space! The file name will not be found, producing an error that is quite difficult to locate. You should make this error deliberately in a small program, then compile it. Save the message that your compiler produces so you know what the error message means the next time you get that error message.

![](img/5a11fc34633840a56950175c34ea4b9c_56_0.png)

## Compiling and Running a C++ Program

In the previous section you learned what would happen if you ran the C++ program shown in Display 1.8. But where is that program and how do you make it run? You run it?

You write a C++ program using a text editor in the same way that you write any other document—a term paper, a love letter, a shopping list, or whatever. The program is kept in a file just like any other document you prepare using a text editor. There are different text editors, and the details of how to use them will vary from one to another, so we cannot say too much more about your text editor. You should consult the documentation for your editor.

The way that you compile and run a C++ program also depends on the particular system you are using, so we will discuss these points in only a very general way. You need to learn how to give the commands to compile, link, and run a C++ program on your system. These commands can be found in the manuals for your system and by asking people who are already using C++ on your system. When you give the command to compile your program, this will produce a machine-language translation of your C++ program. This translated version is called the object code for your program. The object code must be linked (that is, combined) with the object code for routines (such as input and output routines) that are already written for you. It is likely that this linking will be done automatically, so you do not need to worry about linking. But on some systems, you may be required to make a separate call to the linker. Again, consult your manuals or a local expert. Finally, you give the command to run your program, how you give that command also depends on the system you are using, so check with the manuals or a local expert.

## PITFALL Compiling a C++11 Program

C++11 (formerly known as C++0x) is the most recent version of the standard of the C++ programming language. It was approved on August 12, 2011 by the International Organization for Standardization. A C++11 compiler is able to compile and run programs written for older versions of C++. However, the C++11 version includes new language features that are not compatible with older C++ compilers. This means that if you have an older C++ compiler then you may not be able to compile and run C++11 programs.

You may also need to specify whether or not to compile against the C++11 standard. For example, g++ 4.7 requires the compiler flag of -std=c++11 to be added to the command line; otherwise the compiler will assume that the C++ program is written to an older standard. The command line to compile a C++11 program named testing.cpp would look like:

```
g++ testing.cpp -std=c++11
```

Check the documentation with your compiler to determine if any special steps are needed to compile C++11 programs and to determine what C++11 language features are supported.

## PROGRAMMING TIP Getting Your Program to Run

Different compilers and different environments might require a slight variation in some details of how you set up a file for your C++ program. Obtain a copy of the program in Display 1.10. It is available for downloading over the Internet. (See the Preface for details.) Alternatively, very carefully type in the program yourself. Do not type in the line numbers. Compile the program. If you get an error message, check your typing, fix any typing mistakes, and recompile the file. Once the program compiles with no error messages, try running the program.

If you get the program to compile and run normally, you are all set. You do not need to do anything different from the examples shown in the book. If this program does not compile or does not run normally, then read on. In what follows we offer some hints for dealing with your C++ setup. Once you get this simple program to run normally, you will know what small changes to make to your C++ program files in order to get them to run on your system.

If your program seems to run, but you do not see the output line

```
Testing 1, 2, 3
```

then, in all likelihood, the program probably did give that output, but it disappeared before you could see it. Try adding the following to the end of your program, just before the line return 0; these lines should stop your program to allow you to read the output.

## DISPLAY 1.10 Testing Your C++ Setup

```
#include <iostream>
using namespace std;
int main()
{
    cout << "Testing 1, 2, 3\n";
    return 0;
}
```

> if you cannot compile and run this program, then see the programming tip entitled “Getting Your Program to Run”. It suggests some things to do to get your C++ programs to run on your particular computer setup.

## Sample Dialogue

```
Testing 1, 2, 3
```

```
char letter;
cout << "Enter a letter to end the program:\n";
cin >> letter;
```

The part in braces should then read as follows:

```
cout << "Testing 1, 2, 3\n";
char letter;
cout << "Enter a letter to end the program:\n";
cin >> letter;
return 0;
```

For now you need not understand these added lines, but they will be clear to you by the end of Chapter 2.

If the program does not compile or run at all, then try changing

```
#include <iostream>
```

by adding .h to the end of iostream, so it reads as follows:

```
#include <iostream.h>
```

If your program requires iostream.h instead of iostream, then you have an old C++ compiler and should obtain a more recent compiler.

If your program still does not compile and run normally, try deleting

```
using namespace std;
```

If your program still does not compile and run, then check the documentation for your version of C++ to see if any more “directives” are needed for “console” input/output.

If all this fails, consult your instructor if you are in a course. If you are not in a course or you are not using the course computer, check the documentation for your C++ compiler or check with a friend who has a similar computer setup. The necessary change is undoubtedly very small and, once you find out what it is, is very easy.

## SELF-TEST EXERCISES

- 16. If the following statement were used in a C++ program, what would it cause to be written on the screen?
  
  cout << "C++ is easy to understand.";

- 17. What is the meaning of \n as used in the following statement (which appears in Display 1.8)?
  
  cout << "Enter the number of peas in a pod:\n";

- 18. What is the meaning of the following statement (which appears in Display 1.8)?
  
  cin >> peas_per_pod;

- 19. What is the meaning of the following statement (which appears in Display 1.8)?
  
  total_peas = number_of_pods * peas_per_pod;

- 20. What is the meaning of this directive?
  
  #include <iostream>

- 21. What, if anything, is wrong with the following #include directives?
  
  a. #include <iostream >
  b. #include < iostream>
  c. #include <iostream>

## 1.4 TESTING AND DEBUGGING

> “And if you take one from three hundred and sixty-five, what remains?”
> “Three hundred and sixty-four, of course.”
> Humpty Dumpty looked doubtful. “I’d rather see that done on paper,” he said.
> LEWIS CARROLL, Through the Looking-Glass

A mistake in a program is usually called a bug, and the process of eliminating bugs is called debugging. There is colorful history of how this term came into use. It occurred in the early days of computers, when computer hardware was
