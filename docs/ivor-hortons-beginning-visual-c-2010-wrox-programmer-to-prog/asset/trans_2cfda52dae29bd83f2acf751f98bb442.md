

| 类型 | 说明 |
| :--- | :--- |
| `List<T>` | 在必要时可自动调整大小的简单列表中存储类型 T 的项目 |
| `LinkedList<T>` | 在双向链表中存储类型 T 的项目 |
| `Stack<T>` | 在栈中存储类型 T 的项目，栈是一种先进后出的存储机制 |
| `Queue<T>` | 在队列中存储类型 T 的项目，队列是一种先进先出的存储机制 |
| `Dictionary<K, V>` | 存储键/值对，其中键的类型为 K，值的类型为 V |

我不会详细介绍所有这些，但会简要提及你在程序中最可能使用的三个。为了简单起见，我将使用存储值类型的示例，但当然，集合类对引用类型同样适用。以下代码片段假设已生效 System::Collections::Generic 命名空间的 using 指令。

## List<T> — 泛型列表

List<T> 定义了一个在必要时会自动增大大小的泛型列表。你可以使用 Add() 函数向列表添加项目，并可以使用索引访问 List<T> 中存储的项目，就像访问数组一样。以下是定义用于存储 int 类型值的列表的方法：

```
List<int>^ numbers = gcnew List<int>;
```

它有一个默认容量，但你可以指定所需的容量。以下是定义容量为 500 的列表：

```
List<int>^ numbers = gcnew List<int>(500);
```

你可以使用 Add() 函数向列表添加对象：

```
for(int i = 0 ; i<1000 ; i++)
    numbers->Add( 2*i+1);
```

这会向 numbers 列表添加 1000 个整数。如果列表容量小于 1000，列表会自动增长。当你想在现有列表中插入项目时，可以使用 Insert() 函数，在第一个参数指定的索引位置插入第二个参数指定的项目。列表中的项目从零开始索引，就像数组一样。

你可以这样对列表内容求和：

```
int sum = 0;
for(int i = 0 ; i<numbers->Count ; i++)
    sum += numbers[i];
```

Count 是一个属性，返回列表中当前的项目数。列表中的项目可以通过默认索引属性访问，你可以以这种方式获取和设置值。请注意，不能使用默认索引属性增加列表的容量。如果使用超出列表当前项目范围的索引，将引发异常。

你也可以这样对列表中的项目求和：

```
for each(int n in numbers)
    sum += n;
```

你可以将大量其他函数应用于列表，包括用于删除元素以及对列表内容进行排序和搜索的函数。

## LinkedList<T> — 泛型双向链表

LinkedList<T> 定义了一个带有前向和后向指针的链表，因此你可以向两个方向遍历列表。你可以这样定义一个存储浮点值的链表：

```
LinkedList<double>^ values = gcnew LinkedList<double>;
```

你可以这样向列表添加值：

```
for(int i = 0; i<1000; i++)
    values->AddLast(2.5*i);
```

AddLast() 函数将项目添加到列表末尾。你可以使用 AddFirst() 函数将项目添加到列表开头。Find() 函数返回一个类型为 LinkedListNode<T>^ 的句柄，指向列表中包含你作为参数传递给 Find() 的值的节点。你可以使用此句柄在找到的节点之前或之后插入新值。例如：

```
LinkedListNode<double>^ node = values->Find(20.0);    // Find node containing 20.0
if(node)
    values->AddBefore(node, 19.9);    // Insert 19.9 before node
```

第一条语句查找包含值 20.0 的节点。如果不存在，Find() 函数返回 nullptr。如果 node 不是 nullptr，则执行的最后一条语句在 node 之前添加一个新值 19.9。你可以使用 AddAfter() 函数在给定节点之后添加新值。搜索链表相对较慢，因为需要按顺序遍历元素。

你可以这样对列表中的项目求和：

