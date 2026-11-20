

secondname = std::move(person.secondname);
}
```

```
// Less-than operator
bool operator<(const Person& p) const
{
    return (secondname < p.secondname ||
            ((secondname == p.secondname) && (firstname < p.firstname)));
}
```

```
// Get the name
std::string getName() const
{
    return firstname + " " + secondname;
}
```

```
private:
    std::string firstname;
    std::string secondname;
};
```

无参构造函数通过为构造函数参数提供默认值来定义。对于数据成员的右值参数有一个移动构造函数，对于右值 Person 参数也有一个移动构造函数。新函数 getName() 将完整姓名作为字符串返回。

包含 main() 和一些辅助函数的源文件如下所示：

```
// Ex10_12.cpp
// Using a map container
#include <iostream>
#include <iomanip>
#include <cstdint>
#include <string>
#include <map>
#include "Person.h"

using std::string;
using PhoneBook = std::map<Person, string>;
using Entry = std::pair<Person, string>;
```

```
// Read a person from cin
Person GetPerson()
{
    string first, second;
    std::cout << "Enter a first name: ";
    getline(std::cin, first);
    std::cout << "Enter a second name: ";
    getline(std::cin, second);
    return Person {std::move(first), std::move(second)};
}
```

```
// Read a phone book entry from standard input
Entry inputEntry()
{
    Person person {getPerson()};

    string number;
    std::cout << "Enter the phone number for " << person.getName() << ": ";
    getline(std::cin, number);
    return std::make_pair(std::move(person), std::move(number));
}
```

```
// Add a new entry to a phone book
void addEntry(PhoneBook& book)
{
    auto pr = book.insert(inputEntry());

    if (pr.second)
        std::cout << "Entry successful." << std::endl;
    else
    {
        std::cout << "Entry exists for " << pr.first->first.getName()
                  << ". The number is " << pr.first->second << std::endl;
    }
}

// List the contents of a phone book
void listEntries(const PhoneBook& book)
{
    if (book.empty())
    {
        std::cout << "The phone book is empty." << std::endl;
        return;
    }

    std::cout << std::setiosflags(std::ios::left); // Left justify output
    for (const auto& entry : book)
    {
        std::cout << std::setw(30) << entry.first.getName()
                  << std::setw(12) << entry.second << std::endl;
    }
    std::cout << std::resetiosflags(std::ios::right); // Right justify output
}

// Retrieve an entry from a phone book
void getEntry(const PhoneBook& book)
{
    Person person {getPerson()};
    auto iter = book.find(person);

    if (iter == book.end())
        std::cout << "No entry found for " << person.getName() << std::endl;
    else
        std::cout << "The number for " << person.getName()
                  << " is " << iter->second << std::endl;
}

// Delete an entry from a phone book
void deleteEntry(PhoneBook& book)
{
    Person person {getPerson()};
    auto iter = book.find(person);
    if(iter == book.end())
        std::cout << "No entry found for " << person.getName() << std::endl;
    else
    {
        book.erase(iter);
        std::cout << person.getName() << " erased." << std::endl;
    }
}

