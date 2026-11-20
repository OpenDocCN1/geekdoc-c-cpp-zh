

这个版本的 getline() 从 cin 读取文本到 string 对象中，读取到 saying，直到识别出换行符。换行符是默认的输入终止字符，当你想要覆盖此行为时，将终止字符指定为 getline() 的第三个参数。循环持续到 saying 的 empty() 函数返回 true，这表示输入了空行。当 saying 中的输入不为空时，你通过调用其 push() 函数将其存储在 sayings 队列容器中。

当输入完成时，你输出存储在队列中的 saying 数量：

```
std::cout << "There are " << sayings.size() << " sayings in the queue.\n"
<< std::endl;
```

size() 函数返回队列中的元素数量。

你在另一个 while 循环中列出队列的内容：

```
while(!sayings.empty())
{
    std::cout << sayings.front() << std::endl;
    sayings.pop();
}
```

front() 函数返回队列前端对象的引用，但对象保留在原位。因为你想依次访问队列中的每个元素，所以在列出每个元素后，必须调用 pop() 函数将其从队列中删除。

列出队列中元素的过程也会删除它们，因此循环结束后，队列将为空。如果你想保留队列中的元素呢？嗯，一种可能是，在列出每个 saying 后将其放回队列。具体做法如下：

```
for(std::queue<std::string>::size_type i = 0; i < sayings.size(); i++)
{
    saying = sayings.front();
    std::cout << saying << std::endl;
    sayings.pop();
    sayings.push(saying);
}
```

在这里，你使用 size() 返回的值来遍历队列中的 saying 数量。将每个 saying 写入 cout 后，通过调用 pop() 将其从队列中删除，然后通过调用 push() 将其放回队列尾部。循环结束后，队列将保持其原始状态。当然，如果你在访问元素时不想删除它们，应该使用另一种容器。

## 优先级队列容器

priority_queue<T> 容器是一个始终将最大或最高优先级元素放在顶部的队列。想象一队人按从高到低排列。定义优先级队列容器的一种方法如下：

```
std::priority_queue<int> numbers;
```

默认情况下，在将元素添加到队列时，用于确定元素相对优先级的标准是标准 less<T>() 函数对象。你使用 push() 函数将元素添加到优先级队列：

```
numbers.push(99); // Add 99 to the queue
```

添加元素时，如果队列不为空，该函数将使用 `less<T>()` 谓词来决定插入新对象的位置。这将导致元素从队列尾部到前端按升序排列。你不能在元素位于优先级队列时修改它们，因为这可能会使已经建立的顺序失效。

优先级队列的完整操作集如下表所示。

| 函数 | 说明 |
| :--- | :--- |
| `top()` | 返回指向优先级队列前端元素的 `const` 引用，该元素将是容器中最大或最高优先级的元素。如果容器为空，则返回的值未定义。 |
| `push()` | 将参数指定的元素添加到优先级队列中，位置由容器的谓词决定，默认情况下为 `less<T>()`。 |
| `pop()` | 删除优先级队列前端的元素，该元素将是容器中最大或最高优先级的元素。 |
| `size()` | 返回优先级队列中的元素数量。 |
| `empty()` | 如果容器为空则返回 true，否则返回 false。 |

优先级队列可用的函数与普通队列可用的函数之间存在显著差异。使用优先级队列时，你无法访问队尾的元素；只有前端的元素可访问。

默认情况下，优先级队列适配器类的基础容器是 `vector<T>`。你可以为基础指定不同的序列容器，并指定用于确定元素优先级的备用函数对象。具体做法如下：

```
std::priority_queue<int, std::deque<int>, std::greater<>> numbers;
```

此语句基于 `deque<int>` 容器定义了一个优先级队列，元素使用类型为 `greater<>` 的透明函数对象进行插入。此优先级队列中的元素将按降序排列，最小的元素位于顶部。三个模板参数分别是元素类型、用作基础的容器类型以及用于对元素排序的谓词类型。

如果你希望应用默认谓词（在此情况下为 `less<int>`），可以省略第三个模板参数。如果你想要不同的谓词但又希望保留默认基础容器，则必须显式指定它，如下所示：

```
std::priority_queue<int, std::vector<int>, std::greater<>> numbers;
```

这指定默认基础容器为 `vector<int>`，以及用于确定元素排序的谓词类型 `greater<>`。

## 尝试一下：使用优先级队列容器

在此示例中，你将 Person 对象存储在容器中，Person 类此次定义为将名称作为 string 类型存储：

```
// Person.h
// A class defining a person
#pragma once
#include <iostream>
#include <string>

class Person
{
public:
    Person(const std::string first, const std::string second) :
        firstname(std::move(first)), secondname(std::move(second)) {}

    Person()=default;

    // Less-than operator
    bool operator<(const Person& p)const
    {
        return (secondname < p.secondname ||
            (secondname == p.secondname) && (firstname < p.firstname));
    }

    // Greater-than operator
    bool operator>(const Person& p)const
    {
        return p < *this;
    }

    // Output a person
    void showPerson() const
    {
        std::cout << firstname << " " << secondname << std::endl;
    }

private:
    std::string firstname;
    std::string secondname;
};
```

已实现小于和大于运算符。这将允许将对象放入按升序或降序排列的优先级队列中。

将 Person 对象存储在优先级队列中的程序如下：

```
// Ex10_09.cpp
// Exercising a priority queue container
#include <vector>
#include <queue>
#include <functional>
#include "Person.h"

int main()
{
    std::priority_queue<Person, std::vector<Person>, std::greater<>> people;
    std::string first, second;
    while(true)
    {
        std::cout << "Enter a first name or press Enter to end : ";
        std::getline(std::cin, first);
        if(first.empty())
            break;
        std::cout << "Enter a second name: ";
        std::getline(std::cin, second);
        people.push(Person(first, second));
    }
    std::cout << "\nThere are " << people.size() << " people in the queue."
        << std::endl;
    std::cout << "\nThe names that you entered are." << std::endl;
    while(!people.empty())
    {
        people.top().showPerson();
        people.pop();
    }
}
```

此示例的典型输出如下：

```
Enter a first name or press Enter to end: Oliver
Enter a second name: Hardy
Enter a first name or press Enter to end: Stan
Enter a second name: Laurel
Enter a first name or press Enter to end: Harold
Enter a second name: Lloyd
Enter a first name or press Enter to end: Mel
Enter a second name: Gibson
Enter a first name or press Enter to end: Brad
Enter a second name: Pitt
Enter a first name or press Enter to end:
There are 5 people in the queue.
The names that you entered are:
Mel Gibson
Oliver Hardy
Stan Laurel
Harold Lloyd
Brad Pitt
```

## 工作原理

与早期版本相比，Person 类更简单，因为名称作为 string 对象存储，不需要动态内存分配。你不再需要定义赋值运算符或拷贝构造函数，默认实现即可。定义 operator<() 足以允许将 Person 对象存储在默认优先级队列中，而 operator>() 允许使用 greater<> 谓词对 Person 对象进行排序。

你在 main() 中这样定义优先级队列：

```
std::priority_queue<Person, std::vector<Person>, std::greater<> > people;
```

