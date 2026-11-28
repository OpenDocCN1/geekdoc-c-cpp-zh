

```
// ***************************************************************
// Constructor for SimpleVector class. Sets the size
// of the array and allocates memory for it.
// ***************************************************************
//
template <class T>
SimpleVector<T>::SimpleVector(int s)
{
   arraySize = s;
   aptr = make_unique<T[]>(s);
   for (int count = 0; count < arraySize; count++)
      aptr[count] = T();
}
//
// Copy Constructor for SimpleVector class.
// ***************************************************************
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector &obj)
{
   arraySize = obj.arraySize;
   aptr = make_unique<T[]>(arraySize);
   for (int count = 0; count < arraySize; count++)
      aptr[count] = obj[count];
}

// ***************************************************************
// Overloaded [] operator. The argument is a subscript.
// This function returns a reference to the element
// in the array indexed by the subscript.
// ***************************************************************
template <class T>
T &SimpleVector<T>::operator[](int sub)
{
   if (sub < 0 || sub >= arraySize)
      throw IndexOutOfRangeException(sub);
   return aptr[sub];
}
//
// prints all the entries is the array.
// ***************************************************************
template <class T>
void SimpleVector<T>::print() const
{
   for (int k = 0; k < arraySize; k++)
      cout << aptr[k] << " ";
   cout << endl;
}
```

程序 16-11 演示了 SimpleVector 模板。

### 程序 16-11

```
// This program demonstrates the SimpleVector template.
#include <iostream>

#include "SimpleVector.h"
using namespace std;

int main()
{
   const int SIZE = 10;

   SimpleVector<int> intTable(SIZE);
   SimpleVector<double> doubleTable(SIZE);

   // Store values in the arrays
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x] = (x * 2);
      doubleTable[x] = (x * 2.14);
   }

   // Display the values in the arrays
   cout << "These values are in intTable:\n";
   intTable.print();
   cout << "These values are in doubleTable:\n";
   doubleTable.print();

   // Use the built-in + operator on array elements
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x] = intTable[x] + 5;
      doubleTable[x] = doubleTable[x] + 1.5;
   }

   // Display the values in the array
   cout << "These values are in intTable:\n";
   intTable.print();
   cout << "These values are in doubleTable:\n";
   doubleTable.print();

   // Use the built-in ++ operator on array elements
   for (int x = 0; x < SIZE; x++)
   {
      intTable[x]++;
      doubleTable[x]++;
   }

   // Display the values in the array
   cout << "These values are in intTable:\n";
   intTable.print();
   cout << "These values are in the doubleTable:\n";
   doubleTable.print();
   cout << endl;
   return 0;
}
```

### 程序 16-11（续）

```
Program Output
These values are in intTable:
0 2 4 6 8 10 12 14 16 18
These values are in doubleTable:
0 2.14 4.28 6.42 8.56 10.7 12.84 14.98 17.12 19.26
These values are in intTable:
5 7 9 11 13 15 17 19 21 23
These values are in doubleTable:
1.5 3.64 5.78 7.92 10.06 12.2 14.34 16.48 18.62 20.76
These values are in intTable:
6 8 10 12 14 16 18 20 22 24
These values are in the doubleTable:
2.5 4.64 6.78 8.92 11.06 13.2 15.34 17.48 19.62 21.76
```

> 注意：包含模板代码的文件已包含在包含驱动程序代码的文件中，以避免链接使用模板的单独编译文件的复杂性。

## 16.4 类模板与继承

继承可以应用于类模板。例如，在以下模板中，SearchableVector 派生自 SimpleVector 类。

```
Contents of SearchVect.h
1 #include "SimpleVector.h"
2
3 template <class T>
4 class SearchableVector : public SimpleVector<T>
5 {
6 public:
7 // Constructor.
8 SearchableVector(int s) : SimpleVector<T>(s)
9 {
10 // Copy constructor.
11 SearchableVector(const SearchableVector &);
12 // Additional constructor.
13 SearchableVector(const SimpleVector<T> &obj) :
14 SimpleVector<T>(obj) { }
15 int findItem(T);
16 };
17
18 //***************************************************************
19 // Definition of the copy constructor. *
20 //***************************************************************
21 template <class T>
22 SearchableVector<T>::
SearchableVector(const SearchableVector &obj) :
   SimpleVector<T>(obj)
{
}
********************************************************************
// findItem takes a parameter of type T *
// and searches for it within the array. *
********************************************************************
template <class T>
int SearchableVector<T>::findItem(T item)
{
   for (int count = 0; count < this->size(); count++)
   {
      if (this->operator[](count) == item)
         return count;
   }
   return -1;
}
```

让我们通过这个示例来更仔细地查看从模板基类派生类的过程。首先，我们必须向编译器指示，我们正在基于另一个已存在的类模板定义一个新的类模板：

```
template <class T>
class SearchableVector : public SimpleVector<T>
{
   // Members of the class will go here
};
```

这里正在定义的新类模板是 SearchableVector，而现有的基类模板是 SimpleVector<T>。该类有三个构造函数。这里显示的第一个构造函数，

```
SearchableVector(int size) : SimpleVector<T>(size){ }
```

旨在动态分配包含 size 个类型为 T 的元素的数组，其方法是调用基类构造函数并将参数 size 传递给它。该构造函数将创建指定大小的数组，所有元素均初始化为类型 T 的默认值。该类还有另一个构造函数，

```
SearchableVector(const SimpleVector<T> &obj): SimpleVector<T>(obj){ }
```

它以基类对象作为参数，该对象的副本将被搜索。该构造函数仅将其参数传递给基类的复制构造函数。剩余的构造函数是 SearchableVector 类的复制构造函数，

```
SearchableVector(const SearchableVector<T> &obj): SimpleVector<T>(obj){ }
```

由于 SearchableVector 的初始化与 SimpleVector 相同，SearchableVector 复制构造函数仅将其参数传递给其基类的复制构造函数。成员函数 findItem 以类型 T 的项作为其参数，并返回该项在数组中的位置。如果在数组中未找到该项，则返回值 -1。

程序 16-12 通过在两个 SearchableVector 对象中存储值，然后在每个对象中搜索特定值来演示该类。

### 程序 16-12

```
// This program demonstrates the SearchableVector template.
#include <iostream>
#include "searchvec.h"
using namespace std;

int main()
{
    const int SIZE = 10;
    SearchableVector<int> intTable(SIZE);
    SearchableVector<double> doubleTable(SIZE);

    // Store values in the vectors
    for (int x = 0; x < SIZE; x++)
    {
        intTable[x] = (x * 2);
        doubleTable[x] = (x * 2.14);
    }

    // Display the values in the vectors
    cout << "These values are in intTable.\n";
    for (int x = 0; x < SIZE; x++)
        cout << intTable[x] << " ";
    cout << endl;
    cout << "These values are in doubleTable.\n";
    for (int x = 0; x < SIZE; x++)
        cout << doubleTable[x] << " ";
    cout << endl;

    // Now search for values in the vectors
    int result;
    cout << "Searching for 6 in intTable.\n";
    result = intTable.findItem(6);
    if (result == -1)
        cout << "6 was not found in intTable.\n";
    else
    {
        cout << "6 was found at subscript "
             << result << endl;
    }

    cout << "Searching for 12.84 in doubleTable.\n";
    result = doubleTable.findItem(12.84);
    if (result == -1)
        cout << "12.84 was not found in doubleTable.\n";
    else
    {
        cout << "12.84 was found at subscript "
             << result << endl;
    }
}

