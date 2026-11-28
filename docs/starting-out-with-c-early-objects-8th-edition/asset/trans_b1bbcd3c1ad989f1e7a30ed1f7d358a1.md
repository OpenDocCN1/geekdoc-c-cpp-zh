

## 程序 11-7（续）

### 程序 11-7.cpp 的内容

```cpp
// This program demonstrates the deficiencies of
// the default copy constructor.
#include <iostream>
#include <iomanip>
#include "NumberArray.h"
using namespace std;

int main()
{
   // Create an object
   NumberArray first(3, 10.5);

   // Make a copy of the object
   NumberArray second = first;

   // Display the values of the two objects
   cout << setprecision(2) << fixed << showpoint;
   cout << "Value stored in first object is ";
   first.print();
   cout << endl << "Value stored in second object is ";
   second.print();
   cout << endl << "Only the value in second object "
        << "will be changed." << endl;

   // Now change the  value stored in the second object
   second.setValue(20.5);

   // Display the values stored in the two objects
   cout << "Value stored in first object is ";
   first.print();
   cout << endl << "Value stored in second object is ";
   second.print();

   return 0;
}
```

### 程序输出

第一个对象中存储的值为 10.50 10.50 10.50
第二个对象中存储的值为 10.50 10.50 10.50
只有第二个对象中的值将被更改。
第一个对象中存储的值为 20.50 20.50 20.50
第二个对象中存储的值为 20.50 20.50 20.50

更改一个对象中的数据会导致另一个对象随之更改，原因在于默认复制构造函数执行的成员逐个赋值会将第一个对象中指针的值复制到第二个对象中的指针，使两个指针都指向相同的数据。因此，当其中一个对象通过其指针更改数据时，也会影响另一个对象。图 11-3 说明了这一点。

## 图 11-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_744_0.png)

两个指针指向同一内存位置这一事实，也会在两个对象的析构函数尝试释放同一内存时引起问题（这就是为什么上述类中的析构函数代码被注释掉的原因）。一般而言，带有指针成员的类在使用编译器提供的默认复制构造函数时无法正确运行。必须为其提供由程序员编写的复制构造函数。

## 程序员定义的复制构造函数

程序员可以为类定义复制构造函数。程序员定义的复制构造函数必须具有一个参数，该参数是对 *同一个* 类的引用。因此，在前面的示例中，复制构造函数的原型将是

```cpp
NumberArray::NumberArray(NumberArray &obj)
```

此复制构造函数通过在执行复制之前为新对象的指针分配独立内存，避免了默认复制构造函数的问题：

```cpp
NumberArray::NumberArray(NumberArray &obj)
{
    arraySize = obj.arraySize;
    aPtr = new double[arraySize];
    for(int index = 0; index < arraySize; index++)
        aPtr[index] = obj.aPtr[index];
}
```

程序 11-8 演示了如何使用修改为包含复制构造函数的 NumberArray 类。类声明在 NumberArray2.h 文件中，其成员函数的实现给在 NumberArray2.cpp 文件中。

## 程序 11-8

### 程序 11-8（续）

```cpp
Contents of NumberArray2.h
1 #include <iostream>
2 using namespace std;
3
4 class NumberArray
5 {
6 private:
7     double *aPtr;
8     int arraySize;
9 public:
10  NumberArray(NumberArray &);
11 NumberArray(int size, double value);
```

### 程序 11-8（续）

