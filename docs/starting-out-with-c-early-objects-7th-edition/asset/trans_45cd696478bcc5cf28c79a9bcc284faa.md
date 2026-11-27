
因为 ostream 参数绝不应该按值传递。

此外，流插入运算符应该返回其流参数，以便多个输出表达式可以链接在一起，如下所示

```cpp
cout << b[0] << ' ' << b[1] << endl;
cout << *c << ' ' << *c << ' ' << c;
```

综合以上所有内容，我们可以看到流插入运算符应该这样编写

```cpp
ostream &operator<<(ostream &output, Length &l) {
 output << l.getFeet() << " ft. " << l.getInches() << " inches";
 return output;
}
```

重载流输出运算符很有用，因为它允许在输出期间为复杂类的各个字段加上标签。

重载流输入运算符类似，只是表示要读入对象的类参数必须按引用传递。因此，流输入运算符的头部如下所示：

```cpp
istream &operator>>(istream &in, Length &l);
```

该函数的完整实现可以在以下 Length.cpp 列表的第 3-18 行中找到。乍一看，该函数似乎很有用，因为它免除了程序员在用户在屏幕和键盘上输入数据时为对象的不同部分发出提示的必要性。然而，请注意，该运算符可以用于从非键盘源（例如文件或网络连接）读取 Length 对象。

```cpp
#ifndef LENGTH_H
#define LENGTH_H

#define LENGTH_MAX
using namespace std;

class Length
{
private:
    int len_inches;

public:
    Length(int feet, int inches) {
    setlength(feet, inches);
    }
    Length(int inches) {
    setlength(0, inches);
    }
    int getfeet() { return len_inches / 12; }
    int getinches() { return len_inches % 12; }
    void setlength(int feet, int inches);
};

// Overloaded arithmetic and relational operators
friend Length operator+(const Length &a, Length b);
friend Length operator-(const Length &a, Length b);
friend bool operator==(const Length &a, Length b);
friend bool operator<(const Length &a, Length b);
Length operator++(int);
Length operator--(int);
Length operator++();
Length operator--();

// Overloaded stream input and output operators
friend ostream &operator<<(ostream &out, Length &a);
friend istream &operator>>(istream &in, Length &a);

#endif
```

```cpp
// Contents of Length1.cpp
#include "Length1.h"

// Overloaded stream extraction operator >> *
/*
istream operator>>(istream& in, Length& in)
{
    // Prompt for and read the object data
    cout << "Enter feet: ";
    in >> feet;
    cout << "Enter inches: ";
    in >> inches;

    // Modify the object a with the data and return
    a.setLength(feet, inches);
    return in;
}

// Overloaded stream insertion operator << *
/*
ostream operator<<(ostream& out, Length a)
{
    out << "a.getfeet() = " << feet, " << a.getinches() << " inches"
    return out;
}

// Overloaded prefix ++ operator *
/*
```

```cpp
//************** Length Length::operator+() **************
Length Length::operator+()
{
    len_inches +=;
    return *this;
}
```

```cpp
//************** Overloaded postfix ++ operator **************
Length Length::operator++(int)
{
    Length temp = *this;
    len_inches++;
    return temp;
}
```

```cpp
//************** Overloaded operator - **************
Length operator-(Length a, Length b)
{
    return Length(a.len_inches - b.len_inches);
}
```

```cpp
//************** Overloaded operator - **************
Length operator-(Length a, Length b)
{
    return Length(a.len_inches - b.len_inches);
}
```

```cpp
//************** Overloaded operator == **************
bool operator==(Length a, Length b)
{
    return a.len_inches == b.len_inches;
}
```

```cpp
//************** Overloaded operator < **************
bool operator<(Length a, Length b)
{
    return a.len_inches < b.len_inches;
}
```

## 程序 11-11

