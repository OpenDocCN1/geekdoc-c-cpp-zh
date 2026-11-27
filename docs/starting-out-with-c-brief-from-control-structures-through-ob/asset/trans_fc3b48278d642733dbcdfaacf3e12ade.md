

```cpp
// Use the prefix ++ operator.
cout << "Demonstrating prefix ++ operator.\n";
for (count = 0; count < 12; count++)
{
    first = ++second;
    cout << "first: " << first.getFeet() << " feet, ";
    cout << first.getInches() << " inches. ";
    cout << "second: " << second.getFeet() << " feet, ";
    cout << second.getInches() << " inches.\n";
}
// Use the postfix ++ operator.
cout << "\nDemonstrating postfix ++ operator.\n";
for (count = 0; count < 12; count++)
{
    first = second++;
    cout << "first: " << first.getFeet() << " feet, ";
    cout << first.getInches() << " inches. ";
    cout << "second: " << second.getFeet() << " feet, ";
    cout << second.getInches() << " inches.\n";
}
return 0;
}
```

## 程序输出

演示前置 ++ 运算符。
first: 1 英尺 6 英寸。second: 1 英尺 6 英寸。
first: 1 英尺 7 英寸。second: 1 英尺 7 英寸。
first: 1 英尺 8 英寸。second: 1 英尺 8 英寸。
first: 1 英尺 9 英寸。second: 1 英尺 9 英寸。
first: 1 英尺 10 英寸。second: 1 英尺 10 英寸。
first: 1 英尺 11 英寸。second: 1 英尺 11 英寸。
first: 2 英尺 0 英寸。second: 2 英尺 0 英寸。
first: 2 英尺 1 英寸。second: 2 英尺 1 英寸。
first: 2 英尺 2 英寸。second: 2 英尺 2 英寸。
first: 2 英尺 3 英寸。second: 2 英尺 3 英寸。
first: 2 英尺 4 英寸。second: 2 英尺 4 英寸。
first: 2 英尺 5 英寸。second: 2 英尺 5 英寸。

演示后置 ++ 运算符。
first: 2 英尺 5 英寸。second: 2 英尺 6 英寸。
first: 2 英尺 6 英寸。second: 2 英尺 7 英寸。
first: 2 英尺 7 英寸。second: 2 英尺 8 英寸。
first: 2 英尺 8 英寸。second: 2 英尺 9 英寸。
first: 2 英尺 9 英寸。second: 2 英尺 10 英寸。
first: 2 英尺 10 英寸。second: 2 英尺 11 英寸。
first: 2 英尺 11 英寸。second: 3 英尺 0 英寸。
first: 3 英尺 0 英寸。second: 3 英尺 1 英寸。
first: 3 英尺 1 英寸。second: 3 英尺 2 英寸。
first: 3 英尺 2 英寸。second: 3 英尺 3 英寸。
first: 3 英尺 3 英寸。second: 3 英尺 4 英寸。
first: 3 英尺 4 英寸。second: 3 英尺 5 英寸。

## 检查点

- 14.14 假设有一个名为 Pet 的类。编写 Pet 类重载 = 运算符的成员函数原型。
- 14.15 假设 dog 和 cat 是已重载 = 运算符的 Pet 类的实例。将以下语句重写为函数调用表示法，而不是运算符表示法：
- dog = cat;
- 14.16 重载的 = 运算符返回 void 有什么缺点？
- 14.17 描述 this 指针的用途。
- 14.18 this 指针会自动传递给哪种类型的函数？
- 14.19 假设有一个名为 Animal 的类，它重载了 = 和 + 运算符。在以下语句中，假设 cat、tiger 和 wildcat 都是 Animal 类的实例：
- wildcat = cat + tiger;
- 在三个对象 wildcat、cat 或 tiger 中，哪个对象调用了 operator+ 函数？哪个对象作为参数传递给该函数？
- 14.20 在一元运算符函数中使用虚拟参数向编译器指示什么？

## 重载关系运算符

除了赋值运算符和数学运算符外，关系运算符也可以重载。此功能允许在使用关系表达式的语句中比较类，例如：

```
if (distance1 < distance2)
{
    ... code ...
}
```

重载的关系运算符与其他二元运算符的实现方式相同。唯一的区别是，关系运算符函数应始终返回 true 或 false 值。Student Source Code Folder Chapter 14\FeetInches Version 3 中的 FeetInches 类包含重载 >、< 和 == 关系运算符的函数。以下是重载 > 运算符的函数：

```
bool FeetInches::operator > (const FeetInches &right)
{
    bool status;
    if (feet > right.feet)
        status = true;
    else if (feet == right.feet && inches > right.inches)
        status = true;
    else
        status = false;
    return status;
}
```

如您所见，该函数将 feet 成员（以及必要时的 inches 成员）与参数进行比较。如果调用对象包含大于参数的值，则返回 true。否则，返回 false。

以下是重载 < 运算符的代码：

