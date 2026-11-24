

```
7 {
8 case 'a':
9 case 'e':
10 case 'i':
11 case 'o':
12 case 'u':
13 case 'A':
14 printf("Lower case vowel\n");
15 case 'E':
16 case 'I':
17 case 'O':
18 case 'U':
19 printf("Upper case vowel\n");
20 }
21 }
```

```
case 'i': //<--another case-labeled statement
case 'o':
case 'u':
printf("Lower case vowel\n");
case 'A': //<--Statement 2: case-labeled statement
case 'E':
case 'I':
case 'O':
case 'U':
printf("Upper case vowel\n");
```

- 通过这种方式，switch 语句可用于对范围进行切换。
- 这仅在范围较小时才有益
- C 语言不支持以下用于对范围进行切换的方式：
- case 'A'..'T': //如果使用，将被解释为 case -25（即 'A' 的 ASCII 码 - 'T' 的 ASCII 码）
- case 'A' to 'T' //<--Visual Basic 中允许，但 C 语言中不允许

程序 3-13 | 一个用于说明使用 switch 语句对范围进行切换的程序

## 3.3.3.4.1.2 跳转语句

跳转语句会在不检查任何条件的情况下（即无条件地）将控制权从一个点转移到另一个点。C 语言中存在以下跳转语句：

- 1. goto 语句
- 2. break 语句
- 3. continue 语句
- 4. return 语句

### 3.3.3.4.1.2.1 goto 语句

goto 语句用于在函数内部从一个点无条件地分支到另一个点。它提供了一种在函数内部将程序控制权从一个点转移到另一个点的高度非结构化的方式。它常常使程序控制难以理解和修改。因此，在像 C 这样功能强大的结构化编程语言中，不鼓励使用 goto 语句。goto 语句的语法形式为：

```
goto label;
```

关于 goto 语句的重要要点如下：

- 1. goto 语句始终与标识符标记的语句一起使用。在包含 goto 语句的函数体中，应存在一个标签名称与 goto 语句中使用的标签名称相同的标识符标记语句。
- 2. goto 语句在执行时将程序控制权转移到标签名称与 goto 语句中使用的标签名称相同的标识符标记语句。
- 3. goto 语句可用于进行前向跳转和后向跳转。如果 goto 语句出现在其对应的标识符标记语句之前，则该跳转称为**前向跳转**。如果 goto 语句出现在其对应的标识符标记语句之后，则该跳转称为**后向跳转**。前向跳转和后向跳转如图 3.3 所示。

| 前向跳转 | 后向跳转 |
|---|---|
| goto label: ... label: statement | label: statement ... goto label: |

图 3.3 | 前向和后向跳转

- 4. 可以有两个或多个 goto 语句对应一个标识符标记语句，但不能有两个或多个标识符标记语句对应一个 goto 语句。该规则的解释如图 3.4 所示。

| 多个 goto 语句 | 多个标记语句 |
|---|---|
| goto label: ... goto label: ... label: statement ... goto label: | label: statement ... goto label: ... label: statement |
| (a) 允许 | (b) 不允许 |

图 3.4 | (a) 一个标识符标记语句对应多个 goto 语句是允许的；(b) 一个 goto 语句对应多个标识符标记语句是不允许的

- 5. goto 语句可以将控制权转移到函数内的任何位置，即它可以将控制权带入或带出嵌套 if 语句、嵌套 if..else 语句或嵌套循环。但是，goto 语句绝不能将控制权带出其所在的函数。

### 3.3.3.4.1.2.2 break 语句

**break 语句**的语法形式为：

```
break;
```

关于 break 语句的重要要点如下：

- 1. break 语句只能出现在 switch 语句或循环体内部，或作为其主体。程序 3-14 中列出的代码片段验证了这一事实。

