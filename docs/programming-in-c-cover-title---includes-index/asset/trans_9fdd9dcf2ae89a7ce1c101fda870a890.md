

| 列 I | 初始值 | | 执行列 I 中的语句后 | |
|---|---|---|---|---|
| | total | x | total | x |
| total=-x; | 15 | 5 | 11 | 4 |
| total-=total-x; | 15 | 5 | 11 | 4 |
| total=total-x; | 15 | 5 | 9 | 5 |
| total=total-x; | 15 | 5 | 9 | 5 |

## 5. 初始化和赋值有什么区别？

首次在定义时进行的赋值称为初始化。初始化后为标识符赋值将被视为赋值。当我们讨论限定常量时，清楚理解初始化和赋值这两个术语之间的区别变得很重要。请考虑以下代码片段：

```
main()
{
   const int a=20; // Initialization of a qualified constant is valid.
   a=30; // Compilation error: Value cannot be assigned to a qualified constant.
}
```

上述代码突出了以下事实：
‘我们不能为限定常量赋值，但可以对其进行初始化’。

## 6. 什么是空语句，它在哪里使用？

向后参考：请参阅第 3.3.3.2 节，了解空语句的描述。

当语言结构的语法要求必须存在一条语句，但程序的逻辑不需要它时，会使用空语句。其用法将在下一个答案中说明。

## 7. 如何在 C 程序中不使用分号打印“Hello World”？

以下代码片段在不使用分号的情况下打印“Hello World”。

```
main()
{
   if(printf("Hello World"))
   {} // Null statement. Syntax of if statement requires a statement to be present but
   // the logic of the program does not require it. Hence, null statement is placed.
}
```

## 8. 什么是悬空 else 问题？编译器如何解决它，又如何避免它？

向后参考：请参阅第 3.3.3.4.1.1.4 节，了解本问题的答案。

## 9. 为什么以下代码片段在编译时会报错？

```
main()
{
   int a=1;
   if(a=1)
   printf("This is if body\n");
   printf("This statement does not belong to if body");
else
printf("This is else body");
}
```

给定的代码片段在编译时会给出‘Misplaced else 错误’。错误的根源可以通过查看 if-else 语句的语法来找到。if-else 语句的一般形式是：

```
if(expression) // <- if header
statement, // // if body
else // <- else clause
statement, // <- else body
```

应当注意，if 子句和 else 子句只能各关联一条语句。如果需要将多条语句与 if 子句或 else 子句关联，则必须创建一个包含这些简单语句的块。这个语句块，尽管包含多条简单语句，但会被视为一个单元，即一条语句，并可以与 if 子句或 else 子句关联。给定的代码片段被解释为：

```
main()
{
int a=1;
if(a==1)
printf("This is if body\n"); // <- Only this statement is associated with if clause
printf("This statement does not belong to if body"); // <- This statement is not in if body
else // <- Else clause is left without any matching if clause and this leads to error
printf("This is else body");
}
```

要消除此错误，请将两条简单语句合并为一个复合语句。修正后的代码如下：

```
main()
{
int a=1;
if(a==1) // <- Compound statement: It will be treated as a unit
{
printf("This is if body\n");
printf("This statement does not belong to if body");
}
else // <- Now the else clause is properly matched with if clause
printf("This is else body");
}
```

## 10. switch 语句的选择表达式可以是字符串吗？

不可以，switch 语句的选择表达式不能是字符串。switch 选择表达式和 case 标签必须是整型类型。因此，switch 语句只能用于整型数据类型（即字符和整数）的开关。请考虑以下程序片段：

```
main()
{
switch("Hello")
{
case "Hello":
printf("Hello");
case "Hi":
    printf("Hi");
}
}
```

在上述代码片段中，switch 选择表达式和 case 标签（以粗体显示）都是字符串。这是不允许的，因此代码在编译时会报错。

## 11. switch 语句可以有多个 default 标签吗？

不可以，switch 语句不能有多个 default 标签。在 switch 语句中，所有 case 标签必须唯一，且最多只能有一个 default 标签。存在多个 default 标签或重复的 case 标签会导致歧义，从而导致编译错误。

## 12. 为什么以下代码片段在编译时会报错？

```
main()
{
    int i=65;
    switch(i)
    {
    case 65:
        printf("This statement should get executed\n");
        break;
    case 'A':
        printf("'A' has ASCII code of 65, this statement should get executed\n");
        break;
    default:
        printf("Duplicate case labels lead to error\n");
    }
}
```

上述代码片段在编译时会给出 'Duplicate case in function main' 错误。这是因为在 C 语言中，整数和字符不被单独处理。字符在内部按其 ASCII 值存储。字符 'A' 的 ASCII 值为 65。因此，编写 case 'A': 相当于编写 case 65:。但是，case 标签 65 已经存在。不允许重复的 case 标签。因此，这会导致 'Duplicate case in function main' 错误。

## 13. 我们可以在 switch 语句体中使用 continue 语句，就像可以在其中使用 break 语句一样吗？

不可以，continue 语句只能出现在循环体中或作为循环体。switch 语句是分支语句，而不是循环语句。因此，continue 语句不能出现在 switch 语句体内。

## 14. switch 体中是否必须包含 case 标签或 default 标签的语句？如果 switch 体不包含任何 case 或 default 标签的语句，会发生编译错误吗？

switch 语句的一般形式是：

```
switch(expression) //<switch header statement>
//<switch body>
```

switch 体由一条语句组成。这条语句可以是空语句、表达式语句、带标签语句、流程控制语句、复合语句等。没有限制说只有带标签语句才能构成 switch 体。因此，switch 体中不强制要求有 case 标签或 default 标签的语句。以下不带任何 case 标签或 default 标签语句的 switch 语句用法是有效的：

- a. switch(expr); //<switch body is a null statement
- b. switch(expr) //<switch body consisting of two function call statements
- {
- printf("Two expression statements");
- printf("This is valid");
- }
- c. switch(expr) //<switch body has a labeled statement, but the labeled
- // statement is an identifier labeled statement and not a case labeled
- // or a default labeled statement
- {
- lab:
- printf("This is also valid");
- goto lab;
- }

## 15. 带 case 标签或 default 标签的语句可以存在于 switch 体之外吗？

不可以，带 case 标签的语句或 default 标签的语句只能出现在 switch 体内。将带 case 标签的语句或 default 标签的语句放在 switch 体之外会导致 'Case/ Default outside of switch' 编译错误。

## 16. 为什么以下代码片段在编译时会报错？

```
main()
{
int exp=2;
switch(exp)
{
case 1:
int j=2;
printf("The value of j in case 1 is %d\n",j);
case 2:
printf("The value of j in case 2 is %d\n",j);
}
}
```

此编译错误是由于与 case 或 default 标签关联的定义语句的放置位置不合法，除非它放在语句块内。定义语句必须放在语句块内，因为如果定义没有被包含在语句块内，则定义的标识符在 case 标签之间可见（即可以使用），但仅在定义所在的 case 标签被执行时才会被初始化。语句块的存在确保了名称在可见时始终被初始化。在给定的代码片段中，int j=2; 没有放在语句块内。因此，会发生编译错误。可以通过将 int j=2; 放在语句块内来消除此编译错误。

向前参考：可见性和作用域（第 8 章）。

## 17. 我尝试修正前一个问题中提到的代码中的问题。以下代码片段能否成功编译？

```
main()
{
int exp=2;
switch(exp)

