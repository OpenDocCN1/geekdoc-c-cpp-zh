

这是自赋值。当此语句在函数 operator= 的函数体中执行时：

- 1. list 表示 myList.list，maxSize 表示 myList.maxSize，length 表示 myList.length。
- 2. otherList 与 myList 相同。

第 1 行的语句销毁 list，即 myList.list，因此存放数字的数组不再存在。也就是说，它无效。问题在第 6 行。这里，表达式 list[i] = otherList.list[i] 等价于语句 myList.list[i] = myList.list[i]。因为 myList.list[i] 没有有效数据（它在第 1 行被销毁了），所以第 6 行的语句会产生垃圾值。

由此可见，函数 operator= 的定义必须防止自赋值。类 arrayClass 的 operator= 的正确定义是：

```cpp
const arrayClass& arrayClass::operator=
    (const arrayClass& otherList)
{
    if (this != &otherList)        //Line 1
    {
        delete [] list;            //Line 2
        maxSize = otherList.maxSize; //Line 3
        length = otherList.length;   //Line 4

        list = new int[maxSize];   //Line 5

        for (int i = 0; i < length; i++) //Line 6
            list[i] = otherList.list[i]; //Line 7
    }

    return *this;                  //Line 8
}
```

以下示例说明如何重载赋值运算符。

## 示例 13-8

请考虑以下类：

```cpp
class cAssignmentOprOverload
{
public:
    const cAssignmentOprOverload&
    operator=(const cAssignmentOprOverload& otherList);
    //Overload assignment operator

    void print() const;
    //Function to print the list

    void insertEnd(int item);
    //Function to insert an item at the end of the list
    //Postcondition: if the list is not full,
    // length++; list[length] = item;
    //
    // if the list is full,
    // output an appropriate message

    void destroyList();
    //Function to destroy the list
    //Postcondition: length = 0; maxSize = 0; list = NULL;

    cAssignmentOprOverload(int size = 0);
    //Constructor
    //Postcondition: length = 0; maxSize = size;
    // list is an array of size maxSize

private:
    int maxSize;
    int length;
    int *list;
};
```

类 cAssignmentOprOverload 的成员函数定义如下：

```cpp
void cAssignmentOprOverload::print() const
{
    if (length == 0)
        cout << "The list is empty." << endl;
    else
    {
        for (int i = 0; i < length; i++)
            cout << list[i] << " ";
        cout << endl;
    }
}
```

```cpp
void cAssignmentOprOverload::insertEnd(int item)
{
    if (length == maxSize)
        cout << "List is full" << endl;
    else
        list[length++] = item;
}
```

```cpp
void cAssignmentOprOverload::destroyList()
{
    delete [] list;
    list = nullptr;
    length = 0;
    maxSize = 0;
}
```

```cpp
cAssignmentOprOverload::cAssignmentOprOverload(int size)
{
    maxSize = size;
    length = 0;

    if (maxSize == 0)
        list = nullptr;
    else
        list = new int[maxSize];
}
```

```cpp
const cAssignmentOprOverload& cAssignmentOprOverload::operator=
    (const cAssignmentOprOverload& otherList)
{
    if (this != &otherList) //avoid self-assignment; Line 1
    {
        delete [] list; //Line 2
        maxSize = otherList.maxSize; //Line 3
        length = otherList.length; //Line 4

        list = new int[maxSize]; //Line 5

        for (int i = 0; i < length; i++) //Line 6
            list[i] = otherList.list[i]; //Line 7
    }

    return *this; //Line 8
}
```

重载赋值运算符的函数工作原理如下。第 1 行的语句检查对象是否在复制自身。第 2 行的语句销毁列表。第 3 行和第 4 行的语句分别将 otherList 的成员变量 maxSize 和 length 的值复制到 list 的成员变量 maxSize 和 length 中。第 5 行的语句创建用于存储数字的数组。第 6 行的 for 循环将 otherList 复制到 list 中。第 8 行的语句返回该对象的地址，因为函数 operator= 的返回类型是引用类型。

以下程序测试类 cAssignmentOprOverload：

