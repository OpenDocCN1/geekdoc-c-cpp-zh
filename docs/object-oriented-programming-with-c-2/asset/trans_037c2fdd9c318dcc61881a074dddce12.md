

- (e) 查找薪酬最高的员工
- (f) 按姓名递增顺序对员工列表进行排序

## 13.11 创建名为 account 的类，其成员数据为 acno、name、balance。执行以下操作：

- (a) 接受账户的详细信息
- (b) 显示账户的详细信息
- (c) 向账户存入一定金额
- (d) 从账户支取一定金额

## 13.12 在 vector 类中提供所需的成员函数以执行以下操作：

- (a) 相加两个向量
- (b) 用一个向量减去另一个向量
- (c) 在向量中查找元素
- (d) 对向量中的元素进行降序排序

## 13.13 在 matrix 类中提供所需的成员函数以执行以下操作：

- (a) 相加两个矩阵
- (b) 相乘两个矩阵
- (c) 对矩阵的每一行进行排序
- (d) 判断矩阵是否为单位矩阵
- (e) 判断矩阵是否为对称矩阵

## 第 14 章 构造函数和析构函数

### 14.1 简介

当我们预先知道内置类型变量的值时，会在声明时对其进行初始化。

```
EXAMPLE
int i = 10;
float f = 18.9;
char c = 'd';
```

因此，程序运行时无需通过键盘接受值。
现在需要回答的问题是：“是否可以在声明类对象时，如同内置类型一样对其进行初始化？”答案是肯定的。本章将说明如何实现这一点。构造函数的概念正是由此引入的。

### 14.2 构造函数及其特征

构造函数被定义为一种特殊的成员函数，用于在声明对象时对其进行初始化。其特征如下：

- 应为公有成员。
- 构造函数的名称应与类名相同。
- 可以带参数（甚至默认参数），但不返回任何值。
- 不应指定返回类型，包括 void。
- 在创建对象时隐式调用。
- 不能获取构造函数的地址。

### 14.3 构造函数的类型

根据对象在声明时为其成员数据提供值的方式，我们将构造函数分为以下四种类型：

- 1. 默认构造函数
- 2. 参数化构造函数
- 3. 拷贝构造函数
- 4. 动态构造函数

### 14.3.1 默认构造函数

不带任何参数的构造函数称为默认构造函数。假设 A 是一个类，该类中的默认构造函数采用以下形式：

```
A()
{
   statements;
}
```

函数体内的语句为类的成员数据赋值。请注意，构造函数的名称与类名相同，且不指定返回类型，甚至不包括 void。根据定义，构造函数不带任何参数。

现在，当我们声明 A 类型的对象 A a; 时，a 的成员数据将被填充为构造函数体中指定的值。

### 示例

以下是 integer 类中的默认构造函数：

```
integer ()
{
   x = 0;
}
```

一旦 integer 类中提供了该构造函数。创建对象时，对象的成员数据 x 将被设置为 0。

```
integer a;
```

此处 a.x 的值将为零。

### 程序 14.1 Integer 类中的默认构造函数

```
#include <iostream.h>
class integer
{
   private:
   int x;
   public:
   integer()
   {
   x = 10;
   }
   void display()
   {
   cout << x << "\n";
   }
}
```

```
int main(void)
{
   integer a, b;
   cout << "The member data of a = ";
   a.display();
   cout << "The member data of b = ";
   b.display();
   return 0;
}
```

输入-输出：
a 的成员数据 = 10
b 的成员数据 = 10

### 说明

在程序 14.1 中，由于 integer 类中存在默认构造函数，该构造函数将零赋值给类的成员数据 x，因此每个对象的成员数据都将为零。在 main() 中，我们有两个 integer 类型的对象 a 和 b。两个对象的成员数据都显示为零。

假设我们需要为 measure 类对象的成员分配默认值。measure 类中的默认构造函数将完成此任务。程序 14.2 在类中使用了默认构造函数。

