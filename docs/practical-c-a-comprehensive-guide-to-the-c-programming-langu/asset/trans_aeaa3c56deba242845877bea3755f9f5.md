
这意味着你可以在程序中使用 `PI`，就像使用一个存储值 `3.14159` 的变量一样，但与变量不同，你不能更改 `PI` 的值。

在 C 中定义常量的另一种方法是使用 `const` 关键字。`const` 关键字允许你指定变量的值是常量，并告诉编译器防止程序员修改它。

C:

```
const double pi = 3.14159;
```

在这种情况下，`pi` 是一个值为 `3.14159` 的常量。程序中稍后任何尝试更改 `pi` 值的行为都会导致编译错误。

理解数据类型和变量对于编写高效的 C 代码至关重要。随着你继续学习 C，你将遇到更复杂的数据类型，例如数组、指针和结构体。

`const` 关键字也可以与指针一起使用，以创建“常量指针”和“指向常量的指针”。

## 常量指针

常量指针是指不能更改其所指向地址的指针。以下是声明常量指针的方法：

C:

```
int x = 10;
int * const p = &x;
```

在此示例中，`p` 是指向整数的常量指针。你可以通过 `p` 更改 `x` 的值，但不能更改 `p` 使其指向不同的整数。

## 指向常量的指针

指向常量的指针是指不能更改其所指向值的指针。以下是声明指向常量的指针的方法：

C:

```
const int x = 10;
const int *p = &x;
```

在此示例中，`p` 是指向常量整数的指针。你可以更改 `p` 使其指向不同的整数，但不能通过 `p` 更改 `x` 的值。

## 2.3 运算符和表达式

运算符是告诉编译器执行特定数学、关系或逻辑操作的符号。C 拥有广泛的运算符，可用于形成表达式。表达式是变量、常量和运算符的组合，产生一个值。

### 2.3.1 算术运算符

算术运算符用于执行加法、减法、乘法和除法等数学运算。以下是 C 中的算术运算符：

- 加法：`+`
- 减法：`-`
- 乘法：`*`
- 除法：`/`
- 取模：`%`（返回除法操作的余数）

例如：

C:

```
int a = 10;
int b = 20;
int c = a + b; // c is now 30
```

### 2.3.2 关系运算符

关系运算符用于比较两个值。如果比较为真，则返回 `1`；如果为假，则返回 `0`。以下是 C 中的关系运算符：

- 等于：`==`
- 不等于：`!=`
- 大于：`>`
- 小于：`<`
- 大于或等于：`>=`
- 小于或等于：`<=`

例如：

C:

```
int a = 10;
int b = 20;
int result = (a > b); // result is now 0, because 10 is not greater than 20
```

### 2.3.3 逻辑运算符

逻辑运算符用于组合两个或多个条件。以下是 C 中的逻辑运算符：

- 逻辑与：`&&`（当两个条件都为真时返回真）
- 逻辑或：`||`（当至少一个条件为真时返回真）
- 逻辑非：`!`（当条件为假时返回真）

例如：

C:

```
int a = 10;
int b = 20;
int result = (a == 10) && (b == 20); // result is now 1, because both conditions are true
```

这些只是 C 中可用运算符的一些示例。还有位运算符、赋值运算符、自增和自减运算符等。理解如何使用这些运算符是编写复杂表达式和 C 算法的关键。

## 2.4 控制结构

C 编程中的控制结构允许你根据某些条件或循环控制程序的执行流程。它们对于使程序能够做出决策并执行重复任务至关重要。C 中的主要控制结构是条件语句（如 `if` 和 `switch`）和循环（如 `for` 和 `while`）。

### 2.4.1 条件语句

- `if`：`if` 语句检查一个条件，如果条件为真，则执行一段代码。

C:

```
if (condition) {
// code to be executed if condition is true
}
```

- `if...else`：`if...else` 语句在条件为真时执行一段代码，在条件为假时执行另一段代码。

C:

```
if (condition) {
// code to be executed if condition is true
} else {
// code to be executed if condition is false
}
```

- `switch`：`switch` 语句允许对变量进行相等性测试，以匹配一系列值。每个值称为一个 case，被测试的变量可以针对每个 case 进行检查。

C:

```
switch (variable) {
    case value1:
        // code to be executed if variable equals value1
        break;
    case value2:
        // code to be executed if variable equals value2
        break;
    default:
        // code to be executed if variable doesn't match any cases
}
```

### 2.4.2 循环

- `for`：`for` 循环用于预先知道循环应运行多少次的情况。

C:

```
for (initialization; condition; increment) {
// code to be executed for each iteration
}
```

- `while`：`while` 循环用于希望只要条件为真就继续运行循环的情况。

C:

```
while (condition) {
// code to be executed as long as condition is true
}
```

- `do...while`：`do...while` 循环与 `while` 循环类似，但条件在循环运行后检查。这意味着循环至少会运行一次。

C:

```
do {
// code to be executed
} while (condition);
```

理解这些控制结构是编写能够做出决策和执行重复任务的程序的关键。随着你继续学习 C，你将遇到更复杂的控制结构，并学习如何使用它们来编写更高级的程序。

### 2.4.3 三元运算符

三元运算符是编写 `if-else` 语句的简写方式。它被称为“三元”是因为它接受三个操作数：一个条件、条件为真时的结果，以及条件为假时的结果。

三元运算符的语法如下：

```
condition ? result_if_true : result_if_false;
```

首先求解条件。如果为真，则返回 `result_if_true`。如果为假，则返回 `result_if_false`。

示例 1：基本用法

以下是使用三元运算符的简单示例：

C:

```
int a = 10;
int b = 20;
int max = (a > b) ? a : b;
```

在此示例中，条件是 `a > b`。如果此条件为真，则返回 `a` 并赋值给 `max`。如果条件为假，则返回 `b` 并赋值给 `max`。

示例 2：嵌套三元运算符

三元运算符也可以嵌套，类似于 `if-else` 语句。以下是一个示例：

C:

```
int a = 10;
int b = 20;
int c = 30;
int max = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);
```

在此示例中，我们正在查找三个数中的最大值。外层三元运算符检查 `a > b` 是否成立。如果成立，则使用另一个三元运算符检查 `a > c`。如果 `a > c` 也为真，则 `a` 是最大值；否则，`c` 是最大值。如果 `a > b` 为假，则使用另一个三元运算符检查 `b > c`。如果 `b > c` 为真，则 `b` 是最大值；否则，`c` 是最大值。

虽然嵌套三元运算符在某些情况下很有用，但过度使用也会使代码更难以阅读。对于更复杂的条件，通常最好使用常规的 `if-else` 语句。

## 示例 3：带函数的三元运算符

三元运算符也可以与函数一起使用。以下是一个示例：

C:

```
#include <stdio.h>
void printTrue() {
    printf("Condition is true\n");
}
void printFalse() {
    printf("Condition is false\n");
}
int main() {
    int a = 10;
    int b = 20;
    (a > b) ? printTrue() : printFalse();
    return 0;
}
```

在此示例中，条件是 `a > b`。如果为真，则调用 `printTrue()` 函数。如果为假，则调用 `printFalse()` 函数。

三元运算符是 C 中的一个强大工具，可以使你的代码更简洁。但是，重要的是要谨慎使用它，以确保代码保持可读性。
