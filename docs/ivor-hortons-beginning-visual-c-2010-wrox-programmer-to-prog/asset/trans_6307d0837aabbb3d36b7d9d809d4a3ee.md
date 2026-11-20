

```
String^ sentence(L"Hide, the cow's outside.");
int ePosition(sentence->IndexOf(L'e')); // Returns 3
int thePosition(sentence->IndexOf(L"the")); // Returns 6
```

第一次搜索是针对字母 'e'，第二次是针对单词 "the"。IndexOf() 函数返回的值在注释中有所指示。

更典型地，你会想要查找给定字符或子字符串的所有出现位置。IndexOf() 函数的另一个版本设计用于重复使用，以便你能够做到这一点。在这种情况下，你提供第二个参数，指定搜索开始的索引位置。以下是你可能以这种方式使用该函数的示例：

```
String^ words(L"wool wool sheep sheep wool wool wool");
String^ word(L"wool");
int index(0);
int count(0);
while ((index = words->IndexOf(word, index)) >= 0)
{
    index += word->Length;
    ++count;
}
Console::WriteLine(L"'{0}' was found {1} times in:\n{2}", word, count, words);
```

此片段统计 words 字符串中 "wool" 出现的次数。搜索操作出现在 while 循环条件中，结果存储在 index 中。只要 index 非负，循环就会继续；当 IndexOf() 返回 -1 时，循环结束。在循环体内，index 的值会增加 word 的长度，这会将索引位置移动到找到的 word 实例之后的字符，为下一次迭代的搜索做好准备。count 变量在循环内递增，因此当循环结束时，它已累计了 word 在 words 中出现的总次数。执行此片段将产生以下输出：

'wool' 在以下字符串中出现了 5 次：
wool wool sheep sheep wool wool wool

LastIndexOf() 函数与 IndexOf() 函数类似，区别在于它从字符串末尾或指定索引位置向后搜索。以下是如何使用 LastIndexOf() 函数来执行前一个片段所做的操作：

```
int index(words->Length - 1);
int count(0);
while (index >= 0 && (index = words->LastIndexOf(word, index)) >= 0)
{
    --index;
    ++count;
}
```

当 word 和 words 字符串与之前相同时，此片段产生相同的输出。

因为 LastIndexOf() 向后搜索，起始索引是字符串中的最后一个字符，即 words->Length-1。当找到 word 的一个出现位置时，你现在必须将 index 减 1，以便下一次向后搜索从当前 word 出现位置的前一个字符开始。如果 word 正好出现在 words 的开头——即索引位置 0——则将 index 减 1 会得到 -1，这不是 LastIndexOf() 函数的合法参数，因为搜索起始位置必须始终在字符串内部。循环条件中对 index 负值的额外检查可防止这种情况发生；如果 && 运算符的左操作数为 false，则不会对右操作数求值。

我要提到的最后一个搜索函数是 IndexOfAny()，它在字符串中搜索你作为参数提供的 array<wchar_t>^ 类型数组中任意字符的第一个出现位置。与 IndexOf() 函数类似，IndexOfAny() 函数也有从字符串开头或从指定索引位置开始搜索的版本。让我们尝试一个使用 IndexOfAny() 函数的完整工作示例。

## 试一试：搜索任意一组字符

此示例在字符串中搜索标点字符：

```
// Ex4_19.cpp : main project file.
// Searching for punctuation
#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
    array<wchar_t>^ punctuation = {L'"', L'\'', L'.', L',', L'!', L'?', L';', L':', L'(', L')'};
    String^ sentence(L"\"It's chilly in here,\" the boy's mother said coldly.\"");

    // Create array of space characters same length as sentence
    array<wchar_t>^ indicators(gcnew array<wchar_t>(sentence->Length)(L' '));

    int index(0);
    int count(0);    // Count of punctuation characters
    while((index = sentence->IndexOfAny(punctuation, index)) >= 0)
    {
        indicators[index] = L'^';
        ++index;    // Increment to next character
        ++count;    // Increase the count
    }
    Console::WriteLine(L"There are {0} punctuation characters in the string:", count);
    Console::WriteLine(L"\n{0}\n{1}", sentence, gcnew String(indicators));
    return 0;
}
```

