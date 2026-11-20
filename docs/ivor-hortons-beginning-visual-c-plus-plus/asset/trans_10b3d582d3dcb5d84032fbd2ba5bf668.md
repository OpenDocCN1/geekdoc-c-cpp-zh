

这条语句对 samples 数组中从索引位置 2 开始的三个元素进行排序。执行这些语句后，数组中的元素将具有以下值：

```
27 3 11 18 54 2 16
```

如果你查阅文档，可以找到 Sort() 函数的几个其他版本，但我将介绍另一个特别有用的版本。此版本假设你有两个关联数组，其中第一个数组的元素代表第二个数组中对应元素的键。例如，你可以在一个数组中存储人员姓名，在第二个数组中存储这些人的体重。Sort() 函数将按升序对姓名数组进行排序，并重新排列体重数组的元素，使体重仍然与相应的人员匹配。让我们通过一个示例来尝试一下。

## 试一试：对两个关联数组进行排序

此示例创建一个姓名数组，并将每个人的体重存储在第二个数组的相应元素中。然后它在单个操作中对两个数组进行排序。

![](img/285328c3dc38864544b261ce1963585c_264_0.png)

```cpp
// Ex14_14.cpp : main project file.
// Sorting an array of keys(the names) and an array of objects(the weights)

#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
	array<String^>^ names = { "Jill", "Ted", "Mary", "Eve", "Bill", "Al"};
	array<int>^ weights = { 103, 168, 115, 180, 176 };

	Array::Sort( names,weights );		// Sort the arrays
	for each(String^ name in names)		// Output the names
		Console::Write(L"{0, 10}", name);
	Console::WriteLine();

	for each(int weight in weights)		// Output the weights
		Console::Write(L"{0, 10}", weight);
	Console::WriteLine();
	return 0;
}
```

代码片段 Ex14_14.cpp

此程序的输出为：

| Al | Bill | Eve | Jill | Mary | Ted |
|---|---|---|---|---|---|
| 176 | 180 | 115 | 103 | 128 | 168 |

## 工作原理

weights 数组中的值对应于 names 数组中相同索引位置的人员的体重。此处调用的 Sort() 函数使用第一个数组参数（在此示例中为 names）来确定两个数组的顺序，从而对两个数组进行排序。从输出可以看出，排序后，每个人的正确体重仍然记录在 weights 数组的相应元素中。

## 搜索一维数组

Array 类提供用于搜索一维数组元素的函数。BinarySearch() 函数的版本使用二分查找算法，在整个数组或给定元素范围内查找给定元素的索引位置。二分查找算法要求元素已排序才能工作，因此在搜索数组之前，需要先对元素进行排序。

搜索整个数组的方法如下：

```cpp
array<int>^ values = { 23, 45, 68, 94, 123, 127, 150, 203, 299 };
int toBeFound(127);
int position = Array::BinarySearch(values, toBeFound);
if(position < 0)
    Console::WriteLine(L"{0} was not found.", toBeFound);
else
    Console::WriteLine(L"{0} was found at index position {1}.", toBeFound, position);
```

要查找的值存储在 toBeFound 变量中。传递给 BinarySearch() 函数的第一个参数是要搜索的数组的句柄，第二个参数指定要查找的内容。搜索结果由 BinarySearch() 函数作为 int 类型的值返回。如果函数的第二个参数在第一个参数指定的数组中找到，则返回其索引位置；否则返回负整数。因此，必须测试返回的值，以确定是否找到了搜索目标。

由于 values 数组中的值已经是升序排列，因此在搜索之前无需对数组进行排序。此代码片段将产生以下输出：

127 在索引位置 5 处找到。

要搜索数组中给定范围的元素，请使用接受四个参数的 BinarySearch() 函数版本。第一个参数是要搜索的数组的句柄，第二个参数是搜索应开始的元素的索引位置，第三个参数是要搜索的元素数量，第四个参数是要查找的内容。使用方法如下：

使用方法如下：

```cpp
array<int>^ values = { 23, 45, 68, 94, 123, 127, 150, 203, 299 };
int toBeFound(127);
int position = Array::BinarySearch(values, 3, 6, toBeFound);
```

