

```
cin >> length >> breadth;
rect_area = area(length, breadth);
cout << "Area of Rectangle = " << rect_area << endl;
return 0;
}
float area(int r)
{
    return 3.14 * r * r;
}
float area(int l, int b)
{
    return l * b;
}
```

## 输入-输出：
```
Enter radius
5
Area of Circle = 78.5
Enter length and breadth
5 6
Area of Rectangle = 30
```

## 解释

程序 7.16 包含两个同名函数 area。area() 函数带有一个 int 类型的参数，用于计算圆的面积。该参数表示圆的半径。另一个带有两个 int 类型参数的函数用于计算矩形的面积。这些参数分别表示矩形的长和宽。

函数调用 area(radius); 调用带有一个参数的 area()，计算圆的面积并将其返回给调用程序。函数调用 area(length, breadth); 调用带有两个参数的 area()，计算矩形的面积并将其返回给调用程序。

在两个示例程序中，编译器为执行选择函数非常直接，因为实际参数与函数的形式参数完全匹配。可能会出现没有完全匹配的情况。在这种情况下，函数调用将根据以下准则进行解析：

- 1. 编译器使用默认提升，例如从 char 到 int
- 2. 即使在检查默认提升后仍未找到匹配项，编译器随后会使用内置转换（从形式参数到实际参数），例如 int 到 float 或 float 到 int，以找到唯一匹配项。
- 3. 当两者都失败时，编译器会结合默认提升和内置转换使用用户定义的转换（如果有），以找到唯一匹配项。

这些规则不一定相互排斥。如果存在多个匹配项的可能性，编译器将生成适当的错误消息。

考虑以下示例：

```
int sum(int);
float sum(float);
cout << sum(7);
```

即使找到了精确匹配，由于 int 到 float 的转换是内置转换，因此两个函数之间存在歧义。编译器难以确定选择哪一个。

但请考虑修改后的 sum() 函数，如下所示：

```
int sum(int);
double sum(double);
```

在此处，函数调用 sum(4) 调用带有 int 作为参数的 sum()。此处，函数签名被视为不同。

现在，请考虑以下两个函数原型：

```
long sqr(long);
double sqr(double);
```

cout << sqr(4L); 调用带有 long 作为参数类型的 sqr()。请注意 4 后面的字母 L。它用于指示该值为 long 类型。

cout << sqr(3.4) ; 调用带有 double 作为参数类型的 sqr()。此处，3.4 根据默认提升规则转换为 double 类型。

由于存在唯一匹配项，编译器在选择正确函数时没有遇到问题。

但请考虑以下语句：

```
cout << sqr(4);
```

在此处，编译器在选择正确函数时感到困惑。这是因为，值 4（int）可以转换为 long 或 double 类型。编译器内置了转换例程。因此，存在多个匹配项。因此，函数的参数应为 4L、(float) 4 或 4.0 之一，以消除歧义。

## 7.15 作用域解析运算符 ::

作用域解析运算符 :: 用于解决同名局部变量和全局变量的作用域争议。程序 7.17 说明了该运算符的有用性。

## 程序 7.17 说明作用域解析运算符

```cpp
#include <iostream.h>
int i = 10;
int main(void)
{
   int i = 20;
   cout << " i inside main() = " << i << "\n";
   cout << " i outside main() = " << ::i << "\n";
   ::i = 25;
   cout << " i outside main() after updation = " << ::i << "\n";
   return 0;
}
```

## 输入-输出：
```
i inside main() = 10
i outside main() = 20
i outside main() after updation = 25
```

## 解释

在程序 7.17 中，有两个同名的 int 类型变量 i。一个是 main() 的局部变量，另一个是 main() 的全局变量。在 main() 中对变量名 i 的任何引用都将指向其所属的局部变量 i。为了访问全局变量 i，我们在变量名前使用了作用域解析运算符，如语句 cout << "i outside main() = " << ::i << "\n"; 所示。还要注意，全局变量 i 的值通过语句 ::i = 25; 更改为 25。

## 7.16 引用变量

引用变量是现有变量的别名。它允许我们为同一位置使用多个名称。请考虑以下声明：

```
int a = 10;
```

a 被声明为 int 类型的变量，并赋值为 10。

```
int &b = a;
```

```
10
b
```

