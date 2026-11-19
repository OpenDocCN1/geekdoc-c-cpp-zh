
![](img/2d62ff58ee858b9744f03ead2bbceaf2_441_0.png)

Figure B.6. Adding a source file into the project.

Step 2. As shown in Figure B.7, choose C++ File template. When you enter the program name, make sure you enter an extension .c if you want to write a C program. By default, it creates a C++ program.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_441_1.png)

Figure B.7. Adding a C file by changing the extension to .c.

Step 3. Click Add. An empty C program file is created. You can start to write your program in the file, as shown in Figure B.8.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_442_0.png)

Figure B.8. Typing your C program in the new file.

### Option 2: Open an existing C/CPP program

Assume that you have created a program called MyFirstCProgram.c or MyFirstCPPProgram1.cpp and now you can add your program into the project following these steps:

Step 1. In your Solution Explorer, right click the folder "Source Files," choose Add → Existing Item..., instead of Add → New Item.

Step 2: Browse to the location where you have saved your .c or .cpp file and open the file.

Using Visual Studio, you can easily implement GUI (graphic user interface) in C++ and in C#: When you create a new C++ (or C#) project, instead of selecting an empty project, you can select "Windows Forms Application" as the project type. Then, the GUI tools and library will be included in your project stack. You can use the provided tools and library functions, such as buttons (for mouse click inputs), textboxes (for text inputs), and labels (for outputs), to implement different kinds of GUI. See Chapter 6 for more details.

## B.3.2 Debugging your C/C++ programs in Visual Studio

Visual Studio has the most powerful debugging capacity. As shown in Figure B.9, you can simply click the left edge of the program panel to add a break point. You can choose Debug → Start Debugging to start running the program. The program will stop at the first break point. You can click "Continue" to the next break point. You can also click the single-step execution to move the next statement. There are three single-step execution methods:

- **Step into**: The execution will enter into the function if the current statement is a function call;
- **Step over**: The execution will move to the next statement, no matter the current statement is a simple statement or a function call;
- **Step out**: If you enter a function, and you want the execution to exit the function and return to the next statement after the function call.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_443_0.png)

Figure B.9. Debugging your C program.

## B.4 Programming environments supporting Scheme programming

In this section, we first introduce how can you start to write simple Scheme programs, and then explain how you use the DrRacket programming environment to run your Scheme programs.

### B.4.1 Getting started with DrRacket

A simple Scheme program is extremely simple. Most mathematical expressions in prefix notations are simple Scheme programs. For example,

```
(+ 1 2)
```

is a simple Scheme program that can be executed. To print “hello world,” all we need to write is:

```
(print "hello world")
```

In the rest of the section, we will introduce DrRacket, a free Scheme programming environment for educational purposes. DrRacket can be downloaded from http://racket-lang.org/download/

After you have downloaded and installed DrRacket, you can follow the following steps to set up and then use the programming environment to run your Scheme programs. We are referring to DrRacket version R5RS:

- 1. Start the program DrRacket. As shown in Figure B.10, a window with two sections will be opened. In the upper section window, you can enter your program, and in the lower section, evaluation results and possible error message will be displayed.

- 2. To have the full functionality, you need to choose the right language. In this text, we used R5RS (professional edition). You can also use the “Advanced Student” version. However, some features are not supported in the student version, such as the pair data structure and its operations.

By default, the system is set to the “Beginning Student” version that works only for basic functions.

- 3. Enter your program in the upper window. For example,

```
(print "hello world")
(newline)      ; start a newline for next print
(print (+ (* 3 8) 10))
(- 20 5)
```

- 4 Click on “Check Syntax” to check the possible syntax errors. Click on “Run” to execute your program. The single step execution option is only available when you choose the “Beginning Student” version. Click on “Stop” to abort the execution.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_444_0.png)

Figure B.10. DrRacket programming environment and language selection.

### B.4.2 Download DrRacket programming environment

DrRacket home page:

```
http://racket-lang.org/
```