```cpp
12	~NumberArray() { if (arraySize > 0) delete [] aPtr; }
13	void print() const;
14	void setValue(double value);
15	};

Contents of NumberArray2.cpp
1	#include <iostream>
2	#include "NumberArray2.h"
3	using namespace std;
4
5	/**********************************************************************
6	//Copy constructor allocates a new									*
7	//array and copies into it the entries							*
8	//of the array in the other object.							*
9	/**********************************************************************
10	NumberArray::NumberArray(NumberArray &obj)
11	{
12		arraySize = obj.arraySize;
13		aPtr = new double[arraySize];
14		for(int index = 0; index < arraySize; index++)
15			aPtr[index] = obj.aPtr[index];
16	}

17	/**********************************************************************
18	//Constructor allocates an array of the							*
19	//given size and sets all its entries to the					*
20	//given value.										*
21	/**********************************************************************
22	NumberArray::NumberArray(int size, double value)
23	{
24		arraySize = size;
25		aPtr = new double[arraySize];
26		setValue(value);
27	}

28	/**********************************************************************
29	//Sets all the entries of the array to the same value. *
30	/**********************************************************************
31	void NumberArray::setValue(double value)
32	{
33		for(int index = 0; index < arraySize; index++)
34			aPtr[index] = value;
35	}

39	/**********************************************************************
40	//Prints all the entries of the array. *
41	/**********************************************************************
42	void NumberArray::print() const
43	{
44		for(int index = 0; index < arraySize; index++)
45			cout << aPtr[index] << " ";
46	}
```

### 程序 11-8（续）

```cpp
// This program demonstrates the use of copy constructors.
#include <iostream>
#include <iomanip>
#include "NumberArray2.h"
using namespace std;
int main()
{
   NumberArray first(3, 10.5);
   //Make second a copy of first object
   NumberArray second = first;
   // Display the values of the two objects
   cout << setprecision(2) << fixed << showpoint;
   cout << "Value stored in first object is ";
   first.print();
   cout << "\nValue stored in second object is ";
   second.print();
   cout << " \nOnly the value in second object will "
        << "be changed.\n";
   //Now change value stored in second object
   second.setValue(20.5);
   // Display the values stored in the two objects
   cout << "Value stored in first object is ";
   first.print();
   cout << endl << "Value stored in second object is ";
   second.print();
   return 0;
}
```

### 程序输出

第一个对象中存储的值为 10.50 10.50 10.50
第二个对象中存储的值为 10.50 10.50 10.50
只有第二个对象中的值将被更改。
第一个对象中存储的值为 10.50 10.50 10.50
第二个对象中存储的值为 20.50 20.50 20.50

> 注意：复制构造函数必须具有一个参数，该参数是对同一类的引用。忘记标识引用参数的 & 符号会导致编译器错误。

复制构造函数也会由编译器自动调用，以在函数调用中按值传递对象时创建对象的副本。正因如此，复制构造函数的参数必须按引用传递；如果在调用构造函数时按值传递参数，那么构造函数将不得不立即再次被调用，以创建按值传递的副本，从而导致对构造函数的无休止调用链。

复制构造函数还用于创建要从函数返回的对象的副本。

## 使用 const 参数

由于复制构造函数必须使用引用参数，因此它们可以访问其参数的数据。由于复制构造函数的目的是创建参数的副本，构造函数没有理由修改参数的数据。考虑到这一点，最好在参数列表中指定 const 关键字，将复制构造函数的参数设为常量。以下是一个示例：

```cpp
NumberArray::NumberArray(const NumberArray &obj)
{
    arraySize = obj.arraySize;
    aPtr = new double[arraySize];
    for(int index = 0; index < arraySize; index++)
        aPtr[index] = obj.aPtr[index];
}
```

## 复制构造函数的调用

当使用同一类的另一个对象初始化对象时，系统会自动调用复制构造函数。例如，Rectangle 类的复制构造函数会针对以下每个初始化语句被调用：

```cpp
Rectangle box(5, 10);
Rectangle b = box; // Initialization statement
Rectangle b1(box); // Initialization statement
```

当函数调用接收类类型的值参数时，也会自动调用复制构造函数。例如，对于形式如下的函数

```cpp
void fun(Rectangle rect)
{
}
```

诸如这样的调用

```cpp
fun(box);
```

将导致调用 Rectangle 复制构造函数。最后，每当函数按值返回类类型的对象时，也会自动调用复制构造函数。因此，在函数

```cpp
Rectangle makeRectangle()
{
    Rectangle rect(12, 3);
    return rect;
}
```

当执行 return 语句时，将调用复制构造函数。这是因为 return 语句必须创建对象的非局部副本，该副本将可供