int main()
{
    PhoneBook phonebook;
    char answer{};

    while(true)
    {
        std::cout << "Do you want to enter a phone book entry(Y or N): ";
        std::cin >> answer;
        while(std::cin.get() != '\n'); // Ignore up to newline
        if(toupper(answer) == 'N')
            break;
        if(toupper(answer) != 'Y')
        {
            std::cout << "Invalid response. Try again." << std::endl;
            continue;
        }
        addEntry(phonebook);
    }

    // Query the phonebook
    while(true)
    {
        std::cout << "\nChoose from the following options." << std::endl
                  << "A Add an entry D Delete an entry G Get an entry" << std::endl
                  << "L List entries Q Quit" << std::endl;
        std::cin >> answer;
        while(std::cin.get() != '\n'); // Ignore up to newline
        switch(toupper(answer))
        {
        case 'A':
            addEntry(phonebook);
            break;
        case 'G':
            getEntry(phonebook);
            break;
        case 'D':
            deleteEntry(phonebook);
            break;
        case 'L':
            listEntries(phonebook);
            break;
        case 'Q':
            return 0;
        default:
            std::cout << "Invalid selection. Try again." << std::endl;
            break;
        }
    }
    return 0;
}
```

以下是该程序的一些输出：

你想输入电话簿条目吗(Y 或 N): y
输入名: Jack
输入姓: Bateman
输入 Jack Bateman 的电话号码: 312 455 6576
条目添加成功。
你想输入电话簿条目吗(Y 或 N): y
输入名: Mary
输入姓: Jones
输入 Mary Jones 的电话号码: 213 443 5671
条目添加成功。
你想输入电话簿条目吗(Y 或 N): y
输入名: Jane
输入姓: Junket
输入 Jane Junket 的电话号码: 413 222 8134
条目添加成功。
你想输入电话簿条目吗(Y 或 N): n
从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
a
输入名: Bill
输入姓: Smith
输入 Bill Smith 的电话号码: 213 466 7688
条目添加成功。
从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
s
输入名: Mary
输入姓: Miller
未找到 Mary Miller 的条目
从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
g
输入名: Mary
输入姓: Jones
Mary Jones 的号码是 213 443 5671
从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
d
输入名: Mary
输入姓: Jones
已删除 Mary Jones。

从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
L
Jack Bateman      312 455 6576
Jane Junket       413 222 8134
Bill Smith        213 466 7688

从以下选项中选择：
A 添加条目   D 删除条目   G 获取条目
L 列出条目   Q 退出
q

## 工作原理

你可以像这样为 PhoneBook 容器及其条目定义类型别名：

```
using PhoneBook = std::map<Person, string>;
using Entry = std::pair<Person, string>;
```

条目中的对象是包含电话号码的字符串，键是 Person 对象。这些类型别名将使代码更易于阅读。

你最初在 while 循环中加载映射：

```
while(true)
{
    std::cout << "Do you want to enter a phone book entry(Y or N): ";
    std::cin >> answer;
    while(std::cin.get() != '\n'); // Ignore up to newline
    if(toupper(answer) == 'N')
        break;
    if(toupper(answer) != 'Y')
    {
        std::cout << "Invalid response. Try again." << std::endl;
        continue;
    }
    addEntry(phonebook);
}
```

你通过从输入流读取一个字符来检查是否要读取条目。从 cin 读取字符会在缓冲区中留下至少一个换行符，这可能会导致后续输入出现问题。用户也可能意外地在响应中输入额外字符。while 循环通过反复调用 cin 的 get() 直到遇到换行符，跳过直到下一个换行符之前的所有内容。如果输入了 'n' 或 'N'，则终止循环。当输入 'y' 或 'Y' 时，通过调用编码如下的辅助函数 addEntry() 来创建条目：

```
void addEntry(PhoneBook& book)
{
    auto pr = book.insert(inputEntry());

    if (pr.second)
        std::cout << "Entry successful." << std::endl;
    else
    {
        std::cout << "Entry exists for " << pr.first->first.getName()
                  << ". The number is " << pr.first->second << std::endl;
    }
}
```

addEntry() 的参数是一个引用。该函数修改作为参数传递的容器，因此函数必须能够访问原始对象。无论如何，即使只需要对容器参数进行只读访问，也不应允许将潜在的非常大的对象（例如 map 容器）按值传递，因为复制它们会严重降低性能。

通过调用 inputEntry() 辅助函数来创建条目，该函数使用 getPerson() 函数，该函数以你在上一节中看到的方式从键盘输入创建 Person 对象。然后你为电话簿对象调用 insert()，并将返回的对象存储在 pr 中。pr 对象使你可以通过测试其 bool 成员来检查条目是否已成功插入映射。pr 变量的类型是 pair<map<Person,string>::iterator,bool>，但 auto 关键字会为你推断出来。pr 的第一个成员提供对条目的访问，无论它是现有条目还是新条目，第二个是 bool 值。你使用这些来输出消息。

初始输入完成后，while 循环提供查询和修改电话簿的机制。switch 语句根据输入并存储在 answer 中的字符决定要采取的操作。查询电话簿由 getEntry() 函数管理：

```
void getEntry(const PhoneBook& book)
{
    Person person(getPerson());
    auto iter = book.find(person);
    if(iter == book.end())
        std::cout << "No entry found for " << person.getName() << std::endl;
    else
        std::cout << "The number for " << person.getName()
        << " is " << iter->second << std::endl;
}
```

通过调用 getPerson() 函数从键盘读取的姓名创建 Person 对象。然后将 Person 对象作为 map 对象的 find() 函数的参数。这将返回 map<Person,string>::const_iterator 类型的迭代器，它要么指向所需的条目，要么指向映射中最后一个条目之后的位置。如果找到条目，则访问迭代器所指向的 pair 的第二个成员，即可获取与 Person 对象键对应的号码。

deleteEntry() 函数从映射中删除条目。该过程与 getEntry() 函数中使用的过程类似，区别在于当 find() 函数找到条目时，会调用 erase() 函数将其删除。你可以使用 erase() 的另一个版本来完成此操作，在这种情况下，代码将如下所示：

```
void deleteEntry(PhoneBook& book)
{
    Person person(getPerson());
    if(book.erase(person))
        std::cout << person.getName() << " erased." << std::endl;
    else
        std::cout << "No entry found for " << person.getName() << std::endl;
}
```

