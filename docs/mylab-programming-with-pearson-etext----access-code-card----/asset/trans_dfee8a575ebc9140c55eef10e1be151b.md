

## Section 23.5 运算符关键字

- 未命名命名空间（p. 945）具有隐式 using 指令，因此其成员看起来占据全局命名空间，可直接访问且无需用命名空间名称限定。全局变量也是全局命名空间的一部分。
- 访问嵌套命名空间的成员时，成员必须用命名空间名称限定（除非该成员在嵌套命名空间内部使用）。
- 命名空间可以设置别名（p. 946）。

## Section 23.5 运算符关键字

- C++ 标准提供了运算符关键字（p. 946），可用于替代多个 C++ 运算符。运算符关键字对于那些键盘不支持某些字符（如 &、^、~、| 等）的程序员非常有用。

## Section 23.6 类成员指针 (.* 和 ->*)

- C++ 提供了 .* 和 ->* 运算符（p. 948），用于通过指针访问类成员。这是一种很少使用的功能，主要由高级 C++ 程序员使用。
- 声明函数指针要求将以 * 开头的指针名称用括号括起来。函数指针必须在其类型中指定其所指向函数的返回类型和参数列表。

## Section 23.7 多重继承

- 在 C++ 中，一个类可以派生自多个基类——这种技术称为多重继承（p. 950），其中派生类继承两个或多个基类的成员。
- 多重继承的一个常见问题是，每个基类可能包含同名的数据成员或成员函数。这在尝试编译时可能导致歧义问题。
- 单继承的 is-a 关系也适用于多重继承关系。
- C++ 标准库使用多重继承来形成类 basic_istream。类 basic_ios 是 basic_istream 和 basic_ostream 的基类。类 basic_iostream 同时继承自 basic_istream 和 basic_ostream。在多重继承层次结构中，这里描述的情况称为菱形继承。

## Section 23.8 多重继承和虚拟基类

- 菱形继承中的歧义（p. 955）发生在派生类对象继承两个或多个基类子对象（p. 956）时。重复子对象的问题通过虚拟继承来解决。当基类作为虚拟继承时，派生类中只会出现一个子对象——这个过程称为虚拟基类继承（p. 957）。
- 如果为基类使用默认构造函数，则使用虚拟基类实现层次结构会更简单。如果虚拟基类提供需要参数的构造函数，则派生类的实现会变得更加复杂，因为最派生类（p. 959）必须显式调用虚拟基类的构造函数以初始化从虚拟基类继承的成员。

## 自复习练习

### 23.1 为以下各项填空：

- a) ______ 运算符用命名空间限定成员。
- b) ______ 运算符允许去除对象的“const-ness”。
- c) 因为未命名命名空间具有隐式 using 指令，其成员看起来占据 ______，可直接访问且无需用命名空间名称限定。
- d) 运算符 ______ 是不等式的运算符关键字。
- e) ______ 允许类派生自多个基类。
- f) 当基类作为 ______ 继承时，基类的只有一个子对象会出现在派生类中。

### 23.2 判断以下各项是真还是假。如果语句为假，请解释原因。

- a) 向 const 函数传递非 const 参数时，应使用 const_cast 运算符去除函数的“const-ness”。
- b) mutable 数据成员不能在 const 成员函数中修改。
- c) 命名空间保证是唯一的。
- d) 与类体一样，命名空间体也以分号结束。
- e) 命名空间不能有命名空间作为成员。

## 自复习练习答案

- 23.1 a) 二元作用域解析 (::) b) const_cast c) 全局命名空间 d) not_eq e) 多重继承 f) virtual。
- 23.2 a) 错误。向 const 函数传递非 const 参数是合法的。但是，当向非 const 函数传递 const 引用或指针时，应使用 const_cast 运算符去除引用或指针的“const-ness”。
- b) 错误。mutable 数据成员始终可修改，即使在 const 成员函数中也是如此。
- c) 错误。程序员可能会无意中选择已使用的命名空间。
- d) 错误。命名空间体不以分号结束。
- e) 错误。命名空间可以嵌套。

## 练习

### 23.3 (填空) 为以下各项填空：

- a) 关键字 ______ 指定正在使用命名空间或命名空间成员。
- b) 运算符 ______ 是逻辑 OR 的运算符关键字。
- c) 存储说明符 ______ 允许修改 const 对象的成员。
- d) ______ 限定符指定对象可以被其他程序修改。
- e) 如果存在作用域冲突的可能性，请在成员前加上其 ______ 名称和作用域解析运算符。
- f) 命名空间体由 ______ 界定。
- g) 对于没有数据成员的 const 对象，每次要修改成员时都必须使用运算符 ______。

### 23.4 (Currency 命名空间) 编写一个名为 Currency 的命名空间，定义常量成员 ONE、TWO、FIVE、TEN、TWENTY、FIFTY 和 HUNDRED。编写两个使用 Currency 的简短程序。一个程序应使所有常量可用，另一个程序应仅使 FIVE 可用。

### 23.5 (命名空间) 给定图 23.15 中的命名空间，判断每个语句是真还是假。解释任何答案。

- a) 变量 kilometers 在命名空间 Data 中可见。
- b) 对象 string1 在命名空间 Data 中可见。
- c) 常量 POLAND 在命名空间 Data 中不可见。
- d) 常量 GERMANY 在命名空间 Data 中可见。
- e) 函数 function 对命名空间 Data 可见。
- f) 命名空间 Data 对命名空间 CountryInformation 可见。
- g) 对象 map 对命名空间 CountryInformation 可见。
- h) 对象 string1 在命名空间 RegionalInformation 中可见。

```
namespace CountryInformation
{
   using namespace std;
   enum Countries { POLAND, SWITZERLAND, GERMANY,
      AUSTRIA, CZECH_REPUBLIC };
   int kilometers;
   string string1;

   namespace RegionalInformation
   {
      short getPopulation(); // assume definition exists
      MapData map; // assume definition exists
   } // end RegionalInformation
} // end CountryInformation

namespace Data
{
   using namespace CountryInformation::RegionalInformation;
   void *function( void *, int );
} // end Data
```

图 23.15 | 练习 23.5 的命名空间。

### 23.6 (mutable 与 const_cast) 比较 mutable 和 const_cast 的异同。至少举出一个例子，说明在什么情况下可能更倾向于使用其中之一。[注意：本练习不需要编写任何代码。]

### 23.7 (修改 const 变量) 编写一个使用 const_cast 修改 const 变量的程序。[提示：在解决方案中使用指针指向 const 标识符。]

### 23.8 (虚拟基类) 虚拟基类解决什么问题？

### 23.9 (虚拟基类) 编写一个使用虚拟基类的程序。层次结构顶部的类应提供至少接受一个参数的构造函数（即，不提供默认构造函数）。这对继承层次结构带来了哪些挑战？

### 23.10 (查找代码错误) 找出以下各项中的错误。如果可能，请解释如何纠正每个错误。

```
a) namespace Name {
   int x;
   int y;
   mutable int z;
};
```

```
b) int integer = const_cast< int >( double );
```

```
c) namespace POM ( 111, "hello" ); // construct namespace
```