| 行号 | 程序 3-14.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //break statement | 编译错误 "Misplaced break in function main" |
| 2 | #include<stdio.h> | 原因： |
| 3 | main() | • break 语句只能出现在 switch/循环体内部或作为其主体 |
| 4 | { | • 第 9 行中的 break 语句既不是 switch 体的一部分，也不是循环体的一部分 |
| 5 | int a=0; | 该怎么做： |
| 6 | if(a==0) | • 要么从 if 主体中删除 break 语句，要么将 if 语句放在循环体或 switch 体内 |
| 7 | { | |
| 8 | printf("if controlling expression evaluates to true"); | |
| 9 | break; | |
| 10 | printf("The value of a is %d",a); | |
| 11 | } | |
| 12 | } | |

程序 3-14 | 一个用于说明 break 语句不能出现在 switch 体或循环体外的程序

- 2. break 语句终止最近的封闭 switch 或最近的封闭循环的执行。执行将从终止的 switch 语句或终止的循环之后的语句恢复。这一点的解释在程序 3-15 中列出的代码片段中说明。

| 行号 | 程序 3-15.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //break statement | One |
| 2 | #include<stdio.h> | 此语句位于 switch 之后 |
| 3 | main() | 备注： |
| 4 | { | • switch 体由五条语句组成，解释为： |
| 5 | int a=1; | { |
| 6 | switch(a) | case 1: //<-语句 1：case 标记语句 |
| 7 | { | break; printf("One"); //<-语句 2：break 语句 |
| 8 | case 1: | case 2: //<-语句 3：case 标记语句 |
| 9 | printf("One"); | break; printf("Two"); //<-语句 4：break 语句 |
| 10 | break; | default: //<-语句 5：default 标记语句 |
| 11 | case 2: | printf("Default"); |
| 12 | printf("Two"); | } |
| 13 | break; | • 执行从带有 case 标签 1 的语句开始 |
| 14 | default: | • 执行 break 语句终止 switch 语句，控制权立即转移到 switch 语句之后的语句，即 printf("\nThis statement is next to switch"); |
| 15 | printf("Default"); | |
| 16 | } | |
| 17 | printf("\nThis statement is next to switch"); | |
| 18 | } | |

程序 3-15 | 一个用于说明 switch 语句执行的程序

### 3.3.3.4.1.2.3 continue 语句

continue 语句的语法形式为：

```
continue;
```

关于 continue 语句的重要要点如下：

- 1. continue 语句只能出现在循环内部，或作为循环体。
- 2. continue 语句终止最近的封闭循环的当前迭代。continue 语句的语义将在迭代语句之后讨论。

### 3.3.3.4.1.2.4 return 语句

return 语句的一般形式为：

```
return;             // Form 1
return expression;  // Form 2
```

关于 return 语句的重要要点如下：

- 1. 不带表达式的 return 语句（即形式 1）只能出现在返回类型为 void 的函数中。
- 2. 带表达式的 return 语句（即形式 2）不应出现在返回类型为 void 的函数中。
- 3. return 语句终止函数的执行，并将控制权返回给调用函数。

return 语句的语法和语义将在第 5 章中讨论。

> 前向引用：函数及其返回类型、调用函数和被调用函数（第 5 章）。

## 3.3.3.4.2 迭代语句

迭代是一个过程，即反复执行同一组语句，直到指定条件为真。人类觉得迭代任务枯燥，但计算机非常擅长执行迭代任务。计算机通过将语句放在循环中来反复执行同一组语句。C 语言提供以下三种迭代语句：

- 1. for 语句
- 2. while 语句
- 3. do-while 语句

通常，循环分为：

- 1. 计数器控制循环
- 2. 哨兵控制循环

### 3.3.3.4.2.1 计数器控制循环

计数器控制循环是一种预先知道要执行的迭代次数的循环形式。计数器控制循环之所以命名，是因为它们使用一个称为循环计数器的控制变量来跟踪循环迭代。计数器控制循环从循环计数器的初始值开始，当达到循环计数器的最终值时终止。由于计数器控制循环迭代固定次数（预先已知），因此它们也称为确定重复循环。计数器控制循环有三个主要要素：

