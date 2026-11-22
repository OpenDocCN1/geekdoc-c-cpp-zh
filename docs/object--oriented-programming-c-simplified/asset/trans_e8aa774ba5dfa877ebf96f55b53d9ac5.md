

```cpp
class demo
{
static int s;
int ns;
public:
void input(int x)
{
ns = x;
}
static void show()
{
cout << "\ns = " << ns << endl;
cout << "\ns = " << s << endl;
}
};
int demo::s = 20;
void main()
{
clrscr();
demo d1;
d1.input(10);
d1.show();
getch();
}
OUTPUT:
Error: illegal reference to data member 'demo::ns' in a static member function.
```

说明：静态数据成员可以在静态和非静态函数中使用。但在静态函数中只能使用静态成员或其他静态变量。在静态的 show 函数中，我们使用了非静态数据成员 ns，因此编译器会报错。

### 6.10 常量成员函数

常量成员函数是类的成员函数，通过在函数声明和定义的末尾都放置关键字 const 来声明为常量。const 成员函数的主要特性是，你不能修改数据成员的值，否则可能会出现编译错误。

常量成员函数的一般语法如下，假设此代码位于类内部。

```cpp
return_type func_name() const
{
Body of the function;
}
```

如果在类中声明并在类外部定义，则形式如下：

```cpp
return_type func_name() const; //declaration
return_type class_name::func_name() const
{
function definition;
}
```

下面列举几个示例，帮助你更好地理解相关概念。

```cpp
/*PROG 6.53 DEMO OF CONSTANT MEMBER FUNCTION VER 1*/
#include <iostream.h>
class demo
{
int num;
public:
void input(int x)
{
num = x;
}
void change() const
{
num = num * 10;
}
};
void main()
{
demo d;
d.input(20);
d.change();
}
OUTPUT:
Error: cannot modify a const object
```

说明：change 是一个常量成员函数。对象 d 调用 input 函数后，num 的值为 20。这个 num 的值 20 不能在常量成员函数 change 内部被修改。在函数中我们写了 num=num*10，这会将 100 存入 num，但由于此表达式出现在常量成员函数 change 中，编译器会报错。

```cpp
/*PROG 6.54 DEMO OF CONSTANT MEMBER FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public:
void input(int x)
{
num = x;
}
void change(int x) const;
void show()
{
cout << " num = " << num << endl;
}
};
void demo::change(int x) const
{
((demo*)this)->num = x;
}
void main()
{
clrscr();
demo d;
d.input(10);
d.show();
d.change(20);
d.show();
getch();
}
OUTPUT:
num = 10
num = 20
```

说明：表达式 ((demo*)this)->num=x; 是在常量成员函数内部修改任何数据成员值的唯一方法。this 指针是内置指针，存储当前对象（此处为对象 d）的地址。在该表达式中，我们将其强制转换为 demo* 类型。虽然这本不应该必要，但去掉这个 demo* 会导致编译器产生错误。

## 练习

### A. 判断正误：

- 1. 指针也可以指向结构体。
- 2. 类的所有元素默认都是公有的。
- 3. 静态函数必须声明为 public，而不是 private 或 protected。
- 4. 友元函数也可以是其他类的友元。
- 5. C++ 结构体和 C++ 类的默认访问说明符相同。
- 6. 对象的大小是其数据成员和类函数的总和。
- 7. 在 C++ 中，结构体就像类一样可以包含函数和数据。
- 8. 结构体会在内存中创建内存空间。
- 9. 静态成员可以通过类的对象访问。
- 10. 类的私有成员只能被其成员函数和友元函数访问。
- 11. C++ 提供 private、protected 可见性修饰符。
- 12. 程序执行时，对象通过相互发送消息进行交互。
- 13. 不能创建实例的数组。
- 14. 可以创建对象的类称为具体类。
- 15. 函数指针不存储函数的地址。
- 16. 计算对象大小时，会考虑函数的大小。
- 17. 结构体的所有元素默认都是私有的。

### B. 回答以下问题：

- 1. 你对按引用返回有什么理解？
- 2. 结构体和类有什么区别？
- 3. 枚举在类中如何使用？
- 4. 类的意义是什么？
- 5. 什么是静态数据成员和静态函数？
- 6. 什么是类变量？
- 7. 什么是友元函数？如何使用？
- 8. 写出友元函数的特点。
- 9. 如何将一个类的成员函数设为另一个类的友元？
- 10. 如何将整个类设为另一个类的友元？
- 11. 如何初始化类的静态数据成员？
- 12. 使用友元函数的缺点是什么？
- 13. 如何向函数传递对象并从函数返回对象？
- 14. 什么是常量成员函数？
- 15. 如何初始化对象数组？

### C. 脑力激荡：

- 1. 编写一个函数，接受两个 Distance（结构体）值作为参数并返回较大的一个。包含主程序，从用户处接受两个 Distance 值，比较它们并显示较大的值。

- 2. 定义一个类 fract，其对象表示有理数（即分数）。在类内部提供整型数据成员 numr 和 denr，分别用于存储分子和分母。提供一个构造函数以及成员函数 eval_fract() 用于计算有理数的值，invert() 用于求有理数的倒数，print() 用于以 numr/denr 形式打印有理数（例如 22/7）。还要提供访问函数 get_numr 和 get_denr，用于返回私有数据成员的值。包含一个成员函数 reduce_fract()，用于将分数 numr/denr 化为最简形式。例如，分数 54/90 存储为对象 3/5。在 main() 模块中调用这些成员函数，使用合适的数据进行测试。

- 3. 假设一个对象有一个通过指针访问的名称。编写一个程序，使用引用变量交换两个对象的名称。

- 4. 编写一个程序，声明私有数据成员和函数。同时声明公有成员函数。使用私有函数读取和显示数据。

- 5. 编写一个程序，声明一个包含两个整数的类。使用成员函数读取值。将对象传递给另一个成员函数。显示它们之间的差值。

- 6. 创建一个类，模仿基本数据类型 int 的部分功能。将类命名为 Int（拼写不要不同）。该类中唯一的数据是一个 int 变量。包含成员函数，用于将 Int 初始化为 0，将其初始化为一个 int 值，显示它（看起来就像一个 int），以及相加两个 Int 值。编写一个程序来练习这个类：创建两个已初始化和一个未初始化的 Int 值，将这两个已初始化的值相加并将结果放入未初始化的值中，然后显示此结果。

- 7. 创建一个类，包含一个数据成员，用于保存从该类创建的每个对象的“序列号”。也就是说，创建的第一个对象编号为 1，第二个编号为 2，依此类推。为此，你需要另一个数据成员来记录迄今已创建的对象数量。（该成员应适用于整个类，而非单个对象。哪个关键字指定这一点？）然后，在创建每个对象时，其构造函数可以检查这个计数成员变量，以确定新对象的适当序列号。添加一个成员函数，允许对象报告其自身的序列号。然后编写一个 main() 程序，创建三个对象并询问每个对象的序列号。它们应该回答“我是对象编号 2”，依此类推。

- 8. 创建一个类 time，包含分别用于小时、分钟和秒的独立 int 成员数据。一个构造函数应将此数据初始化为 0，另一个应将其初始化为固定值。另一个成员函数应以 11:59:59 格式显示它。最后一个成员函数应相加作为参数传递的两个 time 类型对象。主程序应创建两个已初始化的 time 对象（它们应该是 const 吗？）和一个未初始化的对象。然后将这两个已初始化的值相加，将结果留在第三个 time 变量中。最后，显示第三个变量的值。将适当的成员函数设为 const。

