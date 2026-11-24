


| 15 | printf("This is a statement after return statement\n"); | 这由追踪箭头 6 和 7 描绘 |
| :--- | :--- | :--- |
| 16 | printf("Unreachable code\n"); | 函数 printsum 的执行被终止，main 函数恢复执行 |
| 17 | } | 第 15 行和第 16 行的 printf 语句始终不可达 |

### 程序 5-4：说明在 void 函数内使用 return 语句的程序

2. void 函数调用表达式的求值结果为 void。因此，此类表达式不能放在赋值运算符的右侧。例如，如果 printsum 是 void 函数，则表达式 a=printsum() 是错误的。程序 5-5 中的代码片段说明了这一事实。

| 行号 | Prog 5-5.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //void function call expression cannot be assigned to a variable | 编译错误 "Not an allowed type in function main" |
| 2 | #include<stdio.h> | |
| 3 | void printsum(void); | 备注： |
| 4 | void main(void) | 函数 printsum 的返回类型为 void |
| 5 | { | 类型为 void 的表达式不能赋值给变量 |
| 6 | int a; | 因此，第 7 行中的表达式 a=printsum() 是错误的 |
| 7 | a=printsum(); | |
| 8 | printf("The value of a is %d",a); | |
| 9 | } | |
| 10 | void printsum(void) | |
| 11 | { | |
| 12 | printf("Sum of 2 and 3 is %d",2+3); | |
| 13 | } | |

### 程序 5-5：说明 void 函数调用表达式（不能赋值给变量）的程序

此外，关键字 void 有时会放在函数头的括号内，以表示该函数没有任何输入。这在程序 5-5 的代码片段中有所体现。

## 5.3.1.1.3.2 带有输入且无输出的函数

程序 5-2 中开发的 printsum 函数是僵硬的。每次调用 printsum 函数都会打印 2 和 3 的和。它不能用于打印不同值的和。printsum 函数僵硬的原因是它缺乏输入。通过向函数添加输入，可以使其变得灵活。程序 5-2 中列出的代码的修改后的灵活形式在程序 5-6 中有所提及。

关于程序 5-6 中给出的代码片段的可观察点如下：

- 1. 与程序 5-2 中开发的 printsum 函数相比，程序 5-6 中开发的 printsum 函数更加灵活。现在它可以用于打印任意两个整数值的和。
- 2. 这种灵活性归功于添加的输入。printsum 函数现在接受两个整数类型的输入。

| 追踪 | Prog 5-6.c | (第 4 列) | 输出窗口 |
| :--- | :--- | :--- | :--- |
| 1 | //Function with inputs and no output | | 输入 a 和 b 的值 4 6 |
| 2 | #include <stdlib.h> | | 4 和 6 的和是 10 |
| 3 | #include stdlib.h | | 再次输入 a 和 b 的值 7 2 |
| 4 | void printsum(int in); | main { 实际参数 printsum(a,b); } | 7 和 2 的和是 9 |
| 5 | //Function definitions | | 备注： |
| 6 | void main() | 形式参数 printsum(int x, int y) { ... } | • 函数 printsum 接受两个 |
| 7 | { | | 参数，即输入 |
| 8 | int a,b; | | • 在第 11 行，a 和 b 是 |
| 9 | printf("Enter values of a & b\n"); | | 称为实际参数 |
| 10 | scanf("%d %d",&a,&b); | | • 在第 16 行，x 和 y 是 |
| 11 | printsum(a,b); | | 称为形式参数 |
| 12 | printf("Enter values of a & b again\n"); | | • 在函数头中声明的 |
| 13 | scanf("%d %d",&a,&b); | | 参数就像 |
| 14 | printsum(a,b); | | 在函数体内声明的 |
| 15 | } | | 其他局部变量 |
| 16 | void printsum(int x, int y) | | • 在执行第 11 行的 |
| 17 | { | | 函数调用后， |
| 18 | printf("Sum of %d and %d is %d\n",x,y); | | a 和 b 的值被复制 |
| 19 | } | | 到变量 x 和 y |
| | | | 并且控制权被转移 |
| | | | 到函数 |