此操作从 values 数组的第四个元素搜索到最后一个元素。与之前的 BinarySearch() 版本一样，该函数返回找到的索引位置，如果搜索失败则返回负整数。

让我们尝试一个搜索示例。

## 试一试：搜索数组

这是前一个示例的变体，添加了搜索操作：

![](img/285328c3dc38864544b261ce1963585c_266_0.png)

```cpp
// Ex4_15.cpp : main project file.
// Searching an array
#include "stdafx.h"
using namespace System;
int main(array<System::String ^> ^args)
{
   array<String^>^ names = { "Bill", "Eve", "Al", "Fred", "Bill",
                             "Al", "Ed", "Joe", "Dan", "Jean"};
   array<int>^ weights = { 103, 168, 128, 115, 180,
                           176, 209, 98, 190, 130 };
   array<String^>^ toBeFound = { "Bill", "Eve", "Al", "Fred"};
   Array::Sort( names, weights ); // Sort the arrays
   int result(0); // Stores search result
   for each(String^ name in toBeFound) // Search to find weights
   {
      result = Array::BinarySearch(names, name); // Search names array
      if(result < 0) // Check the result
         Console::WriteLine(L"{0} was not found.", name);
      else
         Console::WriteLine(L"{0} weighs {1} lbs.", name, weights[result]);
   }
   return 0;
}
```

代码片段 Ex4_15.cpp

此程序产生以下输出：

Bill 体重 180 磅。
Eve 体重 115 磅。
Al 体重 176 磅。
未找到 Fred。

## 工作原理

你创建两个关联数组——一个姓名数组和一个对应的以磅为单位的体重数组。你还创建了 toBeFound 数组，其中包含你想了解其体重的人员姓名。

你使用 names 数组来确定顺序，对 names 和 weights 数组进行排序。然后，你使用 for each 循环，在 names 数组中搜索 toBeFound 数组中的每个姓名。循环变量 name 依次被分配 toBeFound 数组中的每个姓名。在循环内，你使用以下语句搜索当前姓名：

```cpp
result = Array::BinarySearch(names, name); // Search names array
```

这将返回 names 中包含 name 的元素的索引，如果未找到 name，则返回负整数。然后，你测试结果并在 if 语句中生成输出：

```cpp
if(result<0)
    Console::WriteLine(L"{0} was not found.", name); // Check the result
else
    Console::WriteLine(L"{0} weighs {1} lbs.", name, weights[result]);
```

由于 weights 数组的顺序由 names 数组的顺序决定，你可以使用 result（即在 names 数组中找到 name 的索引位置）来索引 weights 数组。从输出可以看出，“Fred”未在 names 数组中找到。

当二分查找操作失败时，返回的值不仅仅是任意负值。实际上，它是大于你要查找的对象的第一个元素的索引位置的按位补码，或者如果没有元素大于所查找的对象，则是数组 Length 属性的按位补码。知晓这一点，你可以使用 BinarySearch() 函数来确定应在数组中的哪个位置插入新对象，同时仍保持元素顺序。假设你想在 names 数组中插入“Fred”。你可以使用以下语句找到应插入的索引位置：

```cpp
array<String^>^ names = { "Jill", "Ted", "Mary", "Eve", "Bill",
                         "Al", "Ned", "Zoe", "Dan", "Jean"};
Array::Sort(names);
String^ name = L"Fred";
int position = Array::BinarySearch(names, name);
if(position<0) // If it is negative
    position = ~position; // flip the bits to get the insert index
```

如果搜索结果为负，则翻转所有位将给出应插入新姓名的索引位置。如果结果为正，则位将给出新姓名与此位置姓名相同的索引位置，你可以直接使用结果作为新位置。

现在，你可以将 names 数组复制到一个多一个元素的新数组中，并使用 position 值在适当位置插入 name：

```cpp
array<String^>^ newNames = gcnew array<String^>(names->Length+1);
// Copy elements from names to newNames
for(int i = 0 ; i<position ; i++)
    newNames[i] = names[i];
newNames[position] = name; // Copy the new element
if(position<names->Length) // If any elements remain in
    for(int i = position ; i<names->Length ; i++) // names
        newNames[i+1] = names[i]; // copy them to newNames
```

