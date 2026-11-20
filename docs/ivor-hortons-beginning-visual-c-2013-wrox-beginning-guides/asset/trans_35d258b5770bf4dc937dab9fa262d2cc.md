

## 使用基于范围的 for 循环处理字符串

你可以使用基于范围的 for 循环来访问字符串中的字符：

```
char text[] { "Exit signs are on the way out." };
int count {};
cout << "The string contains the following characters: " << endl;
for (auto ch : text)
{
    ++count;
    cout << ch << " ";
}
cout << endl << "The string contains " << count << " characters." << endl;
```

该循环输出字符串的每个字符，包括末尾的空字符，并累计字符总数。计数中包含终止字符串的空字符，因此在输出前其值会减 1。

### 试一试：存储多个字符串

你可以使用二维数组来存储多个 C 风格字符串。你可以通过示例了解其工作原理：

```
// Ex4_05.cpp
// Storing strings in an array
#include <iostream>
#include <iomanip>
using std::cout;
using std::cin;
using std::endl;

int main()
{
   char stars[6][80] { "Robert Redford",
                       "Hopalong Cassidy",
                       "Lassie",
                       "Slim Pickens",
                       "Boris Karloff",
                       "Oliver Hardy"
                     };
   int dice {};
   cout << endl
       << "Pick a lucky star!"
       << " Enter a number between 1 and 6: ";
   cin >> dice;
   if(dice > 1 && dice <= 6) // Check input validity
      cout << endl << "Your lucky star is " << stars[dice - 1]; // Invalid input
   else
      cout << endl
      << "Sorry, you haven't got a lucky star.";
```

```
cout << endl;
return 0;
}
```

## 工作原理

除了其难以置信的固有娱乐价值之外，本示例的主要看点是 stars 数组的定义。它是一个 char 类型元素的二维数组，可容纳最多六个字符串，每个字符串最多可包含 80 个字符（包括终止空字符）。数组的初始化字符串用大括号括起来，并用逗号分隔。

以这种方式使用数组的一个缺点是几乎总会留下未使用的内存。所有字符串都少于 80 个字符，数组每一行中的多余元素都被浪费了。本章后面你将看到如何避免这种情况。

你可以通过省略数组的第一个维度来让编译器自行推断字符串的数量：

```
char stars[][80] = { "Robert Redford",
"Hopalong Cassidy",
"Lassie",
"Slim Pickens",
"Boris Karloff",
"Oliver Hardy"
};
```

这会导致编译器定义第一个维度以容纳初始化字符串。由于你有六个字符串，结果完全相同，但避免了出错的可能性。你不能同时省略两个数组维度。你只能省略数组的第一个维度。

当然，如果你确实省略了第一个数组维度，则需要更新其余代码来计算维度，而不是硬编码 6。_countof() 函数可以提供帮助。受影响的语句将如下所示：

```
cout << endl
<< "Pick a lucky star!"
<< "Enter a number between 1 and " << _countof(stars) << ": ";
cin >> dice;

if (dice >= 1 && dice <= _countof(stars)) // Check input validity
cout << endl // Output star name
<< "Your lucky star is " << stars[dice - 1];
else // Invalid input
cout << endl
<< "Sorry, you haven't got a lucky star.";
```

在 Ex4_05.cpp 中引用字符串进行输出时，你只需指定第一个索引值：

```
cout << endl
<< "Your lucky star is " << stars[dice - 1];
```

单个索引选择特定的 80 元素子数组，输出操作会显示直到终止空字符的内容。索引为 dice-1，因为 dice 的范围是 1 到 6，而索引值需要是 0 到 5。

## 间接数据访问

迄今为止你所接触的变量使你能够为可存储特定类型数据的内存位置命名。变量的内容要么来自外部源（例如键盘）的输入，要么从其他值计算得出。还有一种变量，它不存储你通常输入或计算的数据，但极大地扩展了程序的功能和灵活性。这种变量称为指针。

### 什么是指针？

你 PC 中的每个内存位置都有一个地址。地址为硬件引用该位置提供了手段。*指针* 是存储给定类型另一个变量地址的变量。指针和其他变量一样有指针名，还有一个指定其内容所引用变量类型的类型。请注意，指针变量的类型包括它是指针这一事实。一个能够存储包含 `int` 类型值的位置地址的指针变量，其类型为“指向 `int` 的指针”。

### 声明指针

指针的定义与普通变量类似，只是指针名前有一个星号，用于指示它是指针。例如，要定义类型为“指向 `long` 的指针”的指针 `pnumber`，可以使用以下语句：

```
long *pnumber;
```

此定义将星号写在类型名附近。如果需要，也可以写成：

```
long *pnumber;
```

编译器不会介意；但是，`pnumber` 的类型是“指向 `long` 的指针”，通常通过将星号放在类型名附近来表示。无论你选择哪种方式编写指针类型，都要保持一致。

你可以在同一语句中混合定义普通变量和指针。例如：

```
long* pnumber, number [99];
```

这定义了类型为“指向 `long` 的指针”的 `pnumber`，如前所述，还定义了类型为 `long` 的变量 `number`。总的来说，最好将指针与其他变量分开定义；否则，该语句可能会让人误解所定义变量的类型，尤其是当你倾向于将 * 紧邻类型名时。以下语句看起来肯定更清晰，将定义放在单独的行上可以让你为每个定义单独添加注释，从而使程序更易于阅读：

```
long number [99]; // Declaration and initialization of long variable
long *pnumber; // Declaration of variable of type pointer to long
```

使用以 p 开头的变量名来表示指针是一种常见约定。这使得更容易看出哪些变量是指针，从而使程序更易于理解。

让我们来看看这是如何工作的，不用担心它的用途。我很快就会讲到如何使用指针。假设你有一个包含值 99 的 `long` 变量 `number`，因为你在前面的代码中定义了它。你可以使用类型为“指向 long 的指针”的指针 pnumber 来存储 number 的地址。但是，如何获取变量的地址呢？

### 地址运算符

你需要的是地址运算符 &。这是一个一元运算符，用于获取变量的地址。它也被称为引用运算符，原因我将在本章后面讨论。要设置指针，可以编写以下赋值语句：

```
pnumber = &number; // Store address of number in pnumber
```

此操作的结果如图 4-4 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_186_0.png)

& 运算符获取任何变量的地址，但你需要一个适当类型的指针来存储它。例如，要存储 double 变量的地址，指针必须是 double* 类型，即“指向 double 的指针”。

### 使用指针

获取变量地址并将其存储在指针中固然很好，但真正有趣的是如何使用它。使用指针的基础是访问其所指向变量中的数据。你可以使用间接运算符 * 来完成此操作。

### 间接运算符

你使用间接运算符 * 来访问指针所指向变量的内容。“间接运算符”这一名称源于数据是间接访问的事实。它也被称为解引用运算符，访问指针所指向变量中数据的过程称为对指针进行解引用。

这个运算符的一个令人困惑之处在于，同一个符号 * 有几种不同的用途。它既是乘法运算符，也是间接运算符，还用于指针的定义。每次使用 * 时，编译器都可以根据上下文区分其含义。例如，当你乘以两个变量 a*b 时，该表达式除了乘法运算之外没有其他有意义的解释。

