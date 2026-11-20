
else
    retItem = list[location];
} //end retrieveAt

```cpp
template <class elemType>
arrayListType<elemType>::arrayListType(int size)
{
    if (size < 0)
    {
        cout << "The array size must be positive. Creating "
             << "an array of the size 100. " << endl;

        maxSize = 100;
    }
    else
        maxSize = size;

    length = 0;

    list = new elemType[maxSize];
}
```

```cpp
template <class elemType>
arrayListType<elemType>::~arrayListType()
{
    delete [] list;
}
```

接下来，因为我们为类 arrayListType 重载了赋值，我们给出重载赋值运算符的函数模板定义。

```cpp
template <class elemType>
const arrayListType<elemType>& arrayListType<elemType>::
    operator=(const arrayListType<elemType>& otherList)
{
    if (this != &otherList)      //avoid self-assignment
    {
        delete [] list;
        maxSize = otherList.maxSize;
        length = otherList.length;

        list = new elemType[maxSize];

        for (int i = 0; i < length; i++)
            list[i] = otherList.list[i];
    }

    return *this;
}
```

我们将其作为练习留给你，为类 arrayListType 提供其余函数模板的定义。（参见本章末尾的编程练习 20）。

回顾，类 arrayListType 是一个抽象类。因此其对象不能被实例化。接下来我们描述从类 arrayListType 派生的非抽象类 unorderedArrayListType。

```cpp
template <class elemType>
class unorderedArrayListType: public arrayListType<elemType>
{
public:
    void insertAt(int location, const elemType& insertItem);
    void insertEnd(const elemType& insertItem);
    void replaceAt(int location, const elemType& repItem);
    int seqSearch(const elemType& searchItem) const;
    void remove(const elemType& removeItem);

    unorderedArrayListType(int size = 100);
    //Constructor
};
```

与类 arrayListType 的情况一样，类 unorderedArrayListType 的成员函数定义与第 12 章中给出的类似。例如，函数 insertEnd、seqSearch、replaceAt 和 remove 以及构造函数的定义如下：

```cpp
template <class elemType>
void unorderedArrayListType<elemType>::insertEnd
(const elemType& insertItem)
{
    if (length >= maxSize) //the list is full
        cout << "Cannot insert in a full list." << endl;
    else
    {
        list[length] = insertItem; //insert the item at the end
        length++; //increment the length
    }
} //end insertEnd
```

```cpp
template <class elemType>
int unorderedArrayListType<elemType>::seqSearch
(const elemType& searchItem) const
{
    int loc;
    bool found = false;

    for (loc = 0; loc < length; loc++)
        if (list[loc] == searchItem)
        {
            found = true;
            break;
        }
    if (found)
        return loc;
    else
        return -1;
} //end seqSearch
```

```cpp
template <class elemType>
void unorderedArrayListType<elemType>::remove
    (const elemType& removeItem)
{
    int loc;

    if (length == 0)
        cout << "Cannot delete from an empty list." << endl;
    else
    {
        loc = seqSearch(removeItem);

        if (loc != -1)
            removeAt(loc);
        else
            cout << "The item to be deleted is not in the list."
                << endl;
    }
} //end remove
```

```cpp
template <class elemType>
void unorderedArrayListType<elemType>::replaceAt(int location,
    const elemType& repItem)
{
    if (location < 0 || location >= length)
        cout << "The location of the item to be "
             << "replaced is out of range." << endl;
    else
        list[location] = repItem;
} //end replaceAt
```

```cpp
template <class elemType>
unorderedArrayListType<elemType>::
    unorderedArrayListType(int size)
    : arrayListType<elemType> (size)
{
}
```

我们将其作为练习留给你，为类 unorderedArrayListType 提供其余函数模板的定义。（参见本章末尾的编程练习 20。）

以下示例说明如何使用类 unorderedArrayListType 处理字符串列表。

## 示例 13-10

以下程序测试基于数组的列表的各种操作。

```cpp
#include <iostream>
#include <string>
#include "unorderedArrayListType.h"
using namespace std;

int main()
{
   unorderedArrayListType<string> stringList(25);   //Line 1
   string str;                         //Line 2
   cout << "List 3: Enter 5 strings: ";   //Line 3
   for (int count = 0; count < 5; count++)   //Line 4
   {
      cin >> str;                      //Line 5
      stringList.insertEnd(str);       //Line 6
   }
   cout << endl;                      //Line 7
   cout << "Line 8: stringList: ";    //Line 8
   stringList.print();                //Line 9
   cout << endl;                      //Line 10
   cout << "Line 11: Enter the string to be "   //Line 11
   cout << "deleted: ";               //Line 12
   cin >> str;                        //Line 13
   cout << endl;                      //Line 14
   stringList.remove(str);            //Line 15
   cout << "Line 15: After removing " << str   //Line 15
   cout << " is: ";                          //Line 16
   stringList.print();                //Line 17
   cout << endl;                      //Line 17
   cout << "Line 18: Enter the search item: "; //Line 18
   cin >> str;                               //Line 19
   cout << endl;                             //Line 20
   if (stringList.seqSearch(str) != -1)      //Line 21
   {
      cout << "Line 22: "<< str              //Line 22
      cout << " is found in stringList." << endl; //Line 23
   }
   else
   {
      cout << "Line 24: "<< str              //Line 24
      cout << " is not in stringList." << endl;
   }
   return 0;
}
```

示例运行：在此示例运行中，用户输入被高亮显示。

```
List 3: Enter 5 strings: hello sunny warm winter summer
Line 8: stringList: hello sunny warm winter summer
Line 11: Enter the string to be deleted: hello
Line 15: After removing hello stringList: sunny warm winter summer
Line 18: Enter the search item: winter
Line 22: winter found in stringList.
```

前面的程序工作原理如下。第 1 行的语句将 stringList 声明为 unorderedArrayListType 类型的对象。stringList 的成员变量 list 是一个包含 25 个分量的数组，分量类型为 string。第 2 行的语句声明字符串变量 str。第 3 行的语句提示用户输入 5 个字符串。第 5 行的语句从输入流中获取下一个字符串。第 6 行的语句使用 stringList 的成员函数 insertEnd 将字符串存储到 stringList 中。第 9 行的语句使用 stringList 的成员函数 print 输出 stringList 的元素。第 11 行的语句提示用户输入要从 stringList 中删除的字符串，第 12 行的语句从输入流中获取要删除的字符串。第 14 行的语句使用 stringList 的成员函数 remove 从 stringList 中删除该字符串。第 16 行的语句输出修改后的 stringList。

第 18 至 24 行的语句测试函数 seqSearch。

注意：随本书附带的网站包含其他程序，说明如何使用类模板 unorderedArrayListType 创建 double 元素和 clockType 对象的列表。

正如我们可以从抽象类模板 arrayListType 派生类模板 unorderedArrayListType 来操作无序列表一样，我们也可以派生类模板 orderedArrayListType 来操作有序列表。（参见本章末尾的编程练习 21。）

## 快速复习

- 1. 一个对不同数据类型具有不同含义的运算符被称为被重载。
- 2. 在 C++ 中，>> 用作流提取运算符和右移运算符。同样，<< 用作流插入运算符和左移运算符。两者都是运算符重载的示例。
- 3. 任何重载运算符的函数都称为运算符函数。
- 4. 运算符函数头的语法是：
   returnType operator operatorSymbol (parameters)

