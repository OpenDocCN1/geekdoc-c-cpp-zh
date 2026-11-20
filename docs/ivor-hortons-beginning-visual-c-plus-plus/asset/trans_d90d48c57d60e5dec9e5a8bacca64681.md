

```
// Query the phonebook
while(true)
{
    Console::WriteLine(L"\nChoose from the following options:");
    Console::WriteLine(L"A Add an entry  D Delete an entry  G Get an entry");
    Console::WriteLine(L"L List entries  Q Quit");
    // Check for an empty line being entered
    while(true)
    {
        answer = Console::ReadLine()->Trim();
        if(answer->Length)
        break;
        Console::WriteLine(L"\nYou must enter something - try again.");
    }
    switch(Char::ToUpper(answer[0]))
    {
    case L'A':
        addEntry(phonebook);
        break;
    case L'G':
        getEntry(phonebook);
        break;
    case L'D':
        deleteEntry(phonebook);
        break;
    case L'L':
        listEntries(phonebook);
        break;
    case L'Q':
        return 0;
    default:
        Console::WriteLine(L"Invalid selection. Try again.");
        break;
    }
}
return 0;
}
```

Here's a sample of output from this example:

```
Do you want to enter a phone book entry(Y or N): y
Enter a first name: Jack
Enter a second name: Bateman
Enter the phone number for Jack Bateman: 312 455 6576
Entry successful.
Do you want to enter a phone book entry(Y or N): y
Enter a first name: Mary
Enter a second name: Jones
Enter the phone number for Mary Jones: 213 443 5671
Entry successful.
Do you want to enter a phone book entry(Y or N): y
Enter a first name: Jane
Enter the second name: Junket
Enter the phone number for Jane Junket: 413 222 8134
Entry successful.
Do you want to enter a phone book entry(Y or N): n

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
a
Enter a first name: Bill
Enter a second name: Smith
Enter the phone number for Bill Smith: 213 466 7688
Entry successful.

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
q
Enter a first name: Mary
Enter a second name: Miller
No entry found for Mary Miller

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
g
Enter a first name: Mary
Enter a second name: Jones
The number for Mary Jones is 213 443 5671

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
d
Enter a first name: Mary
Enter a second name: Jones
Mary Jones erased.

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
l
Jack Bateman 312 455 6576
Jane Junket 413 222 8134
Bill Smith 213 466 7688

Choose from the following options:
A Add an entry D Delete an entry G Get an entry
L List entries Q Quit
q
```

## 它是如何工作的

main() 中的第一个操作是定义一个合适的映射对象：

```
map<Person^, String^>^ phonebook = gcnew map<Person^, String^>();
```

此映射存储一个对象，该对象将指向 Person 对象的句柄作为键，并将指向 String 对象的句柄作为关联对象。由于这是一个 STL/CLR 映射，映射中的元素类型为 map<Person^, String^>::value_type；对于原生 STL 映射，元素通常为 pair<Person, String> 类型。

接下来，你定义一个位置来存储输入响应：

```
String^ answer;
```

你将用于从标准输入流获取输入的 Console::ReadLine() 函数始终将一行输入读取为 String 对象，因此将响应存储为 String^ 类型很方便。

在加载新条目到映射的 while 循环中，你像这样获取对第一个提示的响应：

```
answer = Console::ReadLine()->Trim();
```

Console::ReadLine() 调用将一行输入读取为 String 对象，你对返回的对象调用 Trim() 函数以消除前导和尾随空格。结果存储在 answer 中，第一个字符将是输入响应。

你检查响应是否输入了 L'n' 或 L'N'，如下所示：

```
if(Char::ToUpper(answer[0]) == L'N')
break;
```

这使用 Char 类中的 ToUpper() 函数将 answer 中的第一个字符转换为大写，然后再将其与 L'N' 进行比较。如果响应为否，则退出循环。按当前编码，输入除 L'n' 或 L'N' 以外的任何响应都会被解释为 L'Y'。要消除此异常，你可以在上述 if 语句之后添加以下 if 语句：

```
if(Char::ToUpper(answer[0]) != L'Y')
{
    Console::WriteLine(L"\"0\" response is not valid. Try again.", answer[0]);
    continue;
}
```

