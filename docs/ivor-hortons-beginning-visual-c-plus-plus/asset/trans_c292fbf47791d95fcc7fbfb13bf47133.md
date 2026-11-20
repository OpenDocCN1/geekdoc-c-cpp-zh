

此示例应产生以下输出：

```
There are 6 punctuation characters in the string:
"It's chilly in here", the boy's mother said coldly.
^   ^   ^   ^   ^   ^
```

## 工作原理

首先，你创建一个包含要查找的字符和要搜索的字符串的数组：

```
array<wchar_t>^ punctuation = {L'.', L',', L'\'', L'!', L'?', L';', L':', L'-', L'(', L')', L'"'};
String^ sentence(L"It's chilly in here\", the boy's mother said coldly.");
```

请注意，必须使用转义序列来指定单引号字符，因为单引号是字符常量中的分隔符。你可以在字符常量中显式使用双引号，因为在这种情况下，它没有被解释为分隔符的风险。

接下来，你定义一个字符数组，其元素初始化为空格字符：

```
array<wchar_t>^ indicators = gcnew array<wchar_t>(sentence->Length, L' ');
```

该数组的元素数量与句子字符串中的字符数相同。你将在输出中使用此数组来标记句子字符串中标点符号出现的位置。每当找到标点符号时，只需将相应的数组元素更改为 '^'。请注意，数组规范后面花括号之间的单个初始化器可用于初始化数组中的所有元素。

搜索在 while 循环中进行：

```
while((index = sentence->IndexOfAny(punctuation, index)) > 0)
{
    indicators[index] = L'^';    // Set marker
    ++index;                     // Increment to next character
    ++count;                     // Increase the count
}
```

循环条件基本上与你在前面的代码片段中看到的相同。在循环体中，你将 indicators 数组中位置 index 处的元素更新为 "^" 字符，然后递增 index，为下一次迭代做好准备。当循环结束时，count 将包含找到的标点符号的数量，而 indicators 将在句子中找到此类字符的位置处包含 "^" 字符。

输出由以下语句生成：

```
Console::WriteLine(L"There are {0} punctuation characters in the string:",
                   count);
Console::WriteLine(L"{0}\n{1}", sentence, gcnew String(indicators));
```

第二条语句通过将数组传递给 String 类构造函数，在堆上从 indicators 数组创建一个新的 String 对象。类构造函数是一种在被调用时创建类对象的函数。当你开始定义自己的类时，你将了解更多关于构造函数的内容。

## 跟踪引用

跟踪引用提供了与本机 C++ 引用类似的功能，因为它代表了对 CLR 堆上某物的别名。你可以创建指向栈上值类型和垃圾回收堆上句柄的跟踪引用；跟踪引用本身始终在栈上创建。如果被引用的对象被垃圾回收器移动，跟踪引用会自动更新。

你使用 % 运算符定义跟踪引用。例如，以下是如何创建指向值类型的跟踪引用：

```
int value(10);
int% trackValue(value);
```

第二条语句将 trackValue 定义为指向在栈上创建的变量 value 的跟踪引用。你现在可以使用 trackValue 修改 value：

```
trackValue = 5;
Console::WriteLine(value);
```

因为 trackValue 是 value 的别名，第二条语句输出 5。

## 内部指针

虽然你不能对跟踪句柄中的地址进行算术运算，但 C++/CLI 确实提供了一种可以应用算术运算的指针形式，它称为内部指针，并使用关键字 interior_ptr 定义。内部指针中存储的地址在必要时可以由 CLR 垃圾回收自动更新。内部指针始终是函数局部的自动变量。

以下是如何定义包含数组中第一个元素地址的内部指针：

```
array<double>^ data = { 1.5, 3.5, 6.7, 4.2, 2.1 };
interior_ptr<double> pstart(&data[0]);
```

你在 interior_ptr 关键字后面的尖括号中指定内部指针所指向的对象类型。在这里的第二条语句中，你使用 & 运算符用数组中第一个元素的地址初始化指针，就像使用本机 C++ 指针一样。如果你不为内部指针提供初始值，它默认初始化为 nullptr。数组始终在 CLR 堆上分配，因此垃圾回收器可能会调整内部指针中包含的地址，这就是这种情况。

