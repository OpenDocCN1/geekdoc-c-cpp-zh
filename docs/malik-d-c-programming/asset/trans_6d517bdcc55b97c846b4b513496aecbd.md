

## 作为非成员函数重载二元（算术或关系）运算符的一般语法

本节描述了将二元运算符作为类的非成员函数重载的函数一般形式。

### 函数原型（应包含在类定义中）：

```
friend returnType operator#(const className&,
const className&);
```

其中 # 代表要重载的二元运算符；returnType 是函数返回的值的类型；className 是正在重载运算符的类名。

### 函数定义：

```
returnType operator#(const className& firstObject,
const className& secondObject)
{
//algorithm to perform the operation
return value;
}
```

### 示例 13-6

本示例说明如何将运算符 + 和 == 作为类 rectangleType 的非成员函数重载。

要将运算符函数 operator+ 作为类 rectangleType 的非成员函数包含，其在 rectangleType 定义中的原型是：

```
friend rectangleType operator+(const rectangleType&,
const rectangleType&);
```

函数 operator+ 的定义如下：

```
rectangleType operator+(const rectangleType& firstRect,
const rectangleType& secondRect)
{
rectangleType tempRect;
tempRect.length = firstRect.length + secondRect.length;
tempRect.width = firstRect.width + secondRect.width;
return tempRect;
}
```

在上述定义中，firstRect 和 secondRect 的对应成员变量被相加，结果存储在 tempRect 中。回顾，类的私有成员是类的局部成员，因此不能在类外部访问。如果遵循此规则，那么由于 operator+ 不是类 rectangleType 的成员，在其定义中像 firstRect.length 这样的表达式应当是非法的，因为 length 是 firstRect 的私有成员。但是，由于 operator+ 被声明为类 rectangleType 的友元函数，类型为 rectangleType 的对象可以在 operator+ 的定义中访问其私有成员。另外，请注意，在函数头中，类名——即 rectangleType——和作用域解析运算符未包含在函数名 operator+ 之前，因为函数 operator+ 不是类的成员。

要将运算符函数 operator== 作为类 rectangleType 的非成员函数包含，其在 rectangleType 定义中的原型是：

```
friend bool operator==(const rectangleType& ,
 const rectangleType&);
```

函数 operator== 的定义如下：

```
bool operator==(const rectangleType& firstRect,
 const rectangleType& secondRect)
{
 return (firstRect.length == secondRect.length &&
 firstRect.width == secondRect.width);
}
```

你可以编写一个类似于示例 13-5 中的程序来测试将运算符 + 和 == 作为非成员重载。

## 重载流插入（<<）和提取（>>）运算符

如果运算符函数是类的成员函数，则该运算符的最左操作数必须是该类的对象。因此，为类重载插入运算符 << 或提取运算符 >> 的运算符函数必须是该类的非成员函数。

考虑表达式：

```
cout << myRectangle;
```

在此表达式中，<< 的最左操作数（即 cout）是一个 ostream 对象，而不是 rectangleType 类型的对象。因为 << 的最左操作数不是 rectangleType 类型的对象，所以为 rectangleType 重载插入运算符的运算符函数必须是类 rectangleType 的非成员函数。

同样，为 `rectangleType` 重载流提取运算符的运算符函数也必须是 `class rectangleType` 的非成员函数。

## 重载流插入运算符 (<<)

接下来将描述为类重载流插入运算符 << 的一般语法。

### 函数原型（应包含在类定义中）：

```
friend ostream& operator<<(ostream&, const className&);
```

### 函数定义：

```
ostream& operator<<(ostream& osObject, const className& cObject)
{
    //Local declaration, if any
    //Output the members of cObject.
    //osObject << ...

    //Return the stream object.
    return osObject;
}
```

在此函数定义中：

- 两个参数都是引用参数。
- 第一个参数——即 osObject——是 ostream 对象的引用。
- 第二个参数通常是特定类的 const 引用，因为（回顾第 10 章）将对象作为参数传递给类的最有效方式是按引用传递。在此情况下，形式参数不需要复制实际参数的成员变量。单词 const 出现在类名前面，因为我们只想打印对象的成员变量。也就是说，函数不应修改对象的成员变量。
- 函数返回类型是 ostream 对象的引用。

重载运算符 << 的函数的返回类型必须是 ostream 对象的引用，原因如下。

假设为类 rectangleType 重载了运算符 <<。语句：

```
cout << myRectangle;
```

等价于语句：

```
operator<<(cout, myRectangle);
```

这是一个完全合法的语句，因为两个实际参数都是对象，而不是对象的值。第一个参数 cout 的类型是 ostream；第二个参数 myRectangle 的类型是 rectangleType。

现在考虑以下语句：

```
cout << myRectangle << yourRectangle;
```

此语句等价于语句：

```
operator<<(operator<<(cout, myRectangle), yourRectangle); //Line A
```

因为运算符 << 的结合性是从左到右。

要执行上述语句，必须先执行表达式：

```
cout << myRectangle
```

即表达式：

```
operator<<(cout, myRectangle)
```

执行此表达式后（该表达式输出 myRectangle 的值），函数 operator << 返回的任何内容都将成为运算符 << 的左侧参数（即函数 operator<< 的第一个参数），以便输出对象 yourRectangle 的值（参见行 A 中的语句）。运算符 << 的左侧参数必须是 ostream 类型的对象，因此表达式：

```
cout << myRectangle
```

必须将对象 cout（而非其值）返回到第二个运算符 << 的左侧，以便输出 yourRectangle 的值。

因此，函数 operator<< 的返回类型必须是 ostream 类型对象的引用。

## 重载流提取运算符 (>>)

接下来将描述为类重载流提取运算符 >> 的一般语法。

### 函数原型（应包含在类定义中）：

```
friend istream& operator>>(istream&, className&);
```

### 函数定义：

```
istream& operator>>(istream& isObject, className& cObject)
{
    //local declaration, if any
    //Read the data into cObject.
    //isObject >> . . . .

    //Return the stream object.
    return isObject;
}
```

在此函数定义中：

- 两个参数都是引用参数。
- 第一个参数——即 isObject——是 istream 对象的引用。
- 第二个参数通常是特定类的引用。读取的数据将存储在对象中。
- 函数返回类型是 istream 对象的引用。

出于之前解释过的相同原因（当我们重载插入运算符 << 时），函数 operator>> 的返回类型必须是 istream 对象的引用。然后我们可以成功执行以下类型的语句：

```
cin >> myRectangle >> yourRectangle;
```

示例 13-7 显示了如何为类 rectangleType 重载流插入和提取运算符。

### 示例 13-7

类 rectangleType 的定义和运算符函数的定义如下：

```
#include <iostream>

using namespace std;

class rectangleType
{
    //Overload the stream insertion and extraction operators
    friend ostream& operator<< (ostream&, const rectangleType&);
    friend istream& operator>> (istream&, rectangleType&);

public:
    void setDimension(double l, double w);
    double getLength() const;
    double getWidth() const;
    double area() const;
    double perimeter() const;
    void print() const;

    rectangleType operator+(const rectangleType&) const;
    //Overload the operator +
    rectangleType operator*(const rectangleType&) const;
    //Overload the operator *

    bool operator==(const rectangleType&) const;
    //Overload the operator ==
    bool operator!=(const rectangleType&) const;
    //Overload the operator !=
```