DrRacket download page:

```
http://racket-lang.org/download/
```

## B.5 Programming environments supporting Prolog programming

In this section, we will explain how to use the GNU Prolog environment under the Unix operating system to edit, compile, and execute Prolog programs. A short introduction to Unix and basic Unix commands is given in Appendix B.1.

### B.5.1 Getting started with the GNU Prolog environment

After you have logged onto a Unix server with GNU Prolog installed, you can create a new directory using the command:

```
mkdir Prologfiles
```

Then you can put all your Prolog files and programs in this directory. You may create subdirectories in this directory.

Enter the directory by using the Change Directory command:

```
cd Prologfiles
```

To write a GNU Prolog program, you can either use a Unix editor, for example, pico or vi (pico is more convenient) or upload (e.g., using an FTP client software) a pre-edited file into the directory Prologfiles. The name of a Prolog program should have an extension .pl.

To compile a Prolog program, say myprologprog.pl, type the command

```
host> gplc myprologprog.pl
```

at the operating system prompt host>, where gplc is the GNU Prolog compiler.

The compiler will generate the machine code program, sometimes called executable, stored under the name myprologprog.

Then you can start GNU Prolog by typing gprolog at the operating system prompt host>

```
host> gprolog
```

Before you write a program of your own, you can execute the Prolog built-in functions in the GNU Prolog environment

```
| ?- write(hello). % hello is a constant
| ?- write(Hello). % Hello is a variable. Its address will be displayed'
| ?- write('hello world'). % a string is printed
| ?- read(Y), write('The variable entered is '), write(Y), nl.
% nl prints a newline. Type a period and an enter at the end of the input
| ?- X is 2+2.
| ?- Y is 5*8.
| ?- Y is 2*+10.
| ?- 2*2 =:= 2+2. % returns yes.
| ?- =:=(2*2, 2+2). % returns yes.
```

```
| ?- ==('Apple', 'Orange'). % returns no.
| ?- 'Apple' == 'Apple'. % returns yes.
| ?- length([a, b, x, y, 2, 45, z], L).
| ?- append([a, b, c, d], [4, 6, 8], LL).
| ?- append(X, Y, [a,b,c]). Then, type ";" to obtain all possible answers.
| ?- X is [1 | [2 | [3 | []]]], write(X). Explain the output.
```

If you have written your own Prolog program, you can execute the executable created by the gplc compiler. For example, you can type

```
|?- [myprologprog].
```

to execute your program, where, |?- is the GNU Prolog prompt. Then you can enter a goal (question) to search the database of myprologprog.

To exit from the GNU Prolog system, type the end-of-file character at the Prolog prompt ^d, that is,

```
|?- ^d
```

You can turn on and turn off the debugging tool (trace) by executing the goals, respectively:

```
|?- trace. // turn on trace tool
|?- notrace. // turn off trace tool
```

When dealing with big sources, it is not very practical to trace every single step of the execution. You can define a set of spy-points on interesting predicates, and you will be prompted when the debugger reaches one of these predicates. Spy-points can be added using spy/1.

You can set a set of spy-points using spy(PredSpec) sets, which set a spy-point on all the predicates given by PredSpec, where PredSpec defines one or several predicates.

For more Prolog commands, please check the GNU online manual at:

http://www.gprolog.org/manual/gprolog.html

### B.5.2 Getting started with Prolog programming

To write a GNU Prolog program in Unix, you can either use a Unix editor, for example, pico or vi (pico is more convenient) or upload (using an SSH) a pre-edited file into your Unix environment. The name of a GNU Prolog program should have an extension .pl. To start with, you can enter the following program using pico editor (or other editor) and save the file as weather.pl;

/* Database for weather. It consists of facts rules. In this example, the rule will cause a number of goals to be called */
% Facts
weather(phoenix, spring, hot).
weather(phoenix, summer, hot).
weather(phoenix, fall, hot).
weather(phoenix, winter, warm).
weather(wellington, spring, warm).
