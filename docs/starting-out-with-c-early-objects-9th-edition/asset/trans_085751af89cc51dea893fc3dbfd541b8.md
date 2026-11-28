

## 程序 11-7（续）

```
Contents of Pr11-7.cpp
1 // This program demonstrates the deficiencies of
2 // the default copy constructor.
3 #include <iostream>
4 #include <iomanip>
5 #include "NumberArray.h"
6 using namespace std;
7
8 int main()
9 {
10 // Create an object
11 NumberArray first(3, 10.5);
12
13 // Make a copy of the object
14 NumberArray second = first;
15
16 // Display the values of the two objects
17 cout << setprecision(2) << fixed << showpoint;
18 cout << "Value stored in first object is ";
19 first.print();
20 cout << endl << "Value stored in second object is ";
21 second.print();
22 cout << endl << "Only the value in second object "
23 << "will be changed." << endl;
24
25 // Now change the value stored in the second object
26 second.setValue(20.5);
27
28 // Display the values stored in the two objects
29 cout << "Value stored in first object is ";
30 first.print();
31 cout << endl << "Value stored in second object is ";
32 second.print();
33
34 return 0;
35 }
```

## 程序输出

第一个对象中存储的值是 10.50 10.50 10.50
第二个对象中存储的值是 10.50 10.50 10.50
只有第二个对象中的值将被更改。
第一个对象中存储的值是 20.50 20.50 20.50
第二个对象中存储的值是 20.50 20.50 20.50

更改一个对象中的数据会导致另一个对象也发生变化，其原因是默认复制构造函数执行的成员逐个赋值将第一个对象中指针的值复制到第二个对象中的指针，使两个指针都指向相同的数据。因此，当其中一个对象通过其指针更改数据时，也会影响另一个对象。图 11-3 说明了这一点。

## 图 11-3

![](img/b0fd593dc94af7459b788a558d2ae110_760_0.png)

两个指针指向同一内存位置这一事实，也会在两个对象的析构函数尝试释放相同内存时导致问题（这就是为什么上面类中的析构函数代码被注释掉的原因）。一般来说，带有指针成员的类在编译器提供的默认复制构造函数下无法正确运行。必须为其提供由程序员编写的复制构造函数。

## 程序员定义的复制构造函数

程序员可以为类定义复制构造函数。程序员定义的复制构造函数必须有一个参数，即对同一类的引用。因此，在前面的示例中，复制构造函数的原型将是

```
NumberArray::NumberArray(const NumberArray &obj)
```

复制构造函数通过在执行复制之前为新对象的指针分配独立内存，避免了默认复制构造函数的问题：

```
NumberArray::NumberArray(const NumberArray &obj)
{
   arraySize = obj.arraySize;
   aPtr = new double[arraySize];
   for(int index = 0; index < arraySize; index++)
      aPtr[index] = obj.aPtr[index];
}
```

复制构造函数不应更改正在复制的对象，因此它将其参数声明为 const。程序 11-8 演示了修改为包含复制构造函数的 NumberArray 类的用法。类声明在 NumberArray2.h 文件中，其成员函数的实现给在 NumberArray2.cpp 中。

## 程序 11-8

## 程序 11-8（续）

```
~NumberArray() { if (arraySize > 0) delete [] aPtr; }
void print() const;
void setValue(double value);
};
```

## NumberArray2.cpp 的内容

```
#include <iostream>
#include "NumberArray2.h"
using namespace std;
//***************************************************************
// Copy constructor allocates a new *
// array and copies into it the entries *
// of the array in the other object. *
//***************************************************************
NumberArray::NumberArray(const NumberArray &obj)
{
 arraySize = obj.arraySize;
 aPtr = new double[arraySize];
 for(int index = 0; index < arraySize; index++)
 aPtr[index] = obj.aPtr[index];
}
//***************************************************************
// Constructor allocates an array of the *
// given size and sets all its entries to the *
// given value. *
//***************************************************************
NumberArray::NumberArray(int size, double value)
{
 arraySize = size;
 aPtr = new double[arraySize];
 setValue(value);
}
//***************************************************************
// Sets all the entries of the array to the same value. *
//***************************************************************
void NumberArray::setValue(double value)
{
 for(int index = 0; index < arraySize; index++)
 aPtr[index] = value;
}
//***************************************************************
// Prints all the entries of the array. *
//***************************************************************
void NumberArray::print() const
{
 for(int index = 0; index < arraySize; index++)
 cout << aPtr[index] << " ";
}
```

## 程序 11-8（续）

```
Contents of Pr11-8.cpp
1 // This program demonstrates the use of copy constructors.
2 #include <iostream>
3 #include <iomanip>
4 #include "NumberArray2.h"
5
6 using namespace std;
7
8 int main()
9 {
10 NumberArray first(3, 10.5);
11
12 //Make second a copy of first object
13 NumberArray second = first;
14
15 // Display the values of the two objects
16 cout << setprecision(2) << fixed << showpoint;
17 cout << "Value stored in first object is ";
18 first.print();
19 cout << "\nValue stored in second object is ";
20 second.print();
21 cout << "\nOnly the value in second object will "
22 << "be changed.\n";
23
24 //Now change value stored in second object
25 second.setValue(20.5);
26
27 // Display the values stored in the two objects
28 cout << "Value stored in first object is ";
29 first.print();
30 cout << endl << "Value stored in second object is ";
31 second.print();
32 return 0;
33 }
```

## 程序输出

第一个对象中存储的值是 10.50 10.50 10.50
第二个对象中存储的值是 10.50 10.50 10.50
只有第二个对象中的值将被更改。
第一个对象中存储的值是 10.50 10.50 10.50
第二个对象中存储的值是 20.50 20.50 20.50

> 注意：复制构造函数必须具有一个对同一类的引用作为参数。忘记标识引用参数的 & 会导致编译器错误。此外，参数应为 const 引用，因为复制构造函数不应修改正在复制的对象。

复制构造函数也会在函数调用中按值传递对象时，由编译器自动调用以创建对象的副本。正是出于这个原因，传递给复制构造函数的参数必须按引用传递；如果在调用构造函数时按值传递，那么构造函数将立即需要再次被调用以创建要按值传递的副本，从而导致对构造函数的无休止调用链。

## 复制构造函数的调用

每当使用同一类的另一个对象来初始化对象时，系统都会自动调用复制构造函数。例如，Rectangle 类的复制构造函数会针对以下每个初始化语句被调用：

```
Rectangle box(5, 10);
Rectangle b = box; // Initialization statement
Rectangle b1(box); // Initialization statement
```

当函数调用接收类类型的值参数时，也会自动调用复制构造函数。例如，对于形式如下的函数

```
void fun(Rectangle rect)
{
}
```

诸如

```
fun(box);
```

将导致调用 Rectangle 复制构造函数。最后，每当函数按值返回类的对象时，都会自动调用复制构造函数。因此，在函数

```
Rectangle makeRectangle()
{
    Rectangle rect(12, 3);
    return rect;
}
```

复制构造函数将在执行 return 语句时被调用。这是因为 return 语句必须创建对象的临时非局部副本，以便在函数返回后对调用者可用。总结一下，类的复制构造函数在以下情况被调用：

- 正在使用同一类的对象初始化变量
- 函数以类类型的值参数被调用
- 函数正在返回一个类对象的值

> 注意：当类的参数按引用或通过指针传递时，不会调用复制构造函数；当函数返回指向类对象的引用或指针时，也不会调用复制构造函数。

