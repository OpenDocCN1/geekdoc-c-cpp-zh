

C++ 提供了一组简单的单目运算符，专门用于递增和递减变量。递增运算符是 ++，递减运算符是 --。以下语句使用 ++ 运算符递增 num

```
num++;
```

以下语句递减 num

```
num--;
```

> 注意：表达式 num++ 读作“num plus plus”，num-- 读作“num minus minus。”

迄今为止的示例都展示了以后缀模式使用的递增和递减运算符，这意味着运算符位于变量之后。这些运算符也可以在前缀模式下工作，即运算符位于变量名之前：

```
++num;
```

```
--num;
```

在后缀和前缀模式下，这些运算符都会给其操作数加 1 或减 1。程序 5-1 展示了它们的工作原理。

```
Program 5-1
1 // This program demonstrates the ++ and -- operators.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7   int num = 4; // num starts out with 4.
8
9   // Display the value in num.
10  cout << "The variable num is " << num << endl;
11  cout << "I will now increment num.\n\n";
12
13  // Use postfix ++ to increment num.
14  num++;
15  cout << "Now the variable num is " << num << endl;
16  cout << "I will increment num again.\n\n";
17
18  // Use prefix ++ to increment num.
19  ++num;
20  cout << "Now the variable num is " << num << endl;
21  cout << "I will now decrement num.\n\n";
22
23  // Use postfix -- to decrement num.
24  num--;
25  cout << "Now the variable num is " << num << endl;
26  cout << "I will decrement num again.\n\n";
27
28 // Use prefix -- to increment num.
29 --num;
30 cout << "Now the variable num is " << num << endl;
31 return 0;
32 }
```

### 程序输出

变量 num 是 4
我现在将递增 num。

现在变量 num 是 5
我将再次递增 num。

现在变量 num 是 6
我现在将递减 num。

现在变量 num 是 5
我将再次递减 num。

现在变量 num 是 4

## 后缀和前缀模式之间的区别

在程序 5-1 中使用的简单语句中，递增或递减运算符是以后缀还是前缀模式使用并不重要。然而，当这些运算符用于不仅仅执行递增或递减的语句时，这种区别就很重要了。例如，请看以下行：

```
num = 4;
cout << num++;
```

这个 cout 语句做了两件事：（1）显示 num 的值，（2）递增 num。但哪个先发生？如果先递增 num，cout 会显示一个不同的值，而如果最后递增 num，则会显示另一个值。答案取决于递增运算符的模式。

后缀模式会导致递增发生在变量的值在表达式中被使用之后。在示例中，cout 将显示 4，然后 num 将被递增到 5。然而，前缀模式会导致递增首先发生。在以下语句中，num 将被递增到 5，然后 cout 将显示 5：

```
num = 4;
cout << ++num;
```

程序 5-2 进一步说明了这些动态：

### 程序 5-2

```
1 // This program demonstrates the prefix and postfix
2 // modes of the increment and decrement operators.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    int num = 4;
9
10   cout << num << endl; // Displays 4
11   cout << num++ << endl; // Displays 4, then adds 1 to num
12   cout << num << endl; // Displays 5
13   cout << ++num << endl; // Adds 1 to num, then displays 6
14   cout << endl; // Displays a blank line
15
16   cout << num << endl; // Displays 6
17   cout << num-- << endl; // Displays 6, then subtracts 1 from num
18   cout << num << endl; // Displays 5
19   cout << --num << endl; // Subtracts 1 from num, then displays 4
20
21   return 0;
22 }
```

### 程序输出

```
4
4
5
6
6
6
5
4
```

让我们分析这个程序中的语句。在第 8 行，num 被初始化为值 4，因此第 10 行的 cout 语句显示 4。然后，第 11 行将表达式 num++ 发送到 cout。因为 ++ 运算符以后缀模式使用，所以值 4 首先被发送到 cout，然后 1 被加到 num，使其值变为 5。

