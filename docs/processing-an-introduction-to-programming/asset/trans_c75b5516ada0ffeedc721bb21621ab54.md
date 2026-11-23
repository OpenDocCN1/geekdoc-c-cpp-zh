

```
while ( !(roll == 6) )
```

这意味着，只要掷出的数字*不*等于 6，循环体中的语句就会继续执行。这正是我们想要的！如果使用这个修改后的循环条件，我们的程序现在如下：

```
int roll;
roll = int( random(1, 7) );
println("First roll: " + roll);

while ( !(roll == 6) )
{
    roll = int( random(1, 7) );
    println("Roll again: " + roll);
}

println("Game over.");
```

运行此程序时，我们看到循环仍在重复，并且在掷出 6 时停止：

```
First roll: 5
Roll again: 4
Roll again: 1
Roll again: 3
Roll again: 6
Game Over!
```

如上例所示，在更直观地思考希望循环*停止*时机的情况下，您可以轻松使用逻辑非运算符 (!) 创建希望循环停止条件的逻辑*相反*（否定）形式，然后将其用作 *while* 语句的条件！

## 使用 do-while 语句进行重复

Processing 还支持另一种与 while 循环类似的循环结构：**do-while** 语句。

do-while 语句有时被称为**后测试**或**底部测试**循环，因为决定循环是否继续的条件是在循环体中的语句*已经*执行*之后*进行的。这意味着 do-while 循环体中的语句将*至少*执行一次。do-while 语句的基本形式是

```
do
{
    statement(s) to perform repeatedly
    as long as *condition* is true
}
while ( *condition* );
```

其中 _condition_ 是语句将重复执行的条件。
请注意，do-while 语句的*末尾*需要分号。
让我们再次回到我们的 RollWhile 程序。选择“文件” > “另存为”，并将此程序另存为 RollDoWhile。

![](img/d1536b76dc9068b304a24b0563beff53_326_0.png)

目前，我们的程序使用 while 语句来生成重复：

```
int roll;
roll = int( random(1, 7) );
println("First Roll: " + roll);

while (roll != 6)
{
  roll = int( random(1, 7) );
  println("Roll again: " + roll);
}

println("Game Over!");
```

要将程序中的 while 语句更改为 do-while 语句，可以进行以下更改：

```
int roll;
roll = int( random(1, 7) );
println("First Roll: " + roll);

do
{
  roll = int( random(1, 7) );
  println("Roll Again: " + roll);
}
while (roll != 6);

println("Game Over!");
```

但是，由于 do-while 语句创建的是后测试循环（底部测试循环），do-while 语句的主体始终至少执行一次。因此，我们不再需要像 while 语句开始之前那样，为单独的第一次掷骰子保留两条语句：

```
int roll;
roll = int( random(1, 7) );
println("First Roll: " + roll);
```

因此，我们可以将循环体内的控制台输出更改为简单的 "Roll"（而不是 "Roll again"）：

```
do
{
  roll = int( random(1, 7) );
  println("Roll again: " + roll );
}
while (roll != 6);
```

我们程序的 do-while 版本现在如下：

```
int roll;

do
{
  roll = int( random(1, 7) );
  println("Roll: " + roll);
}
while (roll != 6);

println("Game Over!");
```

运行此程序时，我们看到与 while 版本一样，此版本仍在模拟掷骰子，直到掷出 6 为止：

- Roll: 2
- Roll: 3
- Roll: 3
- Roll: 6
- Game Over!

在这种情况下，使用 do-while 语句实际上在某种程度上简化了我们的程序。

一般来说，do-while 语句的使用频率不如 while 语句高。但是，如本例所示，如果知道循环中的语句需要至少执行一次，do-while 语句有时是构建循环的更简单方法。

## 总结

在本章中，我们学习了重复这一重要原则：

- 我们学习了如何通过 while 语句循环来创建重复。
- 我们学习了避免无限循环的必要性。
- 我们学习到 while 语句可用于创建不定循环，该循环每次运行程序时重复的次数不同。
- 我们学习到 while 语句也可用于创建定循环（也称为计数循环），该循环每次运行程序时重复特定次数。
- 我们学习了逻辑非运算符 ( ! ) 以及如何使用此运算符创建使用停止条件的 while 循环。
- 我们学习了如何使用 do-while 语句。

