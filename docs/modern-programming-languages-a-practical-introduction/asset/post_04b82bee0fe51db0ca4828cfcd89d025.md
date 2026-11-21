
- d. This grammar:

```
S ::= <round> <square> | <outer>
<round> ::= ( <round> ) | ()
<square> ::= [ <square> ] | []
<outer> ::= ( <outer> ) | ( <inner> )
<inner> ::= ) <inner> | [ ] | { }
```

Exercise 4 For each of the grammars in Exercise 3 except the last, give an unambiguous grammar for the same language. (The last grammar in that exercise is a classic example of an inherently ambiguous grammar—it cannot be fixed!)

# Further Reading

If you are interested in the interface between grammars and useful parse trees, there is no better reference than the Dragon Book, which was mentioned in the last chapter:

> Aho, Alfred V., Ravi Sethi, and Jeffrey D. Ullman. Compilers: Principles, Techniques and Tools. Boston, MA: Addison-Wesley, 1985.

If you are interested in the theoretical side of context-free grammars, there are many good books on formal languages. Another excellent and classic text is

> Hopcroft, John E., and Jeffrey D. Ullman. Introduction to Automata Theory, Languages, and Computation. Boston, MA: Addison-Wesley, 1979.

It is only fair to warn you that in spite of the word “Introduction” in the title, the book is deeply mathematical and technical—not bedside reading for most tastes.

# Chapter 4
Language Systems

![](img/59c71329d91531d37012d04b9ebf1704_64_0.png)

## 4.1 Introduction

To make the magic of a programming language practical— to make programs work—is the job of a language system. A language system is made up of many parts, and some of the most important parts are hidden. Even though you are already familiar with at least one language system, you may not be aware of all that goes on behind the scenes to make your programming magic work. This chapter introduces some of the basic concepts of language systems.

## 4.2 The Classical Sequence

An integrated development environment is a language system that provides the programmer a single interface for editing, running, and debugging programs. It is a wonderful convenience, and many programmers today have never used anything else. But to understand language systems better, we have to start with something more old-fashioned. Let’s look at an example of an un-integrated language system, a language system whose components are fully separated, so we can see the classical sequence of steps involved in running a program.

It is hard to give an example like this without going into all kinds of details about the processor, the memory architecture, and the operating system. To avoid all these details this example is artificial and generic. No language system works exactly like this, but it is representative of the kind of un-integrated language system programmers used in earlier days.

In this generic, un-integrated language system, the programmer first uses an editor to create a text file, the source file, containing the program. This example program in a C-like language calls the function fred 100 times, passing it each value of i from 1 through 100.

```
int i;
void main() {
    for (i=1; i<=100; i++)
        fred(i);
}
```

The program cannot be run by the hardware in this form. The source file must first be processed by a compiler. The job of a compiler is to translate programs into a lower-level language. The un-integrated compiler translates the program from the original high-level language into an assembly language, something like this:

```
i:    data word 0
main: move 1 to i
t1:   compare i with 100
      jump to t2 if greater
      push i
      call fred
      add 1 to i
      go to t1
t2:   return
```

Each line in an assembly-language program represents either a piece of data (like data word 0) or an instruction for the processor (like move 1 to i).

Before the development of the first commercial, high-level programming language (Fortran in 1957), programmers developed complete programs directly in assembly language. Today, direct assembly-language programming is reserved for those very rare occasions when there is something a compiler can't do for you; for example, when the compiler does not generate special-purpose instructions for the processor or when code the compiler generates is not fast enough or small enough.

An assembly-language program is closer to being directly executable by the hardware, but it isn't there yet. The instructions are still in a text format, still readable by people, but the hardware needs to be given instructions in its own more compact binary format. The assembly-language program also contains names—i, main, t1, t2, and fred. The hardware knows nothing about such names. They must all be converted into memory addresses before the program can run. An assembler processes the assembly-language program to convert each instruction into the machine's binary format, its *machine language*. The resulting *object file* is no longer readable by people, but it can be pictured like this:

![](img/59c71329d91531d37012d04b9ebf1704_66_0.png)

In this picture, the non-text areas (shown as "■■■") represent the machine-language parts of the file. As you can see, the object file is mostly machine language, but not entirely.

The assembler manages to eliminate some of the names. For example, a jump to a local label like go to t1 becomes a relative jump: go back 5 instructions. But, as the illustration suggests, some of the names cannot be resolved by the assembler. The assembler does not know where in the computer's memory the variable i will be placed, and it does not know anything about the function called fred. These names cannot be resolved into actual memory addresses by the assembler, so the assembler's output is still not directly executable by the hardware.

The next step is performed by a piece of system software called a linker or link editor. The job of the linker is to collect and combine all the different parts of the program. In the example there is a reference to a function called fred. The linker must find the definition for fred and add that piece of code to the program. The function fred was compiled separately; it might even have been written in a different language. It might be in a system library or in one of the programmer's libraries. In some systems the linker might be able to combine main and fred into one block of code, completely resolving the call to fred. In other systems the linker might leave them as separate blocks that can be loaded at different addresses, like this:

```
i: [ 0 ]

main: [block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]
[block] [block]

fred: [block] [block]
[block] [block]
```

The linker's output is stored in a single `executable` file. Although this file is called “executable,” it may still not be entirely in machine language. There is actually one more hidden processing step before the program runs. Each time the user runs the program, the system `loader` is responsible for getting the program into memory. The loader adds any finishing touches the program needs, then starts it up.

This example is assuming a very simple kind of memory architecture, where the system’s memory is organized like a single big array of words. The index of each word in this big array is the word’s `address`. Before the program is loaded, the language system does not know where in this array the program will be. The loader finds a place in this memory array for each block in the executable file. Then come the loader’s final touches: the references to names, `i` and `fred`, can be replaced by the actual memory addresses of those blocks. The result looks something like this in the computer’s memory:

![](img/59c71329d91531d37012d04b9ebf1704_68_0.png)

In this illustration, the main block is loaded at address 20, the fred block at address 60, and the i block at address 80. The actual addresses are irrelevant; what is important is that each piece is loaded somewhere and all references to that piece are resolved. Now the program is directly executable by the hardware.

To summarize, this is the classical sequence of language-system steps:

![](img/59c71329d91531d37012d04b9ebf1704_68_1.png)

All of the steps after the compiler may be shared by several different languages. If a system is designed with this kind of compatibility in mind, compilers for different languages may generate code that can be assembled, linked, and loaded together. This allows different parts of a program to be developed in different languages.

- 1. Conventionally, memory is drawn with low addresses at the bottom of an illustration and high addresses at the top. But to remain consistent with the previous illustrations, this illustration reverses that convention.
