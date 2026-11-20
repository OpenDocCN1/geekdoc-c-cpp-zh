
## Compilation and Execution using NetBeans

Carry out the following steps to compile and execute programs using NetBeans:

- (a) Start NetBeans from Start | All Programs | NetBeans.
- (b) Select File | New Project... from the File menu. Select Project Category as C/C++ and Project Type as C/C++ Application from the dialog that pops up. Click Next button.
- (c) Type a suitable project name (say Program1) in Project Name Textbox. Click Finish.
- (d) Type the program.
- (e) Save the program using Ctrl + S.
- (f) Use F6 to compile and execute the program.

## Compilation and Execution using Visual Studio Community

Carry out the following steps to compile and execute programs using Visual Studio Community:

- (a) Start Visual Studio Community from Start | All Programs | Microsoft Visual C++ Community.
- (b) Select File | New Project... from the File menu. Select Project Type as C++ Console Application. Type a suitable project name (say Program1) in Project Name Textbox. Choose suitable location where you wish to create the project folder. Click Create.
- (c) Type the program.
- (d) Save the program using Ctrl + S.
- (e) Use Ctrl + F5 to compile and execute the program.

## Compilation and Execution at Linux Command-line

C programs can be compiled and executed even at command-line, i.e., without using any IDE. Many programmers prefer this mode. In such cases we need to use an editor like Vim to type the program and the GCC compiler to compile it. In such a case you need to follow the following steps to compile and execute your program.

- (a) Type the program and save it under a suitable name, 'hello.c'.

- (b) At the command prompt switch to the directory containing 'hello.c' using the cd command.

- (c) Compile the program using GCC compiler as shown below.

```
$ gcc hello.c
```

- (d) On successful compilation, GCC produces a file named 'a.out'. This file contains the machine language code of the program which can now be executed.

- (e) Execute the program using the following command:

```
$ ./a.out
```

## Compilation and Execution Using Online Compilers

While using the online compilers you have to remember to choose the language (C in our case) from the dropdown. Next, we have to type our program and click the Run/Execute button. When we do so the typed program is sent to the web server where it is compiled and executed. The output created on execution is then sent back and displayed in the browser. If any errors are found in the program during compilation they are also relayed back and displayed in the browser.

In the past online compilers had a limitation that you could run only single file programs using them. This has been overcome now. For example, in www.onlinegdb.com you can create a multi-file project easily. For this you have to first login using your google account and then click on the menu item 'Create New Project' from the left column in the browser window. This will create a skeleton file by the name 'main.c'. In this file you can type main( ). Then either use Ctrl+M or by clicking the 'New File' icon in the top toolbar you can add a new file with a suitable name. We can add multiple files in this manner. Then run the project as usual by clicking on the 'Run' button.

Onlinegdb.com also has provisions to supply command-line arguments, debug a program using the debugger, create folders and store multiple files in it. From the point of view of security, online compiler is not a preferred choice for serious software development in C. Nevertheless, a good option with zero installation and configuration headaches when you are learning C.

## Precedence Table

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_468_0.png)

> "Preferential treatments..."

Whether we like it, or we don't, we live in an unequal world.
Somebody gets a priority over somebody else. C programming is
no different. With 45 operators in place, someone has to get a
priority over others. This chapter shows the exact order of their
priority...

| Description | Operator | Associativity |
| :--- | :--- | :--- |
| Postfix increment / decrement | ++ -- | Left to Right |
| Function call | () | Left to Right |
| Array subscripting | [] | Left to Right |
| Structure / Union member access | . | Left to Right |
| Structure / Union member access | -> | Left to Right |
| Prefix increment / decrement | ++ -- | Right to left |
| Unary plus and minus | + - | Right to left |
| Logical not, Bitwise not | ! ~ | Right to left |
| Typecast | ( type ) | Right to left |
| Value of address (dereference) | * | Right to left |
| Address of | & | Right to left |
| Size in bytes | sizeof | Right to left |
| Multiplication, Division, Modulus | * / % | Left to right |
| Addition, Subtraction | + - | Left to right |
| Bitwise left shift, Bitwise right shift | << >> | Left to right |
| Less than, Less than or equal to | < <= | Left to right |
| Greater than, Greater than or equal to | > >= | Left to right |
| Equal to, Not equal to | == != | Left to right |
| Bitwise AND | & | Left to right |
| Bitwise XOR | ^ | Left to right |
| Bitwise OR | `|` | Left to right |
| Logical AND | && | Left to right |
| Logical OR | || | Left to right |
| Conditional | ?: | Right to left |

| Category | Operators | Associativity |
|---|---|---|
| Assignment | = | Right to left |
| | += -= | Right to left |
| | *= /= %= | Right to left |
| | <<= >>= | Right to left |
| | &= ^= |= | Right to left |
| Comma | , | Left to Right |

Figure B.1. Precedence and Associativity of operators.

Note the following important points about precedence and associativity table shown in Figure B.1:

- (a) Precedence and associativity of operators is pre-decided. We cannot change them.

- (b) The table lists the C operators in decreasing order of their precedence, i.e., postfix increment/decrement operators have the highest precedence, whereas comma operator has the lowest precedence.

- (c) If several operators occur within the same group (box) they enjoy equal priority. For example, <, <=, > and >= belong to the same box, hence have equal priority.

- (d) The comma used in a function call is not the same as the comma operator (often called sequential-evaluation operator).

- (e) When several operators of same precedence appear in an expression, evaluation proceeds according to associativity of operators.

- (f) If an expression includes more than one *, &, ], or ^ operator then the direction of evaluation does not affect the results.

For example, in the expression a = 3 * 5 + 6 * 7, whether 3 * 5 is done first and 6 * 7 is done next, or the other way round, does not affect the result of the expression. Same is the case with following expressions:

```
b = 3 + 5 + 6 + 7;
c = 23 | 43 | 56;
d = a && b && c;
```

Since the order of operations is not defined by the language, the compiler is free to evaluate such expressions in any order.

- (g) Different compilers may give different results for the following expressions:

```
int i = 3, j;
j = ++i * ++i;
```

Some compiler may evaluate this expression as 4 * 5 and others may evaluate it as 5 * 5. Both are correct in their own way, since the standard is silent about how evaluation should proceed in such situations.

- (h) A sequence point is a point in a program's execution at which it is guaranteed that all side effects of previous evaluations will have been performed.

- (i) Only the &&, ||, ? , : and , operators constitute sequence points, and therefore guarantee a particular order of evaluation for their operands. For example, in the expression

```
a = i <= 45 && j > 50
```

i <= 45 is guaranteed to be evaluated before j > 50.

## Chasing The Bugs

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_472_0.png)

> "Wading through the choppy waters ..."

There are only two types of C programmers. Those who face problems while creating a program and those who don't. The second variety is the one who never wrote any program. This chapter is for the first variety. It highlights some of the common mistakes that every C programmer makes...