```cpp
// This program demonstrates the Length class's overloaded
// prefix ++, prefix --, and stream operators.
#include <iostream>
#include "Length.h"
using namespace std;

int main()
{
   Length feet1(0, 0), feet2(0, 0);

   // Demonstrate prefix ++ operator.
   cout << "Demonstrating prefix ++ operator and output operator.\n";
   cout << "First " << feet1 << " Second " << feet2 << endl;

   feet1 = ++feet1;
   feet2 = ++feet2;
   cout << "First " << feet1 << " Second " << feet2 << endl;

   // Demonstrate prefix -- operator and output operator.
   cout << "Demonstrating prefix -- operator and output operator.\n";
   cout << "First " << feet1 << " Second " << feet2 << endl;

   feet1 = --feet1;
   feet2 = --feet2;
   cout << "First " << feet1 << " Second " << feet2 << endl;

   return 0;
}
```

```cpp
// Demonstrating input and output operators.
#include <iostream>
#include "Length.h"
using namespace std;

int main()
{
   Length feet1(0, 0), feet2(0, 0);

   cout << "Demonstrating input and output operators.\n";
   cout << "Enter feet: ";
   cin >> feet1;
   cout << "Enter inches: ";
   cin >> feet2;
   cout << "You entered " << feet1 << " feet, " << feet2 << " inches.\n";
   return 0;
}
```

## 程序输出（示例输入以粗体显示）

```
Demonstrating prefix ++ operator and output operator.
First 1 feet, 10 inches. Second 1 feet, 10 inches.
Enter a Distance in feet and inches.
Feet: 2 Inches: 12
First 2 feet, 12 inches. Second 2 feet, 12 inches.
First 2 feet, 1 inches. Second 2 feet, 1 inches.
First 2 feet, 1 inches. Second 2 feet, 1 inches.
Demonstrating prefix ++ operator and output operator.
First 2 feet, 1 inches. Second 2 feet, 1 inches.
Enter a Distance in feet and inches.
Feet: 2 Inches: 12
First 2 feet, 1 inches. Second 2 feet, 1 inches.
First 2 feet, 1 inches. Second 2 feet, 1 inches.
First 2 feet, 1 inches. Second 2 feet, 1 inches.
Demonstrating input and output operators.
Enter feet: 1[Enter]
Enter inches: 4[Enter]
You entered 3 feet, 4 inches.
```

## 重载 [] 运算符

除了传统运算符之外，C++ 允许你更改 [] 符号的工作方式。这使你能够编写具有类似数组行为的类。例如，string 类重载了 [] 运算符，因此你可以访问 string 类对象中存储的单个字符。假设程序中存在以下定义：

```cpp
string name = "William";
```

字符串中的第一个字符 W 存储在 name[0] 中，因此以下语句将在屏幕上显示 W：

```cpp
cout << name[0];
```

程序 11-12 进一步演示了 string 类的重载 [] 运算符。

## 程序 11-12

```cpp
// This program demonstrates the string class's.
// overloaded [] operator.
#include <iostream>
#include <string> // Required for the string class
#include <cctype> // Required for toupper
using namespace std;

int main()
{
string name = "WILLIAM";
cout << "Here are the letters in your name:\n";
for (int count = 0; count < name.length(); count++)
cout << name[count] << " ";
cout << endl << endl;

cout << "Enter a character and press [Enter]: ";
cin >> name[0];
cout << name << endl;

for (int count = 0; count < name.length(); count++)
name[count] = toupper(name[count]);

cout << "Here are the letters in your name:\n";
for (int count = 0; count < name.length(); count++)
cout << name[count] << " ";
cout << endl << endl;

return 0;
}
```

## 程序输出（输出以粗体显示）

```
Here are the letters in your name:
W i l l i a m
Enter a character and press [Enter]: l
There are 2 l's
The letters in your name:
W i l l i a m
```

你可以使用重载的 [] 运算符创建一个数组类，如下所示。该类
的行为类似于常规数组，但执行了 C++
所缺少的几项检查。它还比常规整型
数组具有多项其他增强功能。

```cpp
class IntArray
{
private:
int *aptr; // Pointer
int arraySize; // Array size
void subError(); // Handles
// subscripts out of range
public:
IntArray(int); // Constructor
IntArray(const IntArray &); // Copy constructor
~IntArray(); // Destructor
int size() const; // Returns
// array size
int &operator[](int); // Overloaded
// [] operator
};
```