### 程序 5-6：使用带有输入的函数的程序

3. 带有输入的函数的调用方式与不带输入的函数相似，即通过使用函数调用运算符。向函数提供输入的方法是在函数调用运算符的括号内提供用逗号分隔的表达式。例如，程序 5-6 中定义的 printsum 函数可以以以下方式调用：
printsum(2,3); //输入是常量 2 和 3
printsum(a,b); //输入是变量 a 和 b
printsum(a+2,b-3); //输入是表达式 a+2 和 b-3

4. 函数调用括号内出现的表达式称为实际参数，函数头参数列表中声明的变量称为形式参数。例如，在程序 5-6 中，a 和 b 是 printsum 函数的实际参数，x 和 y 是形式参数。

5. 函数调用中分隔实际参数的逗号不是逗号运算符。如果将函数调用中分隔参数的逗号视为逗号运算符，那么任何函数都不能有多个参数。函数调用中出现在参数之间的逗号只是分隔符。

- 6. 调用带有输入的函数时，遵循以下步骤：
  - a. 求值实际参数表达式。
  - b. 程序控制权转移到被调用函数，实际参数表达式求值的结果一一赋值给形式参数，如程序 5-6 第 4 列所示。
  - c. 调用函数的执行被挂起，被调用函数开始执行。

7. 当被调用函数（无输出）的执行完成后，程序控制权返回到调用函数，调用函数恢复执行。

请考虑程序 5-7 中的代码片段，它具有程序 5-6 中定义的 printsum 函数的更通用形式。开发的 printsum 函数现在可以根据用户的要求以十进制、八进制或十六进制数制打印输出。

| 行号 | Prog 5-7.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Further generalization of printsum | 输入 a 和 b 的值 2 10 |
| 2 | #include<stdio.h> | 输出基数(D,O 或 H) H |
| 3 | //Function printsum accepts three inputs | 2 和 10 在十六进制中的和是 C |
| 4 | void printsum(int, int, char); | 备注： |
| 5 | /*Function definition | • 函数 printsum 的灵活性 |
| 6 | void main() | 通过提供额外输入（即基数）而增强 |
| 7 | { | • 如果在使用 scanf 函数之前未使用 flushall() 函数，则 scanf 函数可能不会提示用户输入 |
| 8 | int a,b; | 一个字符 |
| 9 | char base; | • flushall 函数用于刷新，即 |
| 10 | printf("Enter the values of a & b \n"); | 清空流，以便 scanf |
| 11 | scanf("%d %d",&a,&b); | 函数提示用户输入一个 |
| 12 | printf("Enter base of output(D,O or H)\n"); | 字符 |
| 13 | flushall(); | |
| 14 | scanf("%c",&base); | |
| 15 | printsum(a,b,base); | |
| 16 | } | |
| 17 | void printsum(int x, int y, char base) | |
| 18 | { | |
| 19 | if(base=='d'||base=='D') | |
| 20 | printf("Sum of %d and %d in decimal is %d",x,x+y); | |
| 21 | else if(base=='o'||base=='O') | |
| 22 | printf("Sum of %d and %d in octal is %o",x,x+y); | |
| 23 | else if(base=='h'||base=='H') | |
| 24 | printf("Sum of %d and %d in hexadecimal is %X",x,x+y); | |
| 25 | } | |

### 程序 5-7：使用程序 5-6 中开发的 printsum 函数的更通用形式的程序

前向引用：flushall() 和流（请参阅第 6 章第 15 题及其答案）。

## 5.3.1.1.3.3 带有输入且有一个输出的函数

程序 5-6 和 5-7 中开发的 printsum 函数接收输入但不返回任何值，而是打印计算结果。然而，被调用函数打印计算结果并不总是需要的。计算结果