此示例应产生以下输出：

```
There are 6 punctuation characters in the string:
"It's chilly in here", the boy's mother said coldly."
^ ^ ^ ^ ^ ^
```

### 工作原理

你首先创建一个包含要查找的字符和要搜索的字符串的数组：

```
array<wchar_t>^ punctuation = {L'"', L'\'', L'.', L',', L'!', L'?', L';', L':', L'(', L')'};
String^ sentence(L"\"It's chilly in here,\" the boy's mother said coldly.\"");
```

请注意，必须使用转义序列来指定单引号字符，因为单引号是字符常量中的分隔符。在此上下文中，字符常量中可以显式使用双引号，因为没有被解释为分隔符的风险。

接下来，你定义一个字符数组，其元素初始化为空格字符：

```
array<wchar_t>^ indicators(gcnew array<wchar_t>(sentence->Length)(L' '));
```

此数组的元素数量与 sentence 字符串中的字符数相同。你将在输出中使用此数组来标记标点字符在 sentence 字符串中出现的位置。每当找到标点字符时，只需将相应的数组元素更改为 '^'。请注意，数组规范后面花括号之间的单个初始化器可用于初始化数组中的所有元素。

搜索在 while 循环中进行：

```
while((index = sentence->IndexOfAny(punctuation, index)) >= 0)
{
   indicators[index] = L'^'; // Set marker
   ++index; // Increment to next character
   ++count; // Increase the count
}
```

循环条件与你在前面的代码片段中看到的基本相同。在循环体内，你将 indicators 数组中索引位置的元素更新为 '^' 字符，然后递增 index，为下一次迭代做好准备。当循环结束时，count 将包含找到的标点字符数量，而 indicators 将在 sentence 中找到此类字符的位置处包含 '^' 字符。

输出由以下语句生成：

```
Console::WriteLine(L"There are {0} punctuation characters in the string:",
   count);
Console::WriteLine(L"\n{0}\n{1}", sentence, gcnew String(indicators));
```

第二条语句通过将数组传递给 String 类构造函数，从 indicators 数组在堆上创建一个新的 String 对象。类构造函数是被调用时会创建类对象的函数。当你开始定义自己的类时，将了解更多关于构造函数的内容。

## 跟踪引用

跟踪引用提供与原生 C++ 引用类似的功能，因为它代表对 CLR 堆上某物的别名。你可以创建指向栈上值类型和垃圾回收堆上句柄的跟踪引用；跟踪引用本身始终在栈上创建。如果被引用的对象由垃圾回收器移动，跟踪引用会自动更新。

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

虽然不能对跟踪句柄中的地址进行算术运算，但 C++/CLI 确实提供了一种可用于执行算术运算的指针形式，它称为内部指针，并使用关键字 interior_ptr 定义。内部指针中存储的地址可在必要时由 CLR 垃圾回收自动更新。内部指针始终是函数局部的自动变量。

以下是如何定义包含数组第一个元素地址的内部指针：

```
array<double>^ data = {1.5, 3.5, 6.7, 4.2, 2.1};
interior_ptr<double> pstart(&data[0]);
```

你在 interior_ptr 关键字后面的尖括号中指定内部指针所指向的对象类型。在此处的第二条语句中，你使用 & 运算符用数组第一个元素的地址初始化指针，这与使用原生 C++ 指针的方式相同。如果不为内部指针提供初始值，它默认初始化为 nullptr。数组始终在 CLR 堆上分配，因此这是垃圾回收器可能会调整内部指针中包含的地址的情况。

内部指针的类型规范存在约束。内部指针可以包含栈上值类对象的地址，或 CLR 堆上对象句柄的地址；它不能包含 CLR 堆上整个对象的地址。内部指针也可以指向原生类对象或原生指针。

你还可以使用内部指针来保存堆上对象的一部分（例如 CLR 数组的元素）的值类对象的地址。这样，你可以创建一个内部指针

