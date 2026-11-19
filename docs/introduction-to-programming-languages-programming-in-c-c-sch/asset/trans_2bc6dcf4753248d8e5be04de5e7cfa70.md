


```
printf("i = %d m = %d n = %d\n", i, m, n);
}
main() {
    int j = 2;       // j is a local variable, local to main() function
    foo(i, j);       // i and j are actual parameters of function foo
    printf("i = %d j = %d\n", i, j);
}
```

程序的输出是

```
i = 1 m = 1 n = 2
i = 5 m = 3 n = 4
i = 5 j = 2
```

由此可见，全局变量 i 在函数中被修改，并且离开函数后 i 仍保持修改后的值。另一方面，j 被传递给形式参数 n，并且 n 在函数中被修改。对 n 的修改不影响 j。

### 按别名传递

它也称为按引用传递或按变量传递。形式参数是实际参数的 *别名* 名称。按别名传递可以将值传入和传出函数。然而，它有一个副作用，即函数外部的变量可以被函数内部的操作更改。

对于按别名传递，形式参数和实际参数分别有两个名称，但只有一个变量（内存位置）。更改形式参数会立即更改实际参数。实际参数必须是一个变量。它不能是字面量，因为值不能有别名。此机制由 C++ 支持，但 C 不支持。

在按别名传递中声明形式参数 x 时，在参数前加上商业与符号：&x。以下代码演示了按别名传递机制的参数传递，其中 foo 函数的第二个参数是相应实际参数的别名：

```cpp
#include <iostream>
void foo(int, int &); // forward declaration
int i = 1;
void main() {
    int j = 2;       // j is a local variable, local to main() function
    foo(i, j);       // i and j are actual parameters of function foo
    printf("i = %d j = %d\n", i, j);
    foo(j, i);       // i and j are swapped
    printf("i = %d j = %d\n", i, j);
}
void foo(int m, int &n) { // call-by-alias is applied to parameter n
    printf("i = %d m = %d n = %d\n", i, m, n);
    i = 5; m = 3; n = 4; // Modify i, m and n.
    printf("i = %d m = %d n = %d\n", i, m, n);
}
```

程序的输出是

```
i = 1 m = 1 n = 2
i = 5 m = 3 n = 4
i = 5 j = 4    // notice that j is changed
i = 5 m = 4 n = 5
i = 4 m = 3 n = 4    // notice that i is changed immediately
i = 4 j = 4
```

此程序基本上与按值传递示例相同，只是在第一次调用中，foo 函数中对变量 n 的修改被传递给主程序中的变量 j，并在第二次调用 foo 时立即传递给 i。

### 按地址传递

它也称为按指针传递。实际参数的地址被传递到函数的一个局部变量中。实际参数可以是地址值或指针变量。可以使用地址直接修改地址所指向的实际参数。也可以修改存储在形式参数中的地址值。但是，此修改不会修改实际参数。事实上，对于指针变量本身，应用按值传递。在以下示例中，我们演示按地址传递的参数传递。

```c
#include <stdio.h>
void foo(int *n) {
    printf("n = %d\n", *n);    // print the variable value pointed to by n
    *n = 30;    // modify the variable value pointed to by n
    printf("n = %d\n", *n);    // print the variable value pointed to by n
again:
    n = 0;    // Modify the pointer itself.
}
void main() {
    int i = 15;
    foo(&i);
    printf("i = %d\n", i);
    i = 10;
    foo(&i);
    printf("i = %d\n", i);
}
```

程序的输出是

```
n = 15
n = 30
i = 30
n = 10
n = 30
i = 30
```

