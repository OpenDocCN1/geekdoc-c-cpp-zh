

```cpp
class Book
{
    friend ostream& operator<<(ostream&, const Book&);
    private:
        string title;
        double price;
    public:
        void setBook(string, double);
};
void Book::setBook(string bookTitle, double pr)
{
    title = bookTitle;
    price = pr;
}
ostream& operator<<(ostream& out, const Book& aBook)
{
    out << aBook.title << " sells for $" << aBook.price;
    return out;
}
```

图 11-25 Book 类

```cpp
class Client
{
    friend ostream& operator<<(ostream&, const Client&);
    private:
        string name;
        double balDue;
    public:
        void setClient(string, double);
};
void Client::setClient(string clientName, double pr)
{
    name = clientName;
    balDue = pr;
}
ostream& operator<<(ostream& out, const Client& aClient)
{
    out << aClient.name << " owes $" << aClient.balDue;
    return out;
}
```

图 11-26 Client 类

图 11-27 显示了一个包含多种数组类型的 main() 函数。图 11-27 中的程序分为四个部分。首先，创建四个数组：
- 名为 someInts 的数组用三个整数初始化。
- 名为 someDoubles 的数组用四个双精度浮点数初始化。
- 两个元素的 Book 数组使用图 11-25 中所示的 Book 类。两个 Book 对象通过 setBook() 函数接收值。
- 四个元素的 Client 数组使用图 11-26 中所示的 Client 类。Client 对象通过 setClient() 函数接收值。

```cpp
int main()
{
    int arraySize;

    // Declare and assign values to four kinds of arrays
    int someInts[] = { 12, 34, 55 };
    double someDoubles[] = { 11.11, 23.44, 44.55, 123.66 };
    Book someBooks[2];
    someBooks[0].setBook( "The Shining", 12.99 );
    someBooks[1].setBook( "Carrie", 6.99 );
    Client someClients[4];
    someClients[0].setClient( "Harris", 123.55 );
    someClients[1].setClient( "Baker", 2155.77 );
    someClients[2].setClient( "Howard", 33.88 );
    someClients[3].setClient( "Silvers", 5123.99 );

    // Calculate size and create array objects
    arraySize = sizeof( someInts ) / sizeof( someInts[ 0 ] );
    Array< int > arrayOfIntegers( someInts, arraySize );
    arraySize = sizeof( someDoubles ) / sizeof( someDoubles[ 0 ] );
    Array< double > arrayOfDoubles( someDoubles, arraySize );
    arraySize = sizeof( someBooks ) / sizeof( someBooks[ 0 ] );
    Array< Book > arrayOfBooks( someBooks, arraySize );
    arraySize = sizeof( someClients ) / sizeof( someClients[ 0 ] );
    Array< Client > arrayOfClients( someClients, arraySize );

    // Use showList with each Array
    arrayOfIntegers.showList();
    arrayOfDoubles.showList();
    arrayOfBooks.showList();
    arrayOfClients.showList();

    // Use showFirst with each Array
    arrayOfIntegers.showFirst();
    arrayOfDoubles.showFirst();
    arrayOfBooks.showFirst();
    arrayOfClients.showFirst();

    return 0;
}
```

图 11-27 使用 Array 容器类的程序

第二，为每种类型的数组计算大小，然后使用每种四种数组类型和正确的大小值创建 Array 容器对象。第三，对每种 Array 类型调用 Array 容器类函数 showList()。图 11-28 的第一部分显示每个 Array 都正确显示——三个整数、四个双精度浮点数、两个 Book 和四个 Client。最后，在图 11-28 输出的最后部分，对每种 Array 类型调用 Array 函数 showFirst()。

![](img/931ae0131a3043a96531f0f62c6ccd8c_553_0.png)

图 11-28 图 11-27 中程序的输出

你可以从图 11-28 中看到，当使用 showList() 函数时，无论数组包含多少个元素，每个列表都正确显示。使用 showList() 和 showFirst() 时，每个数组的每个元素都以正确的格式出现，整数和双精度浮点数以它们在 C++ 中通常出现的方式显示，Book 和 Client 按照其重载插入运算符编程的方式出现。

理解你通常不会创建一个显示如此多样类型（如整数、双精度浮点数、Book 和 Client）的应用程序。相反，你通常会在一个应用程序中将 Array 类与整数一起使用，在另一个应用程序中与 Book 一起使用，依此类推。拥有容器类可用的好处在于，每当你想要显示不同类型对象的数组时，你不必重新创建类似的代码。相反，你可以使用一组易于记忆的函数名来显示任何类型的数组。

如果 Array 类经过精心构建，并根据各种应用程序的需要添加新成员函数，你可以处理任何类型的数组。你可能会发现向 Array 类添加以下任何函数很有用：
- 一个显示数组中最后一个元素的函数
- 一个显示数组中指定位置元素的函数
- 一个反转数组中元素顺序的函数
- 一个将数组中元素按升序或降序排序的函数
- 一个从数组中删除重复元素的函数

在未来的应用程序中，无论你创建人员、设备、大学课程或任何其他项目的数组，你都将拥有用于执行数组常见任务的经过验证的方法。例如，你可能已经编写过代码，但由于错误而未能显示数组中的第一个或最后一个元素。通过使用已经编写和测试过的 Array 类，你不必担心这种潜在错误——Array 类显示函数已经经过测试。创建有用的容器类模板需要时间，但随后的程序开发过程会更加顺利，且不易出错。

## 两个真相和一个谎言：创建数组模板类

- 1. 类模板为创建适用于任何类型数组的标准任务的通用函数提供了完美方式。
- 2. 使用数组时，使用计算出的数组大小而不是常量很高效，因为如果你稍后更改数组大小，保存大小的变量不需要更改——其值将自动重新计算。
- 3. 创建容器类的一个重要原因是将任何类型的对象转换为其继承层次结构中的最高类型，以便更轻松地管理对象。

谎言陈述是 #2。创建容器类的一个重要原因是将任何类型的对象转换为其继承层次结构中的最高类型，以便更轻松地管理对象。

## 标准模板库简介

重用软件是现代高效编程的重要原则。重用可以在多个层面上发生：

- 在其最简单的形式中，当程序员复制之前编写的一些代码并将其粘贴到新程序中时，就会发生重用。
- 开发可以通过使用语句包含在程序中的函数库是软件重用的更复杂示例。
- 当你在第 10 章学习继承时，你学习了另一种重用形式——通过扩展现有类，你可以重用原始类中投入的所有开发。
- 在本章中，你学习了函数模板和类模板提供了更复杂的重用选项。使用它们，你能够编写一组代码来操作各种对象。
- 由于重用非常重要，并且许多 C++ 程序需要标准结构和过程，因此开发了标准模板库 (STL) 来定义基于模板的可重用组件，这些组件实现了许多常见数据结构和处理这些结构的算法。STL 提供容器（你已学习是模板类）、迭代器（允许你遍历列表的对象）和算法（解决问题的过程）。

在本节中，你将使用名为 vector 的容器。本章稍后，你将使用 begin() 和 end() 返回的两个迭代器值示例以及 [sort()] 算法示例。STL 中还有更多容器、迭代器和算法可用。教你使用常见编译器标准库中包含的所有内置容器类超出了本书的范围，随着你对 C++ 变得更加熟练，你将想要探索使用这些 STL 成员的好处。

> STL 由 Alexander Stepanov 开发，Meng Lee 和 David R. Musser 也有贡献。它基于他们在泛型编程领域的研究。