```cpp
#include <iostream>

#include "classAssignmentOverload.h"

using namespace std;

int main()
{
    cAssignmentOprOverload intList1(10); //Line 9
    cAssignmentOprOverload intList2; //Line 10
    cAssignmentOprOverload intList3; //Line 11

    int i;                 //Line 12
    int number;            //Line 13
    cout << "Line 14: Enter 5 integers: "; //Line 14
    for (i = 0; i < 5; i++) //Line 15
    {                      //
        cin >> number;         //Line 16
        intList1.insertEnd(number); //Line 17
    }                      //
    cout << endl;          //Line 18
    cout << "Line 19: intList1: "; //Line 19
    intList1.print();      //Line 20
    intList3 = intList2 = intList1; //Line 21
    cout << "Line 22: intList2: "; //Line 22
    intList2.print();      //Line 23
    intList2.destroyList(); //Line 24
    intList2.destroyList(); //Line 25
    cout << endl;          //Line 26
    cout << "Line 26: intList2: "; //Line 27
    intList2.print();      //Line 28
    cout << "Line 28: After destroying intList2, " << "intList1: "; //Line 29
    intList1.print();      //Line 30
    cout << "Line 30: After destroying intList2, " << "intList3: "; //Line 31
    intList3.print();      //Line 32
    cout << endl;          //
    return 0;            //
}
```

**示例运行：** 在此示例运行中，用户输入被遮阴。

- 第 14 行：输入 5 个整数：8 5 3 7 2
- 第 19 行：intList1：8 5 3 7 2
- 第 22 行：intList2：8 5 3 7 2
- 第 26 行：intList2：列表为空。
- 第 28 行：销毁 intList2 后，intList1：8 5 3 7 2
- 第 30 行：销毁 intList2 后，intList3：8 5 3 7 2

第 9 行的语句创建大小为 10 的 intList1，第 10 行和第 11 行的语句创建（默认）大小为 50 的 intList2 和 intList3。第 15 行至第 17 行的语句将数据输入到 intList1 中，第 20 行的语句输出 intList1。第 21 行的语句将 intList1 复制到 intList2，然后将 intList2 复制到 intList3。第 23 行的语句输出 intList2（参见示例运行中的第 22 行，它包含第 22 行和第 23 行的输出）。第 24 行的语句销毁 intList2。第 27 行的语句输出 intList2，它是空的。（参见示例运行中的第 26 行，它包含第 26 行和第 27 行的输出。）销毁 intList2 后，程序输出 intList1 和 intList3 的内容（参见示例运行中的第 28 行和第 30 行）。示例运行清楚地表明，销毁 intList2 不影响 intList1 或 intList3，因为 intList1 和 intList3 各自拥有自己的数据。

## 重载一元运算符

重载一元运算符的过程与重载二元运算符的过程类似。唯一的区别是，对于二元运算符，运算符有两个操作数。对于一元运算符，运算符只有一个参数。因此，要为类重载一元运算符：

- 1. 如果运算符函数是类的成员，则它没有参数。
- 2. 如果运算符函数是非成员——即类的友元函数——则它有一个参数。

接下来，我们描述如何重载递增和递减运算符。

### 重载递增（++）和递减（--）运算符

递增运算符有两种形式：前递增（++u）和后递增（u++），其中 u 是一个变量，例如 int 类型。对于前递增，++u，在表达式中使用 u 的值之前，变量 u 的值先加 1。对于后递增，u 的值在加 1 之前先在表达式中使用。

重载前递增运算符。重载前递增运算符非常直接。在函数定义中，首先我们递增对象的值，然后使用指针 this 返回对象的值。

例如，假设我们为类 rectangleType 重载前递增运算符，以使矩形的长和宽各加 1。还假设运算符函数 operator++ 是类 rectangleType 的成员。那么运算符函数 operator++ 没有参数，我们使用指针 this 返回对象递增后的值：

```cpp
rectangleType rectangleType::operator++()
{
    //increment the length and width
    ++length;
    ++width;
    return *this; //return the incremented value of the object
}
```