内部指针的类型规范存在约束。内部指针可以包含栈上值类对象的地址，或 CLR 堆上对象句柄的地址；它不能包含 CLR 堆上整个对象的地址。内部指针也可以指向本机类对象或本机指针。

你也可以使用内部指针来保存堆上对象的一部分的值类对象的地址，例如 CLR 数组的元素。这样，你可以创建一个可以存储指向 System::String 对象的跟踪句柄地址的内部指针，但不能创建一个用于存储 String 对象本身地址的内部指针。例如：

```
interior_ptr<String^> ptr1; // OK - pointer to a handle
interior_ptr<String^> ptr2; // Will not compile - pointer to a String object
```

你可以对本机 C++ 指针应用的所有算术运算，也都可以应用于内部指针。你可以递增和递减内部指针以更改它包含的地址，以引用下一个或前一个数据项。你还可以对内部指针进行整数值的加减运算并进行比较。让我们编写一个示例，执行其中一些操作。

## 试一试：创建和使用内部指针

此示例使用数值和字符串来演练内部指针：

![](img/285328c3dc38864544b261ce1963585c_286_0.png)

// Ex4_20.cpp : main project file.
// Creating and using interior pointers

#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
    // Access array elements through a pointer
    array<double>^ data = { 1.5, 3.5, 6.7, 4.2, 2.1 };
    interior_ptr<double> pstart(&data[0]);
    interior_ptr<double> pend(&data[data->Length - 1]);
    double sum = 0.0;
    while(pstart <= pend)
    {
        sum += *pstart++;
    }
    Console::WriteLine(L"Total of data array elements = {0}\n", sum);

    // Just to show we can - access strings through an interior pointer
    array<String^>^ strings = { L"Land ahoy!",
                                L"Splice the mainbrace!",
                                L"Shiver me timbers!",
                                L"Never throw into the wind!"
                              };

    for(interior_ptr<String^> ptrstrings = &strings[0] ;
        ptrstrings < &strings[0] + strings->Length ; ++ptrstrings)
        Console::WriteLine(*ptrstrings);
    return 0;
}

此示例的输出为：

```
Total of data array elements = 18
Land ahoy!
Splice the mainbrace!
Shiver me timbers!
Never throw into the wind!
```

## 工作原理

在创建 double 类型元素的数据数组后，你定义两个内部指针：

```
interior_ptr<double> pstart(&data[0]);
interior_ptr<double> pend(&data[data->Length - 1]);
```

第一条语句将 pstart 创建为指向 double 类型的指针，并用数组中第一个元素 data[0] 的地址对其进行初始化。内部指针 pend 用数组中最后一个元素 data[data->Length - 1] 的地址进行初始化。因为 data->Length 是数组中的元素数量，从该值减去 1 会产生最后一个元素的索引。

while 循环累加数组中元素的总和：

```
while(pstart <= pend)
  sum += *pstart++;
```

只要内部指针 pstart 包含的地址不大于 pend 中的地址，循环就会继续。你也可以将循环条件表示为 !(pstart > pend)。

在循环中，pstart 开始时包含第一个数组元素的地址。通过使用表达式 *pstart 解引用指针来获取第一个元素的值；将此结果添加到 sum。然后使用 ++ 运算符递增指针中的地址。在最后一次循环迭代中，pstart 包含最后一个元素的地址，这与 pend 包含的地址值相同。因此，递增 pstart 会使循环条件为假，因为 pstart 此时大于 pend。循环结束后，将输出 sum 的值，以便你可以确认 while 循环按预期工作。

接下来，你创建一个包含四个字符串的数组：

```
array<String^>^ strings = { L"Land ahoy!",
                            L"Splice the mainbrace!",
                            L"Shiver me timbers!",
                            L"Never throw into the wind!"
                          };
```

for 循环随后将每个字符串输出到命令行：

```
for(interior_ptr<String^> pstrings = &strings[0] ;
      pstrings < &strings[0] + strings->Length ; ++pstrings)
  Console::WriteLine(*pstrings);
```

