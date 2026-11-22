

![](img/c847567204fa5bd1eb37c1263c328704_107_0.png)

图 3.35. 程序输出屏幕。

解释：在变量 max 中我们存储了三个数中的最大值，在变量 min 中我们存储了三个数中的最小值。mid 是通过从 a、b、c 的和中减去 (min + max) 计算得出的，即 (a + b + c)。

## 5. switch-case 语句

switch-case 语句可用于替换 else-if 链结构。其一般语法如下：

```
switch(expression)
{
    case choice1 :
        statements;
        break;
    case choice2 :
        statements;
        break;
    case choice3 :
        statements;
        break;
    ....................;
    default :
        ....................;
}
```

表达式可以是任何整型或字符型，其结果只能是字符或整数。选项 1、选项 2 和选项 n 是我们要与表达式进行测试的可能值。如果选项 1 到选项 n 中的任何值都与表达式的值不匹配，则执行 default 情况。

### switch-case 语句的一些要点

- switch 语句是一个多分支语句。
- 如果有多个选项可供选择，这种结构化选择很有用。
- switch 语句求值表达式，然后在 case 常量中查找其值。
- 如果值与 case 常量匹配，则执行该特定 case 语句。否则执行 default。
- switch、case 和 default 是保留关键字。
- switch() 中使用的 break 语句将控制权传递到 switch() 块之外。如果错误地未给出 break 语句，则随后的所有 case 都将被执行。

/*PROG 3.35 DEMO OF SWITCH-CASE VER 1*/
#include<iostream.h>
void main( )
{
int num;
cout<<"Enter 0,1 or 2\n";
cin>>num;
switch(num)
{
case 0 :
cout<<"U entered zero\n";
break;
case 1 :
cout<<"U entered one\n";
break;
case 2 :
cout<<"U entered two\n";
break;
default :
cout<<"other than 0,1 or 2\n";
}
}
输出：
请输入 0、1 或 2
1
您输入了 1

![](img/c847567204fa5bd1eb37c1263c328704_108_0.png)

图 3.36. 程序输出屏幕。

解释：要检查的条件放在括号内的 `switch` 中。使用 `case` 语句列出要检查条件的不同值。在第一个 `case` 中，值与 0 进行比较。这类似于编写 `if(num == 0)`。`case` 后面的冒号 : 会被执行。同样，如果 `num` 的值为零，则第一个 case 匹配，该 `case` 下的所有语句都会被执行。同样，如果 `num` 的值为 1，则第二个 `case` 会被执行，其余 `case` 语句也是如此。需要一个 `break` 语句来忽略其余的 `case` 语句，并在找到匹配项时退出 `switch` 块。如果没有任何 `case` 匹配，则执行 `default`。编写 `default` 是可选的。

/*PROG 3.36 DEMO OF SWITCH-CASE VER 2*/
#include<iostream.h>
void main()
{
 int num;
 cout<<"Enter 0,1 or 2\n";
 cin>>num;
 switch(num)
 {
 case 0 : cout<<"U entered zero\n";
 break;
 case 1 : cout<<"U entered one\n";
 case 2 : cout<<"U entered two\n";
 break;
 default :cout<<"Other than 0,1 or 2\n";
 }
}
输出：
请输入 0、1 或 2
2
您输入了 2

![](img/c847567204fa5bd1eb37c1263c328704_109_0.png)

图 3.37. 程序输出屏幕。

解释：`case` 1 中没有 `break` 语句，`case` 2 被假设为真，因此产生该输出。事实上，由于第二个 `case` 中没有 `break` 语句，其余语句被视为第二个 `case` 的一部分，直到找到 `break` 为止。`case` 2 中的 `break` 导致控制权退出 switch。即使 case 2 中没有 break，default 也会被执行。

/*PROG 3.37 TO CHECK GIVEN CHARACTER IS VOWEL OR NOT USING SWITCH CASE VER 3*/

#include <iostream.h>
#include <ctype.h>

