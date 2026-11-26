
start from scratch by building the code using only the native language statements. Instead, we use components performing complex functions. To understand how this works, let us extend the program of Table 2.2 such that it also performs the addition of the numbers 5 and 8. The simplest solution consists in repeating the assignment and addition statements twice. However, there is a way to reuse part of the existing code. To this purpose we add some new concepts to the language. Let us consider for example the Listing 2.1.

```
1 A=2
2 B=3
3 goto SUM
4 A=5
5 B=8
6 goto SUM
7 Return
8 SUM
9 set_a, A
10 set_b, B
11 subab
12 out_a
13 return
```

Listing 2.1 An assembly language program for performing two additions.

A new concept has been introduced in this program, namely that of a variable. A variable is a symbol to which a value is assigned. Clearly it has no equivalent in the machine language. During the translation, a memory location is associated to each variable, where the variable content is saved. We also defined a symbol (SUM) representing a label and a new statement (return). When the object code is generated, the compiler substitutes the SUM string of the goto statement with the memory address where the first statement corresponding to line 9 is saved. The return statement, in turn, causes a jump to the memory location following the one from where the last jump started. These memory locations, where jumps start and end, are not explicitly indicated into the program and need to be evaluated at the time the program is loaded into the memory. In this case we assume that the program started its execution by jumping to the memory location where the program started being loaded.

The sequences of operations performed by the program are:

- (1) initialize the memory locations corresponding to the symbols A and B, say \( L_a \) and \( L_b \), respectively;
- (2) jump to the memory locations corresponding to the SUM label;
- (3) registers a and b are filled with the content of the memory locations \( L_a \) and \( L_b \) which, in this case, have value 2 and 3;
- (4) sum the content of the two registers;
- (5) the result of the addition is written on screen;
- (6) execute the return statement which jumps to the memory location containing the statement following the last jump (line 4);
- (7) the next statements assign the value 5 to the location \( L_a \) and the value 8 to \( L_b \);
- (8) again perform a jump to the location corresponding to the SUM label;
- (9) as before, the registers a and b assume, respectively, the value contained in the locations \( L_a \) and \( L_b \) which now have values 5 and 8;
- (10) again, sum the values of the registers a and b;
- (11) the result is written on screen;
- (12) again execute the jump statement return which brings the execution to the memory location corresponding to line 7;
- (13) finally, a jump causes the CPU to execute the statement following the memory location from which the program was started (we suppose that this next location contains the code required to stop the program).

In this example we created a so-called function: a piece of code (starting at the label identifying it and ending at the return statement) which can be reused. Functions not only allow us to create more compact programs, but also guarantee them to work more properly. Indeed, the repetition of long sequences of identical statements might entail transcription errors generating erroneous code. Instead, each time a function is called, the executed code is the same. Thus, the program will always perform the same operations. The concept of functions and its implications are shown in Chapter 7. For now, this example is enough to understand the role of the linker.

The addition function can be used in numerous programs. Therefore, it would be useful to the programmer to keep it as an independent component which can be included in various programs. Obviously, to be useful, the function needs to be compiled. If the programmer only compiled the addition function, all the code following the SUM label could be translated into machine language. The return statement, however, cannot be translated completely as it is impossible to determine the address of the statement from which the jump to the function was executed. Moreover, the memory addresses corresponding to the variables that were used in the function cannot be determined. To establish these we need to know which memory locations are still free to host the values of the data, and thus the total length of the program11. The assembler necessarily only performs an incomplete job, thus generating a non-executable object code. The object code contains machine language statements and undetermined symbols whose value can only be established when the function is actually used by a program.

To determine the symbols that remained undetermined after compilation the programmer has to link the portions of object code by means of an appropriate program: the linker. Indeed, the linker reads the codes which need to be linked and works out the values that were left undetermined during compilation. The linker produces a complete executable program, which can be loaded into the computer memory and executed.

The same case for a program written in a more advanced language. In this case, the role of the linker is even more important as it is almost never possible to write a complete program without linking functions supplied by the language manufacturer. These functions are called library functions, or briefly libraries.

Thus, the production process of an executable code starting from a program written in whatever language, is composed of a set of compilation and linking operations. Often though, to be concise, the term compilation is used to refer to the successive application of both operations. In the following we will often use this convention, unless otherwise specified.

## 2.5 Procedural and object-oriented languages

Modern high-level languages can be divided into two large categories: procedural and object-oriented languages.

Procedural languages act on and alter data sets in a sequential way. During program execution, the data are passive subjects and the program is a succession of actions.

11 Modern compilers profit of the functions offered by the operating system, thus generating relocatable code. The memory addresses of this relocatable code are represented as differences (offsets) with respect to a basic address. Upon execution, the operating system determines this basic address, while taking the currently occupied memory into account.

Instead, in Object Oriented Programming (OOP), the concepts of statements and data are superseded and substituted by the concept of object possessing a state and methods to communicate with other objects. The state of an object can be changed by its own methods or those of other objects. The program consists of interacting objects which perform their tasks and thus change each others states.

Let us analyze a program allowing to manipulate geometric figures. To move them across the screen we could use the following set of statements in a procedural language:

```
moveSquare(squarePos, diag, delta);
moveCircle(circlePos, R, delta);
```

where squarePos and circlePos could represent, respectively, the coordinates (x, y) of the center of a square and a circle and delta their displacement vector. diag represents the length of the diagonal of the square, while R is the radius of the circle. In this case the functions moveSquare and moveCircle act on the data represented by squarePos, circlePos, diag and R, changing them as prescribed by delta. Note that functions treating different geometrical figures are necessarily different. Moreover, the programmer can always introduce a statement of the type:

```
moveCircle(squarePos, R, delta);
```

which is syntactically correct, but presumably wrong from the semantic point of view.

Instead, in an object-oriented language we could introduce the concept of shape representing all objects of the class of geometric figures. Each of these objects has its own state defining, among others, the position. We can create the objects square and circle belonging to this class. To move them we could use statements of the following type:

```
circle->move(delta);
square->move(delta);
```

In this way we no longer need to indicate the initial position because it is included in the description of the object state, and because the method allowing the action to be carried out carries the same name. Each object stores its own state and it is not explicitly shown to the programmer. Such a property is called encapsulation. In object-oriented programming, despite the fact that the name of the invoked method is the same in both cases, they could result in a different action, depending on their context. To draw a figure on screen, there might exist a method draw()
