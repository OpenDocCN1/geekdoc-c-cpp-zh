
通过对 ostream_iterator outputDouble 进行解引用获得的值。

输入一系列双精度数字。
1.23
2.34
3.45
^Z
^Z
总和为：7.02

除使用为 STL 类声明的方法之外，程序员还可以编写模板函数，以显式访问用于实例化八个 STL 类对象的形式。在下面涉及 STL 列表对象声明的示例中，模板函数 printList 有一个原型声明。该函数将一个模板列表对象的引用作为参数，该对象的变量类型将是调用函数的语句中使用的参数的规范。程序 main 函数体中对 printList 的调用将对象 doubleList 指定为调用的参数，其中 doubleList 已声明为 std::list<double> 类型的对象。在函数的完整定义中，声明了一个 const_iterator，它用作基础变量，以便从模板列表对象的开头迭代到结尾。在这种情况下，该函数将模板列表对象的每个元素显示到用户的主输出设备。

```cpp
#include <iostream>
using namespace std;
#include <list>
template <class X>
void printList (const std::list <X> &lx);

int main ( ) {
    std::list<double> doubleList;
    double num;
    while ( cout << "Enter a number: ", cin >> num,
        !cin.eof() && cin.good() )
        doubleList.push_front (num);

    if ( !doubleList.empty() )
        printList ( doubleList );
    cout << endl;
    return 0;
}

template <class X>
void printList (const std::list <X> &lx)
{   std::list<X>::const_iterator z;
    for (z = lx.begin(); z != lx.end(); ++z)
        cout << "z <" << *z << ">";
}
```

使用 `printList` 模板函数的程序输出如下。

首先，输入一系列数值，后跟 Control-Z 输入结束指示符，系列中的每个数字都被插入到 STL 列表对象的列表前端。最后，定义一个列表迭代器并在模板函数中使用它，以逆序显示列表的元素。

```
Enter a number: 123
Enter a number: 234
Enter a number: 345
Enter a number: ^Z
345 234 123
```

## 20.5 列表

列表的目的是根据 `push_front` 和 `push_back` 方法提供的顺序来维护一系列术语的顺序。列表通过将每个用户指定的对象通过这两种方法之一传递给列表来构建。在此过程中，构建了一个链表，其中第一个对象在第二个对象之前，第二个对象在第三个对象之前，以此类推。（参见图 20.1）对象通过使用指针从列表中检索，该指针首先访问第一个对象，然后按顺序访问下一个对象，以此类推。这种顺序比 LIFO（堆栈）或 FIFO（队列）更通用。列表使用许多方法。下面的示例中说明了六种方法：（1）`push_front`，将对象放入列表的初始位置，（2）`push_back`，将元素放入列表的末尾位置，（3）`empty`，测试列表是否为空或包含一个或多个对象，（4）`begin`，访问列表开头的当前对象，（5）`end`，访问列表末尾的当前对象，以及（6）`erase`，从列表中删除指定范围的元素。

下面的程序使用 `list` 模板类来说明双精度值的一个类。在此示例中，列表定义为一系列 `double` 元素，并说明了上述六个函数的用法。`while` 循环将元素接纳到列表中，`for` 循环显示列表中的每个元素。通过调用 `erase` 方法删除列表的所有成员，该方法具有调用 `begin` 和 `end` 方法的参数。`list` 对象的名称为 `doubleList`，双精度数值被输入到列表中。

## 带有两个堆内存对象的运行时程序内存映射

指向列表顶部的指针
方法调用的占位符对象
第一个分配的对象
第二个分配的对象
用户数据 1
指向下一个对象的指针
NULL
用户数据 2
指向下一个对象的指针
图 20.1

```cpp
#include <iostream>
using namespace std;
#include <list>
int main ( )
{
    std::list<double> doubleList;
    doubleList = (std::list<double>)NULL;
    std::list<double>::iterator Lptr;
    double num;
    while ( cout << "Enter a number: ", cin >> num,
        !cin.eof() && cin.good() )
        doubleList.push_back (num);
    cout << "List contains ";
    if ( !doubleList.empty() )
    {
        for (Lptr = doubleList.begin();
            Lptr != doubleList.end(); ++Lptr)
            cout << *Lptr << " ";
        cout << endl;
        doubleList.erase (doubleList.begin(), doubleList.end());
        if ( doubleList.empty() )
            cout << "List is now empty" << endl;
    }
    return 0;
}
```

```
Enter a number: 1
Enter a number: 2
Enter a number: 3
Enter a number: 4
Enter a number: ^Z
^Z
List contains 1 2 3 4
List is now empty
```

删除第一个元素后，列表中剩下哪些元素？正如我们所料，它们将是元素 2、3 和 4。但是，下面所示的程序版本表明，通过调用成员函数 begin() 立即访问第一个元素，该函数将迭代器定位在列表的开头。

```cpp
#include <iostream>
using namespace std;
#include <list>

int main () {
std::list<double> doubleList;
doubleList = (std::list<double>)NULL;
std::list<double>::iterator Lptr;
double num;
while ( cout << "Enter a number: ", cin >> num,
    !cin.eof() && cin.good() )
    doubleList.push_back (num);
if (!doubleList.empty()) {
    for (Lptr = doubleList.begin();
        Lptr != doubleList.end(); ++Lptr)
        cout << *Lptr << " ";
    cout << endl;
    doubleList.erase (doubleList.begin(), doubleList.end());
    for (Lptr = doubleList.begin();
        Lptr != doubleList.end(); ++Lptr)
        cout << *Lptr << " ";
    cout << endl;
    doubleList.erase (doubleList.begin(), doubleList.end());
    if ( doubleList.empty() )
        cout << "List is now empty" << endl;
}
return 0;
}
```

```
Enter a number: 1
Enter a number: 2
Enter a number: 3
Enter a number: 4
Enter a number: ^Z
^Z
1 2 3 4
2 3 4
List is now empty
```

## 20.6 向量

向量是一个由从前到后构建的一系列条目组成的对象。

在 **向量** 对象实例化后，元素通过 **push_back** 方法输入到其中。向量类包含两个方法，分别与向量对象的填充以及可用于它的已分配内存相关。**size()** 方法报告当前驻留在 **向量** 对象中的元素数量，而 **capacity()** 方法报告可以分配给当前分配给向量的堆内存的元素数量。

下面的示例演示了 **int** 向量对象的实例化。此外，为 **向量** 类定义了迭代器。在下面的示例中，实例化了一个 **const_iterator** 对象，以使用 **begin()** 和 **end()** 方法报告向量的内容。随后，实例化了一个 **reverse_iterator** 对象，并使用 **rbegin()** 和 **rend()** 方法以逆序报告向量的内容。

```cpp
#include <iostream>
using namespace std;
#include <vector>

int main ( )
{
std::vector<int> v;
cout << "The initial size of vector is: " << v.size( ) << endl
<< "The initial capacity of vector is: " << v.capacity( )
<< endl;
v.push_back (1);
v.push_back (2);
v.push_back (3);
cout << "After adding three elements the size of vector now is : "
<< v.size( ) << endl
<< "The capacity of vector now is : " << v.capacity( ) << endl
<< "Contents of vector displayed using iterator: ";
std::vector<int>::const_iterator pf; // declare iterator object
```
