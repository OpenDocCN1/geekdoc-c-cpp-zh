

```cpp
//************************************************************
template<class ItemType>
bool GList<ItemType>::IsEmpty() const
{
    return (length == 0);
}
//************************************************************
template<class ItemType>
bool GList<ItemType>::IsFull() const
{
    return (length == MAX_LENGTH);
}
//************************************************************
template<class ItemType>
int GList<ItemType>::GetLength() const
{
    return length;
}
//************************************************************
template<class ItemType>
void GList<ItemType>::Insert(const ItemType& item)
{
    data[length] = item;
    length++;
}
//************************************************************
template<class ItemType>
void GList<ItemType>::Delete(const ItemType& item)
{
    int index = 0;
    while (index < length && item != data[index])
        index++;
    if (index < length)
    {
        data[index] = data[length-1];
        length--;
    }
}
//************************************************************
```

```cpp
template<class ItemType>
bool GList<ItemType>::IsThere(const ItemType& item) const
{
    int index = 0;
    while (index < length && item != data[index])
        index++;
    return (index < length);
}

///////////////////////////////////////////////////////////

template<class ItemType>
void GList<ItemType>::ResetList()
{
    currentPos = 0;
}

///////////////////////////////////////////////////////////

template<class ItemType>
bool GList<ItemType>::HasNext() const
{
    return (currentPos != length);
}

///////////////////////////////////////////////////////////

template<class ItemType>
ItemType GList<ItemType>::GetNextItem()
{
    ItemType item;
    item = data[currentPos];
    currentPos++;
    return item;
}
```

这里是我们在第 13 章中用于测试 **List** 类的同一个驱动程序。运行 **GList** 而非 **List** 所需的更改已加阴影标记。（是的，只需更改两行。）由于输出与第 13 章相同，此处不再重复。

```cpp
//********************************************************
// This program inputs one month's temperature readings from a file,
// stores unique readings in a list, prints the list, removes a value
// of 200, and prints the resulting list.
//********************************************************
#include <fstream>      // For file I/O
#include "GList.h"      // For List class
#include <iostream>
using namespace std;

int main()
{
    GList<int> temps; // List of temperature readings
    int oneTemp; // One temperature reading
    ifstream inData; // File of temperature readings
    ofstream outData; // Output file

    inData.open("temps.dat");
    if (!inData)
    {
        outData << "Can't open file temps.dat" << endl;
        return 1;
    }

    outData.open("temps.ans");

    inData >> oneTemp; // Get a temperature
    while (inData && !temps.IsFull())
    {
        if (temps.IsThere(oneTemp))
            temps.Insert(oneTemp);
        inData >> oneTemp;
    }

    // Output original list
    // Set up for an iteration
    outData << "No. of unique readings: " << temps.GetLength() << endl;
    while (temps.HasNext())
    {
        oneTemp = temps.GetNextItem();
        outData << oneTemp << endl;
    }

    temps.Delete(200); // Remove 200 if there; cannot be more than one
    temps.ResetList();
    outData << "Readings without value of 200. " << endl;
    while (temps.HasNext())
    {
        oneTemp = temps.GetNextItem();
        outData << oneTemp << endl;
    }

    inData.close();
    outData.close();
    return 0;
}
```

**include** 语句中的文件名和列表的声明是唯一的更改。声明是类名，其旁边的括号中包含 **ItemType** 的定义。例如，**GList<int> temps;** 声明了一个名为 **temps** 的 **GList**，其中列表上的项被特化为 **int** 类型。如果我们希望列表上的项为 **floats** 或 **strings**，则以下语句将声明它们：GList<float> listOfFloats; GList<string> listOfStrings;

虽然使用模板允许我们创建泛型数据类型，但如注释中所述，我们对 GList 操作的实现要求列表上的项可使用关系运算符进行比较。因此我们无法定义 GList<Name> listOfNames；

因为类 Name 使用 ComparedTo 函数而非关系运算符。记录可用于实例化泛型类的类型的任何限制非常重要。在后续章节中，我们将讨论重新定义关系运算符的方法，以便它们可以应用于 Name 这样的类。

我们 GList 类型中另一个不完全泛型的方面是，其大小固定为 100 个组件。如果客户端代码在实例化 GList 时可以指定 MAX_LENGTH 的值，那将很有用。C++ 提供了另一种机制来实现此行为。

除了在模板参数列表中列出类型名称外，C++ 还允许我们在那里包含非类型参数。我们可以使用这些参数来初始化特化。非类型模板参数仅限于几种类型：int、枚举、指针和引用。在本书中，我们仅探讨 int 非类型模板参数的使用。另一个限制是，传递给此类参数的参数值必须在编译时固定。因此，例如，我们不能使用用户在运行时输入的参数值来实例化模板。

以下是如何启用任意大小 GList 实例化的方法。在模板声明和每个函数模板中，我们将标题更改为包含名为 MAX_LENGTH 的 int 参数，如下所示：template<class ItemType, const int MAX_LENGTH>

此处我们将参数设为常量，并以常量风格编写标识符。我们不需要使用 const，但在此情况下，我们希望确保 MAX_LENGTH 不可更改。在温度程序中，我们随后将 GList 类的实例化更改为以下内容：GList<int, 100> temps; // List of temperature readings

结果与先前的代码生成的结果相同。但现在，如果我们发现列表空间不足，只需按如下方式更改客户端代码中的实例化，而无需编辑 GList<int, 275> temps; // List of temperature readings GList 的声明：

练习中要求你对代码进行这些更改并进行测试。

## 需要注意的事项

如果您使用集成开发环境（IDE）开发程序，其中编辑器、编译器和链接器被捆绑在一个应用程序中，那么在使用模板时必须小心。使用 IDE 时，通常需要定义一个“项目”——即构成程序的各个文件的列表。对于第 13 章的 List 类（由 list.h 和 list.cpp 两个文件组成）以及位于 myprog.cpp 文件中的客户端代码，您会在项目中指定 myprog.cpp 和 list.cpp。关键思想是，这两个文件分别编译，然后由链接器将它们的目标代码文件链接在一起，形成可执行文件。

使用模板时，此情况可能会发生变化。我们不希望分别编译 myprog.cpp 和 glist.h（或者，如果我们使用第二种代码组织方法，则为 glist.cpp）。在这种情况下，解决方案是在项目中仅指定 myprog.cpp。因为 myprog.cpp 指示包含 glist.h，而 glist.h 要么包含实现代码，要么指示包含 glist.cpp，所以编译器一次性接收所有源代码进行编译。

## 快速检查

- 16.1.1 模板使我们能够编写哪种抽象数据类型 (ADT)？(第 830–831 页)

- 16.1.2 在数学中，有序对是以 (a, b) 形式编写的一对数字。将以下 OrdPair 声明重写为类模板，以便客户端可以操作任何简单类型的有序对，而不仅仅是 int 类型的有序对。(第 831–832 页)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1118_0.png)