```
double sumd = 0;
for each(double v in values)
    sumd += v;
```

for each 循环遍历列表中的所有项目，并将总计累积在 sumd 中。

Count 属性返回链表中的项目数，First 和 Last 属性返回第一个和最后一个项目的值。

## Dictionary<TKey, TValue> — 存储键/值对的泛型字典

泛型 Dictionary<> 集合类需要两个类型参数；第一个是键的类型，第二个是与键关联的值的类型。当你有一对想要存储的对象，其中一个对象是访问另一个对象的键时，字典特别有用。姓名和电话号码是你可能想要存储在字典中的键值对示例，因为你通常希望使用姓名作为键来检索电话号码。假设你已分别定义 Name 和 PhoneNumber 类来封装姓名和电话号码。你可以这样定义一个用于存储姓名/号码对的字典：

```
Dictionary<Name^, PhoneNumber^>^ phonebook = gcnew Dictionary<Name^, PhoneNumber^>;
```

两个类型参数是 Name^ 和 PhoneNumber^，因此键是姓名的句柄，值是电话号码的句柄。

你可以这样向 phonebook 字典添加条目：

```
Name^ name = gcnew Name("Jones");
PhoneNumber^ number = gcnew PhoneNumber(914, 316, 2233);
phonebook->Add(name, number); // Add name/number pair to dictionary
```

要检索字典中的条目，可以使用默认索引属性——例如：

```
try
{
    PhoneNumber^ theNumber = phonebook[name];
}
catch (KeyNotFoundException^ knfe)
{
    Console::WriteLine(knfe);
}
```

你将键作为默认索引属性的索引值提供，在此例中，它是指向 Name 对象的句柄。如果键存在，则返回值；如果在集合中找不到键，则引发类型为 KeyNotFoundException 的异常；因此，每当你访问可能不存在的键的值时，代码应放在 try 块中。

Dictionary<> 对象具有 Keys 属性，该属性返回包含字典中键的集合，还具有 Values 属性，该属性返回包含值的集合。Count 属性返回字典中键/值对的数量。

让我们在一个可运行的示例中尝试其中一些。

## 试一试：使用泛型集合类

此示例演练了你所见的三个集合类：

```
// Ex9_22.cpp : main project file.
// Using generic collection classes
#include "stdafx.h"
using namespace System;
```

```
using namespace System::Collections::Generic; // For generic collections

// Class encapsulating a name
ref class Name
{
public:
    Name(String^ name1, String^ name2) : First(name1), Second(name2) {}
    virtual String^ ToString() override { return First + L" " + Second; }

private:
    String^ First;
    String^ Second;
};

// Class encapsulating a phone number
ref class PhoneNumber
{
public:
    PhoneNumber(int area, int local, int number):
        Area(area), Local(local), Number(number) {}
    virtual String^ ToString() override
    {
        return Area + L" " + Local + L" " + Number;
    }

private:
    int Area;
    int Local;
    int Number;
};
```

```
int main(array<System::String ^> ^args)
{
    // Using List<T>
    Console::WriteLine(L"Creating a List<T> of integers:");
    List<int>^ numbers = gcnew List<int>;
    for(int i = 0; i < 1000; i++)
        numbers->Add(2*i*i);
    // Sum the contents of the list
    int sum = 0;
    for(int i = 0; i < numbers->Count; i++)
        sum += numbers[i];
    Console::WriteLine(L"Total = {0}", sum);
    // Using LinkedList<T>
    Console::WriteLine(L"Creating a LinkedList<T> of double values:");
    LinkedList<double>^ values = gcnew LinkedList<double>;
    for(int i = 0; i < 1000; i++)
        values->AddLast(2.5*i);
    double sumd = 0.0;
    for each(double v in values)
        sumd += v;
    Console::WriteLine(L"Total = {0}", sumd);
    LinkedListNode<double>^ node = values->Find(20.0); // Find node containing 20.0
```