重复是任何计算机编程语言中最强大的特性之一。

## 练习

- 1) 编写一个程序，执行以下操作：
  - a) 声明一个名为 age 的变量，用于存储整数。
  - b) 将 1 到 65 之间的随机整数赋值给 age。
  - c) 在控制台显示“age:”，后跟 age 的值。
  - d) 只要 age 的值为成人年龄（18 岁或以上），就继续选择和显示年龄的过程。
  - e) 在控制台中显示停止循环的非成年年龄值。

示例运行

```
age: 28
age: 20
age: 43
age: 56
age: 13
13 is not an adult age
```

- 2) 修改前一个程序，使得在 1 到 100 之间选择和显示年龄的过程重复，只要 age 的值小于或等于 90。

示例输出

```
56
63
26
30
28
21
39
96
96 is over 90
```

- 3) 编写一个程序，执行以下操作：
  - a) 声明一个名为 degrees 的变量，用于存储整数。
  - b) 将 degrees 初始化为 50。
  - c) 只要 degrees 的值小于 90，就继续执行以下操作：
    - i) 将 50 到 100 之间的随机整数赋值给 degrees。
    - ii) 在控制台显示 degrees 的值，后跟“degrees Fahrenheit”。
  - d) 显示 degrees 的最后一个值，后跟“degrees Fahrenheit is hot weather！”

示例运行

```
50 degrees Fahrenheit
50 degrees Fahrenheit
74 degrees Fahrenheit
91 degrees Fahrenheit
91 degrees Fahrenheit is hot weather!
```

- 4) 编写一个程序，执行以下操作：
  - a) 声明一个名为 amount 的变量，用于存储整数。
  - b) 声明一个名为 total 的变量，用于存储整数。
  - c) 将 total 初始化为零。
  - d) 只要 total 的值小于 20，就继续执行以下三个操作：
    - i) 将 1 到 5 之间的随机整数赋值给 amount。
    - ii) 在控制台显示“Amount:”，后跟 amount 的值。
    - iii) 将 amount 加到 total。
  - e) 在控制台显示“Total:”，后跟 total 的值。

示例运行

```
Amount: 1
Amount: 4
Amount: 1
Amount: 5
Amount: 2
Amount: 2
Amount: 3
Amount: 3
Amount: 3
Total: 21
```

- 5) 编写一个程序，执行以下操作：
  - a) 将画布大小设置为 300 像素乘以 300 像素。
  - b) 声明一个名为 diameter 的变量。
  - c) 将 diameter 初始化为零。
  - d) 只要 diameter 的值小于或等于 100，就继续执行以下操作：
    - i) 将 5 到 120 之间的值赋值给 diameter。
    - ii) 在控制台显示 diameter 的值。
    - iii) 如果 diameter 的值大于 100，则将填充颜色设置为黑色；否则，将填充颜色设置为白色。
    - iv) 在画布上的随机位置绘制一个圆，其直径等于 diameter 的值，使用以下语句：

```
ellipse(random(width), random(height), diameter,
diameter);
```

示例运行

- diameter: 40
- diameter: 19
- diameter: 47
- diameter: 110

![](img/d1536b76dc9068b304a24b0563beff53_331_0.png)

![](img/d1536b76dc9068b304a24b0563beff53_332_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 使用 for 语句创建计数循环

在计算机编程中，我们有时使用循环来计数。这种循环通常称为计数循环。

### 计数循环的用途

如本章所述，计数循环使我们能够执行两种主要任务。首先，计数循环使我们能够遍历一系列数字。例如，假设我们想要从 1 数到 10 并显示这些数字。如本章所述，我们可以使用计数循环来完成此类任务。其次，计数循环使我们能够重复执行一组指定次数的语句。例如，假设我们想要在控制台显示 20 次“Hello”。如本章所述，我们也可以使用计数循环来完成此类任务。

因此，使用计数循环有两个主要原因：

- 1) 遍历一系列数字
- 2) 重复执行某组语句特定次数。

### 计数循环的要求

创建计数循环时，必须满足三个最低要求：

- 1) 声明并初始化一个计数变量。
- 2) 定义一个使用此计数变量的循环条件。
- 3) 在循环内部，以这样的方式更改计数变量，使循环条件最终变为假，从而结束循环。

让我们通过一个计数循环示例来了解这三个要求。

