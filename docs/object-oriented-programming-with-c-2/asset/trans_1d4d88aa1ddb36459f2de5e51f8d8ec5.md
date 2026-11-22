

### 程序 13.24 用于说明局部对象与全局对象

```cpp
#include <iostream.h>
#include <conio.h>
class temp
{
private:
 int i;
public:
 temp(int j = 0)
 {
 i = j;
 }
 void display()
 {
 cout << "i = " << i << "\n";
 }
};
temp gt(10);
temp lt(20);
int main(void)
{
 temp lt(30);
 clrscr();
 cout << "\nValue of global object gt \n";
 gt.display();
 cout << "\nValue of Local object lt \n";
 lt.display();
 cout << "\nValue of global object lt \n";
 ::lt.display();
 return 0;
}
```

### 输入-输出

全局对象 gt 的值
i = 10
局部对象 lt 的值
i = 30
全局对象 lt 的值
i = 20

### 说明

在程序 13.24 中，类 temp 被定义为带有一个整型成员数据 i、一个带有默认参数的构造函数以初始化类的对象，以及一个名为 display() 的成员函数以显示类对象的成员数据。lt 和 gt 被声明为 temp 类型的全局对象，其成员数据的初始值分别为 20 和 10。

在 main() 中，声明了一个名为 lt 的局部对象，其初始值为 30。请注意，还有一个同名的全局对象。全局对象 gt 的成员数据值通过函数调用 gt.display() 显示。由于在 main() 的局部作用域和全局作用域中都有同名的对象 lt，为了区分局部对象和全局对象，我们使用 ::（作用域解析运算符）作为全局对象 lt 的前缀。局部对象 lt 的成员数据值通过函数调用 lt.display() 显示；而全局对象 lt 的成员数据值通过函数调用 ::lt.display() 显示。

注意：如果在函数中存在与全局对象同名的对象，尽管全局对象的作用域涵盖该函数，但在函数内部，局部对象优先于全局对象。这就是为什么在函数中仅提及对象名称始终引用局部对象的原因。要覆盖此行为并访问同名的全局对象，:: 运算符用于对象之前。

## 13.18 嵌套类和限定符

迄今为止，我们尚未探索在另一个类的作用域内定义一个类的可能性。在 C++ 中，这是可能的。在一个类中嵌套另一个类的机制将进一步增强数据抽象的能力，从而使程序员能够构建强大的数据结构。

如果 A 是一个类，而另一个类 B 在 A 的作用域内定义，那么 A 被称为宿主类、外部类或限定符类，B 被称为嵌套类或内部类。它们定义如下：

```cpp
class A
{
    class B
    {
    }
};
```

在这里，类 A 的对象可以像通常一样使用数据类型 A 来声明。但要声明 B 类的对象，我们应使用 A::B 作为数据类型，即类 B 应由 A:: 前缀。程序 13.25 说明了嵌套类和限定符类的概念。

### 程序 13.25 用于说明嵌套类和限定符

```cpp
#include <iostream.h>
#include <conio.h>
class alpha
{
    public:
    int a;
    alpha(int i = 0)
    {
       a = i;
    }

    void display()
    {
       cout << "a = " << a << "\n";
    }

    class beta
    {
       public:
          int b;
          beta(int j = 0)
          {
             b = j;
          }

          void show()
          {
             alpha a1;

             cout << "b = " << b << "\n";
             cout << " The value of a thru an object of alpha in beta (inner) class = " << a1.a << "\n";
          }
    };
};

int main(void)
{
   clrscr();

   alpha l(10);
   l.display();

   alpha::beta m(20);
   m.show();

   getch();

   return 0;
}
```

### 输入-输出

a = 10
b = 20
通过 beta（内部）类中的 alpha 对象的 a 的值 = 0

### 说明