void main( )
{
    char ch;
    cout << "Enter any character \n";
    cin >> ch;
    ch=tolower(ch);
    switch(ch)
    {
    default :
        cout << "Not a vowel\n";
        break;
    case 'a' :
    case 'e' :
    case 'i' :
    case 'o' :
    case 'u' :
        cout << "It's a vowel\n";
    }
}
输出：
请输入任意字符
e
它是元音

![](img/c847567204fa5bd1eb37c1263c328704_110_0.png)

图 3.38. 程序输出屏幕。

解释：我们使用了内置函数 tolower 将字符从大写转换为小写。然后将其存回 ch 中。需要包含头文件 ctype.h。现在，无论您以大写还是小写输入元音，它都以小写形式传递到 switch 块中，用于检查 ch 是否为五个元音中的任何一个。

## 3.6 使用 goto 进行无条件分支

goto 语句用于将程序控制权从一个点转移到另一个点。事实上，它使程序控制权跳转到由标签指定的语句。使用 goto 进行这种无条件控制转移称为分支。标签必须位于使用 goto 的同一函数中。goto 语句的一般语法如下：

```
goto label;
```

我们通过一个程序来理解 goto 的用法。

/*PROG 3.38 DEMO OF GOTO VER 1*/
#include<iostream.h>
#include<math.h>
void main( )
{
int x;
start :
cout << "Enter +ve number\n";
cin >> x;
if(x<0)
goto start;
cout << "sqrt of number is" << sqrt(x) << endl;
}
输出：
请输入正数
-30
请输入正数
40
数字的平方根是 6.32456

![](img/c847567204fa5bd1eb37c1263c328704_111_0.png)

图 3.39. 程序输出屏幕。

解释：start : 被称为标签。start 是标签名称，后面必须跟一个冒号 :。任何有效的标识符名称都可以作为标签名称。当输入负数且 if 条件返回真时，控制权使用 goto start; 语句转移回 start。在程序中，跳转是向后的，控制权被转移到 goto start; 语句之前，因此是向后跳跃。如果它在 goto start; 之后，则是向前跳跃。

/*PROG 3.39 LOOP CREATION USING GOTO STATEMENT*/
#include<iostream.h>
void main( )
{
int n=0;
cout<<"Loop starts\n";
loop :
n++;
cout<<"n="<<n<<endl;
if(n<5)
goto loop;
cout<<"Loop Ends\n";
}
输出：
循环开始
n=1
n=2
n=3
n=4
n=5
循环结束

![](img/c847567204fa5bd1eb37c1263c328704_112_0.png)

图 3.40. 程序输出屏幕。

解释：n 的初始值为 0。在标签 loop 处递增，然后打印。使用 if 将 n 的值与 5 进行比较。如果 n<5，则控制权转移回 loop 标签，即同一组代码重复执行有限次数（此处为 5 次）。这就是我们使用 goto 和 if 实现的循环。

## 3.7 循环简介

循环是一组语句重复执行有限或无限次数的过程。C 通过提供三种不同类型的循环来执行循环。循环也可以称为迭代或重复的同义词。循环是几乎所有编程语言（如 C、C++、java、VB、C#、Delphi 等）中最重要的部分。

在实际生活中，我们可以看到许多示例，其中需要执行一些重复性任务，例如计算班级学生的平均分、查找一组员工的最高工资、计数等。

循环是一组语句，在满足特定条件之前反复执行。C 提供三种循环来执行重复操作。

- 1. while
- 2. for
- 3. do-while

使用任何类型的循环时，需要执行三件事：

- 循环控制变量及其初始化。
- 控制循环的条件。
- 控制变量的递增/递减。

### 3.7.1 while 循环

while 循环的语法很简单：

```
while (condition)
{
    Statements;
    Statements;
    ............;
}
```

{ } 内的语句称为 while 循环的循环体。如果没有花括号，则 while 后面的第一个语句构成 while 循环的循环体。循环体内的所有语句会重复执行，直到 while 括号中指定的条件满足为止。一旦条件变为假，则跳过循环体，控制权转移到循环外的下一条语句。while 后面不应有分号。我们将看到如果这样做会发生什么。

