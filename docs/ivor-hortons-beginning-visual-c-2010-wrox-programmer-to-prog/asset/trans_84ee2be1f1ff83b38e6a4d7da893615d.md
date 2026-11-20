

Console::WriteLine(L"She is {0}", her->Name);
Console::WriteLine(L"Her weight is {0:F2} kilograms.",
    her->weight.kilograms);
Console::WriteLine(L"Her height is {0} which is {1:F2} meters.",
    her->height, her->height.meters);

在第一条语句中，你使用表达式 her->Name 访问句柄 her 所引用对象的 Name 属性；执行此操作的结果是该属性 get() 方法返回的字符串句柄，因此其类型为 String*。

在第二条语句中，你使用表达式 her->weight.kilograms 访问句柄 her 所引用对象的 wt 字段的 kilograms 属性。该表达式中的 her->weight 部分返回 wt 字段的副本，并用于访问 kilograms 属性；因此，kilograms 属性的 get() 函数返回的值将成为 WriteLine() 函数第二个参数的值。

在第三条输出语句中，第二个参数是表达式 her->Height 的结果，该表达式返回 ht 的副本。为了以适合输出的形式生成此值，编译器会安排调用该对象的 ToString() 函数，因此该表达式等同于 her->Height.ToString()，事实上，如果你愿意，可以这样写。WriteLine() 函数的第三个参数是 Person 对象 her 的 height 属性所返回的 Height 对象的 meters 属性。

最后三条输出语句以类似于另一个对象的方式输出关于 him 对象的信息。在此情况下，重量是通过对 him 对象中 wt 字段的 ToString() 函数进行隐式调用生成的。

## 定义索引属性

索引属性是类中的一组属性值，你可以使用方括号之间的索引来访问它们，就像访问数组元素一样。你已经对字符串使用过索引属性，因为 String 类将字符串中的字符作为索引属性提供出来。如你所见，如果 str 是 String 对象的句柄，那么表达式 str[4] 访问第五个索引属性值，它对应字符串中的第五个字符。通过在引用对象的变量名后放置方括号中的索引来访问的属性，这是默认索引属性的一个示例。带有属性名称的索引属性被称为命名索引属性。

下面是一个包含默认索引属性的类：

```cpp
ref class Name
{
private:
    array<String^>^ Names;        // Stores names as array elements

public:
    Name(...array<String^>^ names) : Names(names) { }

    // Indexed property to return any name
    property String^ default[int]
    {
        // Retrieve indexed property value
        String^ get(int index)
        {
            if (index > Names->Length)
                throw gcnew Exception(L"Index out of range");
            return Names[index];
        }
    }
}
```

Name 类的设计思路是将一个人的姓名存储为单个名称的数组。构造函数接受任意数量的 String^ 类型参数，这些参数随后存储在 Names 字段中，因此 Name 对象可以容纳任意数量的名称。

此处的索引属性是默认索引属性，因为名称由 default 关键字指定。如果你在此处的属性规范中提供一个常规名称，它将是一个命名索引属性。default 关键字后面的方括号表明它确实是一个索引属性，方括号中封闭的类型（在此例中为 int）是在检索属性值时要使用的索引值的类型。索引的类型不必是数值类型，并且你可以拥有多个索引参数来访问索引属性值。

对于由单个索引访问的索引属性，get() 函数必须有一个指定索引的参数，该参数的类型必须与属性名后方方括号中出现的类型相同。此类索引属性的 set() 函数必须有两个参数：第一个参数是索引，第二个参数是要为第一个参数对应的属性设置的新值。

让我们看看索引属性在实际中的行为。

### 试一试：使用默认索引属性

下面是一个使用 Name 类略扩展版本的示例：

```cpp
// Ex7_17.cpp : main project file.
// Defining and using default indexed properties
#include "stdafx.h"

using namespace System;

ref class Name
{
private:
    array<String^>^ Names;

public:
    Name(...array<String^>^ names) : Names(names) { }

    // Scalar property specifying number of names
    property int NameCount
    {
        int get() { return Names->Length; }
    }

    // Indexed property to return names
    property String^ default[int]
    {
        String^ get(int index)
        {
            if (index >= Names->Length)
                throw gcnew Exception("Index out of range");
            return Names[index];
        }
    }
}

int main(array<System::String ^> ^args)
{
    Name^ myName = gcnew Name(L"Ebenezer", L"Isaiah", L"Ezra",
        L"Inigo", L"Whelkwhistle");

    // List the names
    for (int i = 0 ; i < myName->NameCount ; i++)
        Console::WriteLine(L"Name {0} is {1}", i + 1, myName[i]);

    return 0;
}
```

此示例生成以下输出：

```
Name 1 is Ebenezer
Name 2 is Isaiah
Name 3 is Ezra
Name 4 is Inigo
Name 5 is Whelkwhistle
```

### 工作原理

示例中的 Name 类基本上与上一节中的相同，但添加了一个名为 NameCount 的标量属性，用于返回 Name 对象中的名称数量。在 main() 中，你首先创建一个包含五个名称的 Name 对象：

```cpp
Name^ myName = gcnew Name(L"Ebenezer", L"Isaiah", L"Ezra", L"Inigo", L"Whelkwhistle");
```

Name 类中构造函数的参数列表以省略号开头，因此它接受任意数量的参数。调用时提供的参数将存储在 names 数组的元素中，因此用 names 初始化 Names 字段会使 Names 引用 names 数组。在上一条语句中，你向构造函数提供了五个参数，因此 myName 引用的对象中的 Names 字段是一个包含五个元素的数组。

你在 for 循环中访问 myName 的属性以列出对象包含的名称：

```cpp
for (int i = 0 ; i < myName->NameCount ; i++)
    Console::WriteLine(L"{0} is {1}", i + 1, myName[i]);
```

你使用 NameCount 属性值来控制 for 循环。如果没有此属性，你将不知道要列出多少个名称。在循环中，WriteLine() 函数的最后一个参数访问第 i 个索引属性。如你所见，访问默认索引属性只需在 myName 变量名后放置方括号中的索引值。输出表明索引属性按预期工作。

索引属性是只读的，因为 Name 类仅为该属性包含 get() 函数。要允许更改属性，你可以像这样为默认索引属性添加 set() 函数的定义：

```cpp
ref class Name
{
    // Code as before...

    // Indexed property to return names
    property String^ default[int]
    {
        String^ get(int index)
        {
            if (index >= Names->Length)
                throw gcnew Exception(L"Index out of range");
            return Names[index];
        }

        void set(int index, String^ name)
        {
            if (index >= Names->Length)
                throw gcnew Exception(L"Index out of range");
            Names[index] = name;
        }
    }
};
```

现在你可以通过在 main() 中添加一条语句来设置最后一个索引属性值，从而使用设置索引属性的功能：

```cpp
Name^ myName = gcnew Name(L"Ebenezer", L"Isaiah", L"Ezra",
                            L"Inigo", L"Wilhelmwhistle");

myName[myName->NameCount - 1] = L"Oberwurst"; // Change last indexed property

// List the names
```

