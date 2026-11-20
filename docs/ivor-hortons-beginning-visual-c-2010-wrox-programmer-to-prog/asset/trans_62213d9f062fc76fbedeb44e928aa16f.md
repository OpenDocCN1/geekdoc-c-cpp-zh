

你也可以将 sizeof 运算符应用于类型名而非变量，在这种情况下，结果是该类型变量所占用的字节数。在这种情况下，类型名应括在括号中。例如，在执行语句后，

```
size_t long_size=sizeof(long);
```

变量 long_size 将被初始化为值 4。变量 long_size 被声明为 size_t 类型，以匹配 sizeof 运算符产生的值的类型。为 long_size 使用不同的整数类型可能会导致编译器发出警告消息。

## 试一试：使用 sizeof 运算符

你可以修改上一个示例以使用 sizeof 运算符，使代码能自动适应任意数量的可供选择的字符串值：

```
// Ex4_08.cpp
// Flexible array management using sizeof
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   char* pstr[] = { "Robert Redford",     // Initializing a pointer array
                    "Hopalong Cassidy",
                    "Lassie",
                    "Slim Pickens",
                    "Boris Karloff",
                    "Oliver Hardy" };
   char* pstart("Your lucky star is ");

   int count((sizeof pstr)/(sizeof pstr[0])); // Number of array elements

   int dice(0);

   cout << endl
        << "Pick a lucky star"
        << "Enter a number between 1 and " << count << ": ";
   cin >> dice;

   cout << endl;
   if(dice >= 1 && dice <= count)      // Check input validity
      cout << pstart << pstr[dice - 1]; // Output star name
   else
      cout << "Sorry, you haven't got a lucky star."; // Invalid input

   cout << endl;

   return 0;
}
```

## 工作原理

如你所见，示例中所需的更改非常简单。你只需计算指针数组 `pstr` 中的元素个数，并将结果存储在 `count` 中。然后，在所有之前将数组元素总数引用为 6 的地方，你只需使用变量 `count`。现在你可以向幸运星列表中添加更多名称，程序中受影响的所有内容都会自动调整。

## 常量指针和指向常量的指针

上一个示例中的数组 `pstr` 显然不打算在程序中被修改，所指向的字符串也不会被修改，变量 `count` 也不会被修改。最好确保这些内容不会在程序中被意外修改。你可以通过编写以下内容，非常轻松地保护变量 `count` 免受意外修改：

```
const int count = (sizeof pstr)/(sizeof pstr[0]);
```

然而，指针数组值得更仔细地检查。你像这样声明了该数组：

```
char* pstr[] = { "Robert Redford", // Initializing a pointer array
                 "Hopalong Cassidy",
                 "Lassie",
                 "Slim Pickens",
                 "Boris Karloff",
                 "Oliver Hardy"
               };
```

数组中的每个指针都用字符串字面量的地址进行初始化，例如“Robert Redford”、“Hopalong Cassidy”等等。字符串字面量的类型是“const char 数组”，因此你正在将 const 数组的地址存储在非 const 指针中。编译器允许我们使用字符串字面量来初始化 char* 数组的元素，原因是与现有代码保持向后兼容性。

如果你尝试使用如下语句修改字符数组：

```
*pstr[0] = "Stan Laurel";
```

程序无法编译。

如果你尝试使用如下语句将数组中的某个元素重新指向一个字符：

```
*pstr[0] = 'X';
```

程序可以编译，但在执行此语句时会崩溃。

你确实不希望出现意外行为，例如程序在运行时崩溃，而且你可以防止这种情况。编写声明的更好方法如下：

```
const char* pstr[] = {
    "Robert Redford",
    "Hopalong Cassidy",
    "Lassie",
    "Slim Pickens",
    "Boris Karloff",
    "Oliver Hardy"
};
```

在这种情况下，指针数组元素所指向字符串的 const 属性没有歧义。如果你现在尝试更改这些字符串，编译器会在编译时将其标记为错误。

然而，你仍然可以合法地编写以下语句：

```
pstr[0] = pstr[1];
```

那些本应获得雷德福先生的幸运儿反而会得到卡西迪先生，因为两个指针现在都指向同一个名字。请注意，这并不是更改指针数组元素所指向对象的值，而是更改存储在 `pstr[0]` 中的指针的值。因此，你也应该禁止这种更改，因为有些人可能认为好老霍皮可能没有罗伯特那样的性吸引力。你可以使用以下语句来实现：

```
// Array of constant pointers to constants
const char* const pstr[] = {
    "Robert Redford",
    "Hopalong Cassidy",
    "Lassie",
    "Slim Pickens",
    "Boris Karloff",
    "Oliver Hardy"
};
```

总结一下，你可以区分与 const、指针及其指向对象相关的三种情况：

- 指向常量对象的指针
- 指向对象的常量指针
- 指向常量对象的常量指针

在第一种情况中，所指向的对象不能被修改，但你可以将指针设置为指向其他内容：

```
const char* pstr("Some text");
```

在第二种情况中，指针中存储的地址不能更改，但所指向的对象可以更改：

```
char* const pstr("Some text");
```

最后，在第三种情况中，指针和所指向的对象都已定义为常量，因此两者都不能更改：

```
const char* const pstr("Some text");
```

> 注意 当然，所有这些都适用于指向任何类型的指针。这里使用指向 char 类型的指针纯粹是为了说明目的。一般来说，为了正确解释更复杂的类型，你只需从右到左阅读它们。类型 const char * 是指向 const 字符的指针，而类型 char * const 是指向字符的常量指针。

## 指针和数组

在某些情况下，数组名可以表现得像指针。在大多数情况下，如果你单独使用一维数组的名称，它会自动转换为指向数组第一个元素的指针。请注意，当数组名用作 sizeof 运算符的操作数时，情况并非如此。

如果你有以下声明，

```
double *pdata(nullptr);
double data[5];
```

你可以编写此赋值：

```
pdata = data; // Initialize pointer with the array address
```

这将数组 data 的第一个元素的地址赋给指针 pdata。单独使用数组名指的是数组的地址。如果你将数组名 data 与索引值一起使用，它指的是对应索引值的元素的内容。因此，如果你想将该元素的地址存储在指针中，必须使用取地址运算符：

```
pdata = &data[1];
```

在这里，指针 pdata 包含数组第二个元素的地址。

## 指针算术

你可以对指针执行算术运算。在算术方面，你仅限于加法和减法，但也可以对指针值进行比较以产生逻辑结果。指针算术隐式假设指针指向一个数组，并且算术操作是针对指针中包含的地址进行的。例如，对于指针 pdata，你可以使用以下语句将数组 data 的第三个元素的地址赋给指针：

```
pdata = &data[2];
```

在这种情况下，表达式 pdata+1 将引用 data[3] 的地址，即 data 数组的第四个元素，因此你可以通过编写以下语句使指针指向该元素：

```
pdata += 1; // Increment pdata to the next element
```