### 程序 14.2 Measure 类中的默认构造函数

```
#include <iostream.h>
class measure
{
   private:
      int feet;
      float inches;
   public:
      measure()
      {
         feet = 5;
         inches = 5.25;
      }
      void display()
      {
         cout << feet << "-" << inches << "\n";
      }
}
```

```
int main(void)
{
   measure m;
   cout << " m = ";
   m.display();
   return 0;
}
```

输入-输出：

m = 5 - 5.25

### 说明

在程序 14.2 中，measure 类提供了默认构造函数，其中将值 5 赋给 feet，将 5.25 赋给 inches 成员数据。因此，任何声明的对象都将具有这些值给其对应的成员。在 main() 中，我们声明 m 为 measure 类型的对象。由于默认构造函数在对象创建期间被调用，该对象的 feet 和 inches 成员将分别具有 5 和 5.25。它们通过语句 m.display(); 显示。

### 14.3.2 参数化构造函数

当类中使用默认构造函数时，类的所有对象的成员数据都将具有相同的默认值（在构造函数体中指定）。

例如，考虑以下声明的三个 integer 类对象：

```
integer a, b, c;
```

这里所有三个对象的成员数据都将为零。如果我们想用不同的值初始化类的不同对象怎么办？默认构造函数无法解决这个问题。为了能够在声明对象时用不同的值对其进行初始化，我们将被迫以参数的形式向对象本身提供值，例如 integer a(3), b(4), c(7); 。

这可以通过参数化构造函数实现。带参数的构造函数称为参数化构造函数。然后将参数赋给类的成员。

类 A 中参数化构造函数的一般形式如下：

```
A(type arg1, type arg2,..., type argn)
{
    member1 = arg1;
    member2 = arg2;
    :
    :
    membern = argn;
}
```

如果成员是字符串类型，则使用 strcpy() 将相应的参数复制到其中。我们可以拥有多个参数不同的参数化构造函数。在这种情况下，这些构造函数被称为重载构造函数。回顾函数重载的定义。

### 示例

integer 类中的参数化构造函数如下：

```
integer(int y)
{
 x = y;
}
```

一旦该构造函数作为 integer 类的一部分提供，我们可以按以下方式声明对象：

```
integer a(3), b(5);
```

此处 a 的成员数据被赋值为 3，b 的成员数据被赋值为 5。

### 程序 14.3 Integer 类中的参数化构造函数

```
#include <iostream.h>
class integer
{
 private:
 int x;
 public:
 integer(int y)
 {
 x = y;
 }
 void display()
 {
 cout << x << "\n";
 }
};
int main(void)
{
 integer a(15), b(25);
 cout << "The member data of a = ";
 a.display();
 cout << "The member data of b = ";
 b.display();
 return 0;
}
```

输入-输出：

a 的成员数据 = 15
b 的成员数据 = 25

### 说明

在程序 14.3 中，由于存在带参数的构造函数，我们可以声明带值的 integer 对象。因此，构造函数使我们能够声明具有不同成员数据值的对象。

还要注意，我们甚至可以为参数化构造函数中的参数提供默认值。

```
integer (int y = 0)
{
 x = y;
}
```

如果将其包含在类中，我们可以声明带或不带初始值的对象 integer a, b(7); 。

此处 a 的成员数据将为 0，即构造函数中参数的默认值，而对象 b 的成员数据将为 7。

### 程序 14.4 Measure 类中的参数化构造函数

```
#include <iostream.h>
class measure
{
 private:
 int feet;
 float inches;
 public:
 measure(int f, float i)
 {
 feet = f;
 inches = i;
 }
 void display()
 {
 cout << feet << "-" << inches << "\n";
 }
};
int main(void)
{
 measure m1(3, 4.5), m2(8, 5.7);
 cout << "m1 =";
 m1.display();
 cout << "m2 =";
 m2.display();
 return 0;
}
```