在此处，变量 b 被声明为先前声明的变量 a 的引用变量。因此，b 成为变量 a 位置的另一个名称。现在，它们可以互换使用。请注意变量 b 前面的 & 符号。在此上下文中，它用于指示变量 b 是引用变量。

## 程序 7.18 说明引用变量

```cpp
#include <iostream.h>
int main(void)
{
    int i = 10, &j = i;
    cout << "i = " << i << "\n";
    cout << "j = " << j << "\n";
    cout << "Address of i = " << &i << "\n";
    cout << "Address of j = " << &j << "\n";
    return 0;
}
```

## 输入-输出：
```
i = 10
j = 10
Address of i = 0xffff4
Address of j = 0xffff4
```

## 解释

在程序 7.18 中，j 被设为变量 i 的引用变量。为了确认 i 和 j 都引用同一内存位置，显示了 i 和引用 j 的值。不仅如此，还显示了 i 及其引用 j 的地址。它们也被发现是相同的。

声明时创建的引用变量的更多示例如下：

```
int x[10];
int &y = x[3];
```

在此处，y 被设为数组元素 x[3] 的引用变量。

```
int &m = 5;
```

在此处，m 被设为存储常量 5 的位置的引用变量。

```
char &c = '\n';
```

在此处，c 被设为分配给换行符的未知位置的引用变量。此处 c 引用一个常量。

引用变量在实现按引用调用（一种函数调用机制）时非常有用。在此处，函数的形式参数被设为引用变量。因此，参数成为相应实际参数的别名。

### 7.16.1 按值调用和按引用调用

在我们之前涉及带参数函数的程序中，我们传递了实际参数的值。通过传递值来调用函数的机制称为 **按值调用**。我们现在讨论将引用变量作为参数传递给函数。通过传递引用来调用函数的机制称为 **按引用调用**。如果要将引用传递给函数，则必须在函数原型（如果使用）的参数列表和函数定义的头部中体现这一点。

### 示例

void display(int&);

函数原型表明，函数 `display()` 需要 `int` 类型的引用作为其参数。

void display(int& p)
{
    statements;
}

请注意 `display()` 定义中形式参数 `p` 的类型。它被正确地声明为 `int` 类型的引用。

对 `display()` 的调用如下所示：

display(a);

此处 `a` 是调用程序中属于 `int` 类型的变量。

### 程序 7.19 说明按值调用和按引用调用

```cpp
#include <iostream.h>
void inc(int&);
void inc(int&);
int main(void)
{
    int a = 10;
    cout << " a = " << a << "\n";
    inc(a);
    cout << "After calling inc() \n";
    cout << " a = " << a << "\n";
    incr(a);
    cout << "After calling incr() a = " << a << "\n";
    return 0;
}
```

```cpp
void inc(int x)
{
    x++;
    cout << " x = " << x << "\n";
}
```

```cpp
void incr(int& p)
{
    p++;
}
```

## 输入-输出：
```
a = 10
x = 11
After calling inc()
a = 10
After calling incr() a = 11
```

## 解释

在程序 7.19 中，函数 inc() 定义了一个 int 类型的形式参数 x。该函数的目的是将传递给它的值加一。函数 incr() 是另一个定义了一个形式参数 p 的函数，p 是 int 类型的引用，该函数的目的是递增引用变量的值。

在 main() 中，a 和 b 被声明为 int 类型的变量，并初始化为 10。首先，显示 a 的值为 10。通过传递 a 作为实际参数来调用函数 inc()。结果，a 的值被复制到函数的形式参数 x 中，在函数内，x 加一，变为 11 并被显示。inc() 退出后，控制权返回到 main()。在 main() 中，再次显示 a 的值。结果仍为 10。函数 inc() 未能更改属于 main() 的 a 的值。它作用于 x，即其形式参数（a 的副本）。

现在我们了解了 incr() 的工作原理。main() 中 b 的初始值被显示。然后通过将变量 b 传递给 incr(b) 来调用 incr()。在函数 incr() 内，p 被递增。函数退出后，再次显示 b 的值，结果为 11。因此，函数 incr() 可以更改属于 main() 的变量 b 的值。

## 程序 7.20 说明按值调用和按引用调用

```cpp
#include <iostream.h>
void swap(int, int);
void swapr(int&, int&);
```