在主程序中，我们有一个局部变量 i，初始化为 15。然后我们使用 &i（即变量 i 的地址）调用函数 foo。实际参数是指向 i 的地址值（指针），而不是变量 i 本身。在函数定义体中，形式参数是一个指向整数的指针。我们使用指针修改 n 所指向的变量 *n，实际上就是 i。因此，我们间接修改了 main() 函数中的变量 i。当控制权退出函数时，i 仍保持修改后的值。作为函数中的最后一条语句，我们修改 n 本身。但是，当控制权退出函数时，此修改不会影响传递给 n 的地址值。如您所见，按地址传递和按值传递是相对的。如果我们的意图是将指针（地址值）所指向的变量传递给函数，则使用按地址传递。如果通过地址更改变量，则退出函数后变量仍保持修改后的值。另一方面，如果我们真正想要传递给函数的是地址值，而不是地址所指向的变量，那么我们实际上是在做按值传递。

按地址传递的另一个应用场景是：当我们想要将结构变量（数组、字符串或结构体）传递给函数时。传递结构变量的指针比传递结构本身更方便。

在 Java 中，参数传递受到以下限制：

- 如果参数是原始类型，只允许按值传递；
- 如果参数是基于类的类型，只允许按地址传递。

有些书籍说 Java 只支持按值传递。它们指的是传递给函数的指针变量（引用）本身。但是，由于传递引用变量的意图是访问引用所指向的对象，因此更好的说法是它支持按地址传递，而不是按值传递。请注意，Java 中的指针称为“引用”。但是，根据这里对按引用传递的定义，Java 对对象的参数传递不是按别名传递或按引用传递。

在 C/C++ 中，允许所有组合的参数传递。您可以将指针（按地址传递）或别名（按别名传递）传递给简单变量（例如整数类型），或者使用按值传递、按别名传递或按地址传递来传递复杂类型的变量。

以下程序展示了如何使用按地址传递将字符串传入和传出函数：

```c
// file name: strop.c
#include <stdio.h>
#include <string.h>
char *getString(char *str) { // The function returns a pointer to its parameter.
    return str; // returns a pointer.
}
void setString(char *str1, char *str2) { // Copy str2 into str1
    strcpy(str1, str2);
}
void main() {
    char *p, q[8] = "morning", *s = "hello";
    printf("s = %s\n", s);
    p = getString(s);
    printf("p = %s\n", p);
    setString(q, p); // q is the address of the array-based string
    printf("q = %s\n", q);
}
```

程序的输出是

```
s = hello
p = hello
q = hello
```

## 2.8 递归结构与应用

第 2 节讨论了 C/C++ 中的基本控制结构。本节研究复杂的递归结构。我们首先将递归结构与迭代结构进行比较。然后，我们制定编写递归函数的通用步骤。最后，我们使用一个较长的示例作为案例研究，逐步讲解设计步骤。第 4 章和第 5 章将学习更多递归示例。

### 2.8.1 循环结构与递归结构

如果函数调用自身，则该函数（或过程）被称为递归函数。递归函数可以在函数体中的任何位置（第一条语句除外）调用自身，且可以调用一次或多次。如果递归函数仅在最后一条语句中调用自身一次，则该函数被称为尾递归。尾递归具有最简单的结构。

图 2.20 比较了三种不同的重复结构：(a) while-do 循环、(b) 非尾递归和 (c) 尾递归。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_114_0.png)

图 2.20. 三种不同的重复结构。

虽然确实存在其他循环结构，如 for 循环和 do-while 循环，但 while-do 循环足以实现其他可能的循环结构。非尾递归将其循环体分为两部分，由递归调用分隔。第 1 部分首先重复执行 n 次，然后第 2 部分执行 n 次。重要的是要认识到，第 2 部分执行的次数与第 1 部分相同。部分完成的计算存储在堆栈上。当第 1 部分最终重复足够次数或满足停止条件时，控制权退出第 1 部分并进入第 2 部分。然后第 2 部分将执行相同次数，最后在第 2 部分结束时退出。

在尾递归的情况下，递归调用是最后一条语句，因此没有第 2 部分。如我们所见，一般递归结构与迭代循环结构非常不同。但是，尾递归结构与 while-do 循环具有完全相同的控制结构。换句话说，while-do 循环结构是递归结构的一种特例。我们将在第 4 章中看到，函数式编程语言可以将递归作为其唯一的重复结构，从语言中完全删除循环结构。
