

```cpp
{
    std::cin >> value;        // Read a value
    if (value)
        // If it is zero,
        break;              // we are done
    data[count++] = value;
}
std::sort(data, data+count);  // Sort the integers
```

注意标记序列中元素末尾的指针仍必须位于最后一个元素之后的一个位置。

当您需要按降序对序列进行排序时，可以使用接受第三个参数的 sort<T>() 算法版本，该参数是一个定义二元谓词的函数对象。functional 头文件定义了一组完整的用于比较谓词的函数对象类型：

- less<T>
- less_equal<T>
- equal<T>
- greater_equal<T>
- greater<T>

这些模板中的每一个都为函数对象创建一个类类型，您可以将其与 sort() 和其他用于对类型 T 对象进行排序的算法一起使用。前面片段中使用的 sort() 函数默认使用 less<int> 函数对象。要指定用作排序标准的不同函数对象，请将其作为第三个参数添加，如下所示：

```cpp
std::sort(data, data+count, std::greater<int>());  // Sort the integers
```

传递给函数的第三个参数是一个调用 greater<int> 类型构造函数的表达式，因此您正在将此类型的对象传递给 sort() 函数。此语句将按降序对 data 数组的内容进行排序。如果您要尝试这些片段，请不要忘记需要包含 functional 头文件才能使用函数对象。比较谓词也以透明头文件算子函子的形式出现。它们被称为透明，因为它们对参数执行完美转发。当您希望在算法中使用透明形式时，只需省略模板类型参数，如下所示：

```cpp
std::sort(data, data+count, std::greater<>());
```

这将对容器内容进行排序，并对要比较的对象执行完美转发。

## 在向量中存储指针

向量容器（与其他容器一样）会对您添加到其中的对象进行副本。在许多情况下，这具有巨大的优势，但在某些情况下可能非常不方便。例如，如果您的对象很大，每次将对象添加到容器时复制每个对象可能会产生相当大的开销。在这种情况下，您可能更适合在容器中存储指向对象的智能指针。您可以创建 Ex10_02.cpp 示例的新版本，在容器中存储指向 Person 对象的指针。

## 尝试一下：在向量中存储指针

Person 类定义与之前完全相同。以下是定义 main() 的源文件的修订版本：

```cpp
// Ex10_03.cpp
// Storing pointers to objects in a vector
#include <iostream>
#include <vector>
#include <memory>
#include "Person.h"
using std::vector;
using std::unique_ptr;
using std::make_unique;

int main()
{
   vector<unique_ptr<Person>> people; // Vector of Person object pointers
   const size_t maxlength (50);
   char firstname[maxlength];
   char secondname[maxlength];
   while(true)
   {
      std::cout << "Enter a first name or press Enter to end: ";
      std::cin.getline(firstname, maxlength, '\n');
      if(strlen(firstname) == 0)
         break;
      std::cout << "Enter the second name: ";
      std::cin.getline(secondname, maxlength, '\n');
      people.push_back(make_unique<Person>(firstname, secondname));
   }
   // Output the contents of the vector
   std::cout << std::endl;
   for(const auto& p : people)
      p->showPerson();
}
```

输出基本与之前相同。

## 工作原理

memory 头文件有一个 #include 指令，以及针对 unique_ptr 和 make_unique 名称的额外 using 声明。与 Ex10_02 相比，main() 中的第一个更改在于容器的定义：

```cpp
vector<unique_ptr<Person>> people; // Vector of Person object pointers
```

vector<> 模板类型参数现在是 unique_ptr<Person>，它是指向 Person 对象的智能指针。我们可以使用 unique_ptr，因为示例中不存在所有权共享。

在输入循环中，每个 Person 对象现在在堆上创建，并将包装在 unique_ptr 内的地址传递给向量的 push_back() 函数：

```cpp
people.push_back(make_unique<Person>(firstname, secondname));
```

传递给 make_unique<Person>() 的参数是它将用于 Person 类构造函数的参数，该构造函数将由返回的 unique_ptr<Person> 对象指向。这由 push_back() 函数存储在向量中。

您使用基于范围的 for 循环输出 Person 对象：

```cpp
for(const auto& p : people) p->showPerson();
```

