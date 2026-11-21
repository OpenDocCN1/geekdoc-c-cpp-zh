
(This is an example of a stack architecture. Such architectures have been implemented in hardware in the past, but the most well known example today is virtual—the Java virtual machine.)

Exercise 6 Give an example of an assignment statement like those in Exercise 4 that cannot be translated into the assembly language of Exercise 4 because of a shortage of registers. (Any such statement can be translated if the compiler is allowed to invent and use additional variables in memory, but do not allow this.) Give a translation of your statement into the assembly language of Exercise 5.

Exercise 7 Create a machine language to match the assembly language of Exercise 4. That is, give a binary encoding of the instruction set, so that each possible instruction has a unique encoding as a string of bits. Assume that addresses require 16 bits. Choose an encoding that is simple (so it could be implemented in hardware efficiently) but not unnecessarily wasteful of space. Different instructions need not be the same length, as long as the machine-language programs are unambiguous. Show the format you use for each instruction. Show the translation of this assembly-language program into your machine language:

```
load width, r1
load n, r2
mul r1, r2, r1
load offset, r2
add r2, r1, r1
store r1, result
```

Exercise 8 Create a machine language to match the assembly language of Exercise 5. That is, give a binary encoding of the instruction set, so that each possible instruction has a unique encoding as a string of bits. Assume that addresses require 16 bits. Choose an encoding that is simple (so it could be implemented in hardware efficiently) but not unnecessarily wasteful of space. Different instructions need not be the same length, as long as the machine-language programs are unambiguous. Show the format you use for each instruction. Show the translation of this assembly-language program into your machine language:

```
push offset
push width
push n
mul
add
pop result
```

Exercise 9 Investigate the COMMON keyword in Fortran. Describe how Fortran common blocks work and give an example. What happens if two named common blocks with the same name contain different variables? What is the difference between a blank common and a named common? What does the linker have to do to make this language construct work?

Exercise 10 Create this file on a Unix system, giving it the name main.c:

```
int main() {
    return 0;
}
```

Figure out how to compile, assemble, and link this into an executable program, not using a one-step command like cc main.c, but using separate steps to compile, assemble, and link. Show the exact commands that are necessary. (Hint: Look at the -v flag on the cc command if you get stuck.) Print out, compare, and hand in the following results:

- a. The assembly-language file main.s.
- b. The result of disassembling the file main.o (using the dis command).
- c. The result of disassembling the final a.out file (using the dis command).

These three print-outs are quite different. How do you account for the differences?

Exercise 11 For a linker to do its job, it needs more than just the assembled code. For example, it needs to know where within that assembled code there are references to names that need to be resolved and where there are definitions of names that might be needed in other files.

Use the command elfdump main.o to examine the file main.o created in Exercise 10. The elfdump tool shows the file's header followed by individual sections. The output of elfdump is extensive and appears cryptic at first. You do not have to find out exactly what every part of this output means—unless you want to! Just look at it and answer some simple questions:

- a. The first section is named .text and contains the actual code compiled from main.c. What are the names of the other sections?
- b. Which sections actually contain data (i.e., have a non-zero section size field, sh_size)?
- c. Which section contains the definitions of names? What names are defined there?

## Chapter 5 A First Look at ML

![](img/59c71329d91531d37012d04b9ebf1704_86_0.png)

### 5.1 Introduction

This chapter is an introduction to Standard ML. The ML language family has a number of dialects. The Standard ML dialect is the one used in this book; from here on it will just be referred to as ML. ML is one of the more popular functional languages, and some large commercial projects have been developed in ML. But let’s be honest about this: you will probably never see an employer advertising for someone with ML skills. The point of learning ML is not to beef up your résumé, but to expand your programming language consciousness. By learning ML you will gain a new perspective—it is very different from the usual crowd of popular imperative languages. And who knows? You may find that ML is just the right language for you, and you may even choose to use it in commercial projects of your own.

This is a hands-on chapter. There are many short examples of ML. You may find it helpful to type in the examples as you go. You should do as many of the exercises as you can. By the end of the chapter, you should be able to write simple expressions and function definitions in ML and use several ML types, including tuples and lists.

### 5.2 Getting Started with an ML Language System

You will need an ML language system to try the examples and solve the exercises. The examples in this book were produced using SML/NJ (Standard ML of New Jersey), which is an excellent, free, open-source ML language system. If you are reading this book as part of an organized course, your teacher may give you instructions for running ML on your local systems. If not, or if you want your own copy, you can easily download and install SML/NJ on your own Unix or Windows system. The Web site for this book has up-to-date links for downloading SML/NJ.

Like most functional-language systems, SML/NJ operates in an interactive mode: it prompts you to type in an expression, you type one in, it evaluates your expression, it prints out the value, and then the whole cycle repeats. When we first run SML/NJ on our system it prints this:

```
Standard ML of New Jersey
-
```

The dash is its prompt; it is now waiting for input. Below, we have added to the session by typing an ML expression, followed by a semicolon, followed by the Enter key. (To be easier to read, the input is shown in boldface to distinguish it from ML's output. And the Enter key is not shown—that is assumed at the end of every input line.)

```
Standard ML of New Jersey
- 1 + 2 * 3;
val it = 7 : int
-
```

ML has evaluated the expression, printed the result, and prompted for another expression.

ML's response is probably more verbose than you expected. The value of 1+2*3 should be 7, of course, but ML printed more than that. For one thing, it printed the type (int) as well. As we will see, ML tries to infer a type for every expression. Of course, anyone could figure out what the type of 1+2*3 must be, but ML's type system is very expressive and its type inference is unusually powerful. You might have wondered why it prints val it = 7 instead of just 7. Part of the explanation is that ML maintains a variable named it whose value is always the value of the last expression that was typed in. The rest of the explanation will have to wait until we see a few more things about ML.

1. It also prints the version number and build-date information on this line. This may be different on your system. The examples in this book were tested with version 110.70.

The semicolon at the end of the line of input is very important. It is very easy to forget when you are first beginning to experiment with ML. In case you should forget it, here is what will happen:

```
- 1 + 2 * 3
=
```

ML assumes that you are not yet finished with the expression you want to evaluate. (Expressions can take up more than one line.) It prompts for further input with the character =. Eventually, when the input ends with the semicolon ML is waiting for, ML will evaluate the whole thing:

```
- 1 + 2 * 3
=
it
val it = 7 : int
-
```

### 5.3 Constants

Let's start by looking at the simplest of expressions—constants. The example below shows ML evaluating some numeric constants. These constants illustrate the two numeric types, int and real.

```
- 1234;
val it = 1234 : int
- 123.4;
val it = 123.4 : real
```

The syntax for integer and real constants is conventional, with one important wrinkle: ML uses the tilde symbol (~) for the negation operator. So the number -1 is written as ~1 in ML.

The next example shows the ML constants true and false, which are the two values of ML's bool type.

```
- true;
val it = true : bool
- false;
val it = false : bool
```