当第 12 行执行时，num 将保持值 5，因此显示 5。然后，第 13 行将表达式 ++num 发送到 cout。因为 ++ 运算符以前缀模式使用，所以 1 首先被加到 num（使其变为 6），然后值 6 被发送到 cout。第 16 到 19 行也会发生同样的事件序列，只是使用的是 -- 运算符。

作为另一个示例，请看以下代码：

```
int x = 1;
int y;
y = x++; // Postfix increment
```

第一条语句定义变量 x（初始化为值 1），第二条语句定义变量 y。第三条语句做了两件事：

- 它将 x 的值赋给变量 y。
- 变量 x 被递增。

将存储在 y 中的值取决于递增发生的时间。因为 ++ 运算符以后缀模式使用，所以它在赋值发生后起作用。因此，这段代码将在 y 中存储 1。代码执行后，x 将包含 2。让我们看看相同的代码，但使用前缀模式的 ++ 运算符：

```
int x = 1;
int y;
y = ++x; // Prefix increment
```

在第三条语句中，++ 运算符以前缀模式使用，因此它在赋值发生前对变量 x 起作用。因此，这段代码将在 y 中存储 2。代码执行后，x 也将包含 2。

## 在数学表达式中使用 ++ 和 --

递增和递减运算符也可以用于数学表达式中的变量。请考虑以下程序片段：

```
a = 2;
b = 5;
c = a * b++;
cout << a << " " << b << " " << c;
```

在语句 c = a * b++ 中，c 被赋值为 a 乘以 b 的值，即 10。然后变量 b 被递增。cout 语句将显示

2 6 10

如果语句更改为

```
c = a * ++b;
```

变量 b 将在乘以 a 之前递增。在这种情况下，c 将被赋值为 2 乘以 6，因此 cout 语句将显示

2 6 12

你可以使用递增和递减运算符将大量操作封装在单个语句中，但不要过于花哨。你可能会尝试类似以下的操作，认为 c 将被赋值为 11：

```
a = 2;
b = 5;
c = ++(a * b); // Error!
```

但这个赋价语句根本无法工作，因为递增和递减运算符的操作数必须是左值。回顾第 2 章，左值标识内存中内容可以更改的位置。递增和递减运算符通常以变量作为操作数，但一般来说，任何可以放在 = 运算符左侧的东西都是合法的。

## 在关系表达式中使用 ++ 和 --

有时你会看到代码中在关系表达式中使用 ++ 和 -- 运算符。就像在数学表达式中一样，后缀和前缀模式之间的区别至关重要。请考虑以下程序片段：

```
x = 10;
if (x++ > 10)
    cout << "x is greater than 10.\n";
```

这个 if 语句中发生了两个操作：（1）测试 x 中的值以确定它是否大于 10，（2）递增 x。因为递增运算符以后缀模式使用，所以比较首先发生。由于 10 不大于 10，cout 语句不会执行。然而，如果更改递增运算符的模式，if 语句将比较 11 和 10，cout 语句将执行：

```
x = 10;
if (++x > 10)
    cout << "x is greater than 10.\n";
```

## 检查点

myprogramminglab www.myprogramminglab.com

## 5.1 以下程序片段将显示什么？

- A)
  ```
  x = 2;
  y = x++;
  cout << x << y;
  ```

- B)
  ```
  x = 2;
  y = ++x;
  cout << x << y;
  ```

- C)
  ```
  x = 2;
  y = 4;
  cout << x++ << --y;
  ```

- D)
  ```
  x = 2;
  y = 2 * x++;
  cout << x << y;
  ```

- E)
  ```
  x = 99;
  if (x++ < 100)
      cout << "It is true!\n";
  else
      cout << "It is false!\n";
  ```

- F)
  ```
  x = 0;
  if (++x)
      cout << "It is true!\n";
  else
      cout << "It is false!\n";
  ```

## 5.2 循环简介：while 循环

概念：循环是程序中重复执行的部分。

第 4 章介绍了控制结构的概念，控制结构指导程序的流程。循环是一种控制结构，它导致语句或一组语句重复执行。C++ 有三种循环控制结构：while 循环、do-while 循环和 for 循环。这些结构之间的区别在于它们如何控制重复。

视频笔记 while 循环