有了此修改，如果输入了无效响应，你将输出一条消息并进入下一次迭代。

如果 answer 中的响应不是否定的，你将调用 addEntry() 辅助函数向映射添加新条目。addEntry() 中的第一条语句定义了一个你将用于存储新映射条目的变量：

```
map<Person^, String^>::value_type entry; // Stores a phone book entry
```

value_type 类型在 map<K,T> 模板中定义，相当于原生 STL 中的 pair。

你通过调用 getPerson() 辅助函数获取指向新 Person 对象的句柄。这使用 Console::ReadLine() 读取姓名，并在 CLR 堆上创建 Person 对象。与 Person 对象对应的电话号码在 addEntry() 函数中读取，你使用 person 和 number 作为参数调用映射的 make_value() 函数，以创建新的映射条目。你使用以下语句插入新条目：

```
map<Person^,String^>::pair_iter_bool pr = book->insert(entry);
```

insert() 函数返回 pair_iter_bool 类型的对象，这与该函数原生 STL 版本返回的 pair 对象类似。pr 对象中的第一个字段是指向迭代器的句柄，第二个字段是一个 bool 值，指示插入操作是否成功。你使用 pr 中的第二个字段来输出合适的消息，具体取决于插入操作的效果如何。

当输入循环结束时，你使用 switch 提示对映射进行操作，就像程序的原生版本一样。这些操作的所有代码都与原生版本非常相似。请注意，listEntries() 函数中的输出可以这样编写：

```
for each (auto entry in book)
Console::WriteLine(L"{0, -30}{1,-12}", entry->first, entry->second);
```

这使用 for each 循环遍历映射中的所有条目。你通过 first 和 second 字段访问每个条目中的键和对象。

## C++/CLI 中的 Lambda 表达式

你可以在 C++/CLI 程序和 STL/CLR 中使用 Lambda 表达式。不过有一个限制。你不能捕获 C++/CLI 托管类型，只能捕获标准 C++ 基本类型和类类型。不过，你可以将 Lambda 参数指定为托管类型，因此你仍然有可能在 Lambda 体内访问封闭作用域中的托管类型变量。除这一个例外外，Lambda 表达式在 C++/CLI 代码中的工作方式与原生 C++ 中完全相同。

## 摘要

本章介绍了原生 C++ 中 STL 的功能，并演示了 STL/CLR 如何为你的 C++/CLI 程序提供相同的设施。

本章的目标是介绍足够多的 STL 和 STL/CLR 细节，以便你能够自行探索其余内容。这里有比我能讨论的多得多的内容，因此我鼓励你浏览文档。

## 练习

- 1. 编写一个原生 C++ 程序，从标准输入流读取一些文本（可能涉及多行输入），并将文本中的字母存储在 list<T> 容器中。按升序排序字母并输出它们。

- 2. 使用原生 STL 中的 priority_queue<T> 容器，达到与练习 1 相同的结果。

- 3. 将练习 2 实现为 C++/CLI 程序。

- 4. 修改 Ex10_11.cpp，使其允许为给定姓名存储多个电话号码。程序的功能应体现这一点：getEntry() 函数应显示给定姓名的所有号码，deleteEntry() 函数应删除特定的人员/号码组合。

- 5. 修改 Ex10_19.cpp 以使用 STL/CLR multimap，以支持电话簿中某人拥有多个电话号码。

- 6. 编写一个原生 C++ 程序，实现电话簿功能，允许输入姓名以检索一个或多个号码，或输入号码以检索姓名。

- 7. 将前一道练习的解决方案实现为 C++/CLI 程序。

- 8. 斐波那契数列是一个有趣的整数序列，在自然界中经常出现。你可以在植物茎干周围叶子和树枝的排列方式、松果上的螺旋以及某些海贝壳的外观中看到它。它由整数序列 0, 1, 1, 2, 3, 5, 8, 13, 21, ... 组成，其中前两个整数之后的每个整数都是前两个整数之和（注意该序列有时会省略初始零）。编写一个原生 C++ 程序，使用 Lambda 表达式用斐波那契数列中的值初始化一个整数向量。