```
bool FeetInches::operator < (const FeetInches &right)
{
   bool status;

   if (feet < right.feet)
      status = true;
   else if (feet == right.feet && inches < right.inches)
      status = true;
   else
      status = false;

   return status;
}
```

以下是重载 == 运算符的代码：

```
bool FeetInches::operator == (const FeetInches &right)
{
   bool status;

   if (feet == right.feet && inches == right.inches)
      status = true;
   else
      status = false;

   return status;
}
```

程序 14-10 演示了这些重载的运算符。（该文件也存储在 Student Source Code Folder Chapter 14\\FeetInches Version 3 中。）

## 程序 14-10

```
1 // This program demonstrates the FeetInches class's overloaded
2 // relational operators.
3
4 #include <iostream>
5 #include "FeetInches.h"
6
7 using namespace std;
8
9 int main()
10 {
11    int feet, inches; // To hold input for feet and inches
12
13    // Create two FeetInches objects. The default arguments
14    // for the constructor will be used.
15    FeetInches first, second;
16
17    // Get a distance from the user.
18    cout << "Enter a distance in feet and inches: ";
19    cin >> feet >> inches;
```

## 程序 14-10（续）

```
// Store the distance in first.
first.setFeet(feet);
first.setInches(inches);

// Get another distance.
cout << "Enter another distance in feet and inches: ";
cin >> feet >> inches;

// Store the distance in second.
second.setFeet(feet);
second.setInches(inches);

// Compare the two objects.
if (first == second)
    cout << "first is equal to second.\n";
if (first > second)
    cout << "first is greater than second.\n";
if (first < second)
    cout << "first is less than second.\n";

return 0;
}
```

- **以粗体显示示例输入的程序输出**
- 输入英尺和英寸的距离：**6 5 [回车]**
- 输入另一个英尺和英寸的距离：**3 10 [回车]**
- first 大于 second。
- 
- **以粗体显示不同示例输入的程序输出**
- 输入英尺和英寸的距离：**5 5 [回车]**
- 输入另一个英尺和英寸的距离：**5 5 [回车]**
- first 等于 second。
- 
- **以粗体显示不同示例输入的程序输出**
- 输入英尺和英寸的距离：**3 4 [回车]**
- 输入另一个英尺和英寸的距离：**3 7 [回车]**
- first 小于 second。

## 重载 << 和 >> 运算符

重载数学运算符和关系运算符使您能够用类对象编写这类表达式，就像使用整数、浮点数和其他内置数据类型一样自然。但是，如果对象的主要数据成员是私有的，您仍然需要显式调用成员函数将它们的值发送到 cout。例如，假设 distance 是一个 FeetInches 对象。以下语句显示其内部值：

```
cout << distance.getFeet() << " feet, ";
cout << distance.getInches() << " inches";
```

还需要显式调用成员函数来设置 FeetInches 对象的数据。例如，以下语句将 distance 对象设置为用户指定的值：

```
cout << "Enter a value in feet: ";
cin >> f;
distance.setFeet(f);
cout << "Enter a value in inches: ";
cin >> i;
distance.setInches(i);
```

通过重载流插入运算符 (<<)，您可以将 distance 对象发送到 cout，如以下代码所示，屏幕输出将自动以正确的方式格式化。

```
cout << distance;
```

同样，通过重载流提取运算符 (>>)，distance 对象可以直接从 cin 获取值，如下所示。

```
cin >> distance;
```

但是，重载这些运算符的方式与重载其他运算符略有不同。这些运算符实际上是 C++ 运行时库中定义的 ostream 和 istream 类的一部分。（cout 和 cin 对象是 ostream 和 istream 的实例。）您必须编写运算符函数来重载 << 的 ostream 版本和 >> 的 istream 版本，以便它们可以直接与 FeetInches 之类的类一起使用。Student Source Code Folder Chapter 14\FeetInches Version 4 中的 FeetInches 类包含重载 << 和 >> 运算符的函数。以下是重载 << 运算符的函数：

```
ostream& operator<< (ostream &strm, const FeetInches &obj)
{
    strm << obj.feet << " feet, " << obj.inches << " inches";
    return strm;
}
```

请注意，该函数有两个参数：一个 ostream 引用对象和一个 const FeetInches 引用对象。ostream 参数将是 << 运算符左侧实际 ostream 对象的引用。第二个参数是对 FeetInches 对象的引用。该参数将引用 << 运算符右侧的对象。此函数告诉 C++ 如何处理具有以下形式的任何表达式：

```
ostream& object << FeetInchesObject
```

因此，当 C++ 遇到以下语句时，它将调用重载的 operator<< 函数：

```
cout << distance;
```

请注意，该函数的返回类型是 ostream &。这意味着该函数返回对 ostream 对象的引用。当执行 return strm; 语句时，它返回的不是 strm 的副本，而是对其的引用。这允许您使用重载的 << 运算符将多个表达式链接在一起，例如：

```
cout << distance1 << " " << distance2 << endl;
```

以下是重载流提取运算符以与 FeetInches 类一起使用的函数：