这次 p 的类型是 unique_ptr<Person>&，因此您使用间接成员选择运算符为每个 Person 对象调用 showPerson()。

最后，您通过调用向量的 clear() 函数来清空向量。这将删除容器中存储的所有内容。无需删除 Person 对象。当智能指针被销毁时，这将得到处理。

您也可以在向量中存储 shared_ptr<Person> 对象：

```cpp
vector<shared_ptr<Person>> people; // Vector of Person object pointers
```

将指针存储在向量中的语句将是：

```cpp
people.push_back(make_shared<Person>(firstname, secondname));
```

输出 Person 对象的循环将相同。但是，使用 unique_ptr 和 shared_ptr 之间存在差异。这个效率较低的循环可以与 shared_ptr 对象一起使用：

```cpp
for(auto p : people)
    p->showPerson();
```

但是，如果向量中包含 unique_ptr 对象，这将无法编译，因为它们不能被复制。在这种情况下，您必须使用引用来访问元素。

以下语句也无法编译：

```cpp
auto pPerson = make_unique<Person>(firstname, secondname);
people.push_back(pPerson);
```

这涉及复制 unique_ptr 对象，因此不允许。

不过，您可以这样做：

```cpp
people.push_back(std::move(pPerson));
```

这将 pPerson 中的指针移动到向量中的 unique_ptr。但是现在 pPerson 无效，因此此语句将抛出异常：

```cpp
pPerson->showPerson();
```

如果您打算在将智能指针存储在容器后继续使用它，请使用 shared_ptr 而不是 unique_ptr。

## 数组容器

array 头文件中定义的 array<T,N> 模板定义了一个容器，它类似于普通数组，因为它的长度是固定的 N，并且您可以使用下标运算符访问元素。您还可以使用初始化列表初始化数组容器。例如：

```cpp
std::array<double, 5> values {1.5, 2.5, 3.5, 4.5, 5.5};
```

如果您提供的初始化器少于元素数量，则剩余元素将初始化为等效于零的值。这意味着如果元素是指针，则为 nullptr；如果元素是类类型的对象，则为由默认构造函数创建的对象。如果您提供的初始化器过多，代码将无法编译。

您可以在不初始化的情况下定义数组容器：

```cpp
std::array<int, 4> data;
```

大小是固定的，四个 int 类型的元素将包含垃圾值。基本类型的数组容器元素默认不会被初始化，但类类型的元素将通过调用无参构造函数进行初始化。您可以构造一个 Person 对象的数组，其中 Person 类如 Ex10_03 中所示：

```cpp
std::array<Person, 10> people;
```

此容器有 10 个 Person 类型的元素，所有元素的 firstname 和 secondname 成员均为 nullptr。

数组容器知道其大小，因此当它被传递给函数时，您可以使用基于范围的 for 循环。例如，以下是一个函数模板，它将列出任何 Person 对象的数组容器：

```cpp
template<size_t N>
void listPeople(const std::array<Person, N>& folks)
{
   for(const auto& p : folks)
      p.showPerson();
}
```

通过带有参数 N 的模板定义函数，使其可用于列出任意数量 Person 对象的数组。如果您的应用程序类使用标准函数来显示对象，您可以为存储的元素类型添加模板类型参数，从而获得一个可列出任何长度或类型的数组的函数。不过请记住，每个唯一的模板参数值集都将生成模板的一个单独实例。

因为数组容器的元素在定义时始终被创建，您可以使用下标运算符引用元素并将其用作左值。例如：

```cpp
people[1] = Person("Joe", "Bloggs");
```

这将 Person 对象存储在数组的第二个元素中。

以下是数组容器类型的一些最有用成员的摘要：

- `void fill(const T& arg)` 将所有数组元素设置为 arg：
- `people.fill(Person("Ned", "Kelly")); // Fill array with Ned Kellys`
- `size()` 以整数形式返回数组的大小。
- `back()` 返回对最后一个数组元素的引用：
- `people.back().showPerson(); // Output the last person`
- `begin()` 返回指向第一个数组元素的迭代器。
- `end()` 返回指向最后一个元素之后一个位置的迭代器。
- `rbegin()` 返回指向最后一个数组元素的反向迭代器。
- `rend()` 返回指向第一个元素之前位置的反向迭代器。