在程序 13.25 中，类 alpha 被定义为带有一个公共整型成员数据 a、一个用于初始化其成员数据的构造函数，以及一个名为 display() 的成员函数以显示其成员数据。除此之外，它还嵌套了另一个类 beta 的定义。因此，alpha 是外部类，beta 是内部类。类 beta 被定义为带有一个公共整型成员数据 b、一个用于初始化其成员数据的构造函数，以及一个名为 show() 的成员函数以显示其成员数据。show() 成员函数还包含一个 alpha 类的对象，并显示该对象的值。在 main() 中，声明了一个对象类型 l，其成员数据的值为 10。并通过函数调用 l.display() 显示它；m 被声明为 beta 类型的对象，其成员数据的值为 20。并通过函数调用 m.show() 显示它。请注意使用 alpha::beta 来声明 m，其中 alpha 是限定符类名。

## 13.19 对象指针

我们甚至可以拥有对象的指针，并借助指向成员运算符 -> 间接访问其成员。以下程序说明了该概念。

### 程序 13.26 用于说明对象指针

```cpp
#include <iostream.h>
class emp
{
    private:
        int empno;
        char name[20];
        float salary;
    public:
        void get();
        void display();
};
void emp::get()
{
    cout << "Enter empno, Name and Salary \n";
    cin >> empno >> name >> salary;
}
void emp::display()
{
    cout << "Empno = " << empno << "\n";
    cout << "Name = " << name << "\n";
    cout << "salary = " << salary;
}
int main(void)
{
    emp e, *ep;
    ep = &e;
    ep->get();
    ep->display();
    return 0;
}
```

### 输入-输出

输入 empno、姓名和薪水
123 Pooja 34000
Empno = 123
Name = Pooja
Salary = 34000

### 说明

在程序 13.26 中，e 和 ep 分别被声明为 emp 类型的对象和指向 emp 类型的指针。对象 e 的地址通过语句 ep = &e; 获取并赋值给指针 ep。e 的成员数据分别通过语句 ep->get(); 和 ep->display(); 接受和显示。我们也可以通过语句 ep = new emp; 动态创建一个对象。

## 13.20 对象的动态数组

与创建基本类型的动态数组的方式类似，我们也可以动态创建对象数组。创建动态对象数组的语法如下：

```cpp
ptr = new class-type[size];
```

其中 ptr 是指向 class-type 的指针。new 是内存分配运算符。class-type 是所考虑的类的标记名。size 是要创建的对象数量。

### 程序 13.27 用于说明对象的动态数组

```cpp
#include <iostream.h>
#include <iomanip.h>
class emp
{
    private:
    int empno;
    char name[20];
    float salary;
    public:
    void get();
    void display();
};
void emp::get()
{
    cin >> empno >> name >> salary;
}
void emp::display()
{
 cout << setw(6) << empno << setw(12) << name
 << setw(9) << salary << "\n";
}

int main(void)
{
 emp *ep;
 int n;
 cout << "Enter the number of employees \n";
 cin >> n;
 ep = new emp[n];
 cout << "Enter" << n << "Employees's Details \n";
 for(int i = 0; i < n; i++)
 ep[i].get();
 cout << "Employees's Details \n";
 for(int i = 0; i < n; i++)
 ep[i].display();
 delete ep;
 return 0;
}
```

### 输入-输出

输入员工数量
2
输入2名员工的详细信息
124 Nishu 3400
125 Harsha 3500
员工详细信息
124 Nishu 3400
125 Harsha 3500

### 说明

在程序 13.27 中，ep 被声明为指向 emp 类型的指针。在将要创建的对象数量接受到变量 n 后，通过语句 ep = new emp[n]; 为对象分配内存。

指针 ep 指向动态分配数组中的第一个对象。ep+1 指向第二个对象，依此类推。因此 ep[0]、ep[1] ... ep[n-1] 表示对象本身。

对象的成员数据通过以下语句接受：

```cpp
for(int i = 0; i < n; i++)
ep[i].get();
```

并通过以下语句显示：

```cpp
for(int i = 0; i < n; i++)
ep[i].display();
```

