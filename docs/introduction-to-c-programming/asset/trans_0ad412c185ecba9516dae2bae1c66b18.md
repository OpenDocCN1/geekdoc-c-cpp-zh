

使用这些运算符的赋值语句示例如下：

```
i = i + 2;
i += 2;
```

```
a = a + b - c;
a += b - c;
```

```
longvariablename = longvariablename * 5;
longvariablename *= 5;
```

在将这些运算符用于更复杂的表达式时，要非常小心它们的使用方式。运算符右侧的_expression_必须用括号括起来；在处理减法、乘法和除法等运算符时，这一点至关重要。你应该意识到，有些赋值语句组合无法使用这些新运算符进行简化。

```
x = x * (y + 1); // watch out!
x *= y + 1; // correct
```

```
x = x * y + 1; // cannot be converted
```

使用这些特殊的赋值运算符尝试以下练习：

鉴于以下变量声明和赋值，每个变量中将存储什么值？

```
int x=5, y=8, z=2;
```

```
x += 2;
x *= 5;
y -= 6;
z /= 2;
x %= 2;
```

```
x += z + 3;
x -= 5 - y;
z *= x + y;
y /= y - x;
x %= y / 2;
x += x + y + z;
```

以下常规赋值语句如何使用新的赋值运算符重写？（注意有些可能无法转换。）

```
x = x + 3;
a = a - b;
y = a + b * c;
x = x * (y + 5);
b = b / 5 + 2;
c = d + 2 + c;
x = x % 6;
```

## 第5部分 - 循环

在我们的介绍性讨论中，我们了解到所有程序都可以由三种特定的编程语言结构构建。

### 编程语言结构：

### 简单序列

### 条件（if/else）

### 重复/循环
(while, do, for)

循环使我们能够通过以下方式重复一系列指令：

- 预定义的次数
- 基于用户提供的信息确定的次数
- 基于计算结果的次数

> 将使用的具有相同含义的常见术语
> （指执行指示次数的操作）。
> >
> loop（循环） repeat（重复） repetition（重复）
> iterate（迭代） iteration（迭代）

## while 循环命令

我们将学习的C语言中第一个循环命令是while循环：

### while 循环语法：

```
while (expression) statement;
```

### while 循环语义：

只要表达式 != 0（真），语句就会继续执行。

语句将执行0次或多次。

如果循环内有多条语句，请使用块 { } 将语句括起来。

简单的while循环示例：

```
loopvar = 1;
while (loopvar < 20) loopvar++;
```

```
count = 1;
while (count < 10) {
  cout << count << endl;
  count++;
}
```

```
count = 1;
while (count <= 10)
  cout << count++ << endl;
```

```
cout << "Enter a number from 1 to 10: ";
cin >> num;
while (num < 1 || num > 10) {
  cout << "Out of range. Try again: ";
  cin >> num;
}
```

### whileLoopEx1.cpp

```
// while Loop Example 1

#include <iostream>

int main() {
    int counter, num, numValues;
    cout << "Loop Examples 1" << endl << endl;
    counter = 1;
    while (counter <= 10)
        cout << counter++ << endl;
    return 0;
}
```

### whileLoopEx2.cpp

```
// while Loop Example 2

#include <iostream>

int main() {
    int counter, num, numValues;
    cout << "Loop Examples 2" << endl << endl;
    counter = 0;
    while (counter < 10)
        cout << ++counter << endl;
    return 0;
}
```

我们还可以使用循环从用户那里获取一系列值。循环将极大地简化此过程，因为您不需要为每个值单独提示用户并获取它们。这种重复操作都可以在循环内处理，因此代码只需编写一次。

### whileLoopEx4.cpp

```cpp
// while Loop Example 4

#include <iostream>

int main() {
    int numEntered, // used to store each value
        numValues; // entered by the user
    // counter to count the current
    // number of values entered
    // by the user

    cout << "while Loop Example 4" << endl << endl;

    cout << "Please enter 5 values:" << endl << endl;

    // initiate counter to keep track of how many times
    // we've executed the loop
    numValues = 0;

    // start the loop...
    while (numValues < 5) {
        numValues++; // keep track of the values entered

        // prompt user for each value and include which
        // number it is in the prompt
        cout << "Enter value " << numValues << ": ";
        cin >> numEntered;

        cout << "Last value was: " << numEntered << endl;
    }

    return 0;
}
```

```cpp
// while Loop Example 5

// Prompt the user to specify how many double values they
// would like to enter, then get that number of values
// and add them together to form their sum.

#include <iostream>

int main() {
    int numValuesEnteredSoFar=0;
    int numValuesToEnter;
    double numEntered, sum;

    cout << "while Loop Example 5" << endl << endl;

    cout << "How many numbers would you like to enter? ";
    cin >> numValuesToEnter;

    sum = 0.0; // initializing accumulated sum

    // start the loop...
    while (numValuesEnteredSoFar < numValuesToEnter) {
        numValuesEnteredSoFar++; // keep track of the values entered

        // prompt user for each value and include which
        // number it is in the prompt
        cout << "Enter value " << numValuesEnteredSoFar << ": ";
        cin >> numEntered;

        sum = sum + numEntered;
    }

    cout << "The sum of the values entered was "
         << sum << endl;

    return 0;
}
```

最后这两个程序示例演示了开发一种非常常见且有用的循环形式（即计数循环）过程中的几个关键要素。计数循环实际上是遍历一系列值，这些值通常在程序本身中指定或由用户指定。

因此，计数循环用于重复一系列操作指定的次数。在此过程中，我们可以与用户交互，例如这些示例接受来自用户的值并对它们执行某些操作（例如将它们相加）。

在理解这种计数循环时，一个关键的编程技巧是为用户输入的每个值重复使用同一个变量。因为while循环将管理获取正确数量值的过程，我们只需要一个变量来存储用户的数据值，而不必为每个值定义和引用单独的变量。

如果我们想从用户那里获取大量值，定义单独的变量可能会很快变得乏味。使用循环且只使用一个变量，我们可以用很少的额外编码工作从用户那里获取大量值。

### 可以尝试作为单独练习的示例程序可能的修改：

- 编写一个while循环，显示-5到5的值，每次递增1。
- 编写一个while循环，显示10到30的值，每次递增2。
- 编写一个while循环，显示5到-50的值，每次递减1。
- 编写一个while循环，显示30到10的值，每次递减2。
- 编写一个while循环，显示-5到4的值，每次递增3。
- 编写一个while循环，显示10到30的值，每次递增5。
- 编写一个while循环，显示浮点值1.0到2.0，每次循环递增0.1。
- 提示用户并接受他想要显示的星号（*）数量，然后使用循环显示该数量的星号。
- 编写一个while循环，从10倒计时到0，然后显示消息"Liftoff!"。
- 编写一个while循环，提示用户输入五个浮点值。输入数字后，显示它们的和与平均值（请记住，求和可以在循环内进行）。

## 无限循环

创建循环时常见的一种可能产生灾难性后果的副产品是无限循环——基本上是一个永远不会终止的循环。在大多数情况下，无限循环是由程序算法中的错误引起的。

无限循环最常见于计数循环，因为计数器在每次循环迭代中没有被正确更改。例如：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
}
```

在这个简短的示例中，循环结构本身设置正确，但程序员忘记包含递增循环计数器count到下一个值的命令。这个简单疏忽的结果是输出页面上基本上永远显示一系列的1。它应该这样写：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
    count++;
}
```

可以包含计数器更改命令，但可能编码错误：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
    count--;
}
```

