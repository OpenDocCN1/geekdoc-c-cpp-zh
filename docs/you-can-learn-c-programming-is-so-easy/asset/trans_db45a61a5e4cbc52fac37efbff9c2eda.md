

一个特殊的说明符，用于表示没有类型。

```cpp
// void function example
#include <iostream>
using namespace std;
void printmessage ()
{
    cout << "I'm a function!";
}
int main ()
{
    printmessage ();
    return 0;
}
```

void 也可以用在函数的参数列表中，以显式指定我们希望函数在被调用时不接受任何实际参数。例如，函数 printmessage 本可以声明为：

```cpp
void printmessage (void)
{
    cout << "I'm a function!";
}
```

在参数列表中指定 void 是可选的。在 C++ 中，如果我们想要一个不带参数的函数，参数列表可以直接留空。

我是一个函数！

## C++ 语言教程

你必须始终记住，调用函数的格式包括指定其名称，并将其参数括在圆括号之间。参数不存在并不能免除我们编写圆括号的义务。因此，对 printmessage 的调用是：

```cpp
printmessage ();
```

圆括号清楚地表明这是对函数的调用，而不是变量名或其他 C++ 语句。以下调用是不正确的：

```cpp
printmessage;
```

## C++ 语言教程

### 函数 (II)

### 按值传递和按引用传递的参数

到目前为止，在我们看到的所有函数中，传递给函数的参数都是按值传递的。

这意味着，在调用带参数的函数时，我们传递给函数的是它们值的副本，而绝不是变量本身。例如，假设我们使用以下代码调用我们的第一个函数 addition：

```cpp
int x=5, y=3, z;
z = addition ( x , y );
```

在这种情况下，我们所做的是调用函数 addition 并传递 x 和 y 的值，即分别为 5 和 3，而不是变量 x 和 y 本身。

这样一来，当调用函数 addition 时，其局部变量 a 和 b 的值分别变为 5 和 3，但在函数 addition 内部对 a 或 b 的任何修改都不会影响其外部 x 和 y 的值，因为变量 x 和 y 本身并没有被传递给函数，而只是在调用函数时它们值的副本。

但可能存在一些情况，你需要从函数内部操作外部变量的值。为此，我们可以使用按引用传递的参数，如以下示例中的函数 duplicate 所示：

```cpp
// passing parameters by reference
#include <iostream>
using namespace std;
void duplicate (int& a, int& b, int& c)
{
  a*=2;
  b*=2;
  c*=2;
}
int main ()
{
  int x=1, y=3, z=7;
  duplicate (x, y, z);
  cout << "x=" << x << " , y=" << y << " , z=" << z;
  return 0;
}
```

首先应该引起你注意的是，在 duplicate 的声明中，每个参数的类型后面都跟着一个和号（&）。这个和号指定了相应的参数是按引用而非按值传递的。

当按引用传递变量时，我们传递的不是其值的副本，而是以某种方式将变量本身传递给函数，因此对局部变量所做的任何修改都会影响作为参数传递给函数调用的对应变量。

x=2, y=6, z=14

47

## C++ 语言教程

换一种方式解释，我们将 a、b 和 c 与函数调用中传递的参数（x、y 和 z）关联起来，对函数内部 a 所做的任何更改都会影响其外部 x 的值。对 b 所做的任何更改都会影响 y，c 和 z 也是如此。

这就是为什么我们程序的输出（显示调用 duplicate 后存储在 x、y 和 z 中的值）显示了 main 中所有三个变量的值都翻了一倍。

如果在声明以下函数时：

```cpp
void duplicate (int& a, int& b, int& c)
```

我们是这样声明它的：

```cpp
void duplicate (int a, int b, int c)
```

即，没有和号（&），我们将不会按引用传递变量，而是传递它们值的副本，因此，我们程序在屏幕上的输出将是 x、y 和 z 的值，且未被修改。

按引用传递也是允许函数返回多个值的有效方式。例如，这里有一个函数，它返回第一个参数的前一个数和后一个数。

```cpp
// more than one returning value
#include <iostream>
using namespace std;
void prevnext (int x, int& prev, int& next)
{
prev = x-1;
next = x+1;
}

int main ()
{
int x=100, y, z;
prevnext (x, y, z);
cout << "Previous=" << y << " , Next=" << z;
return 0;
}
```

Previous=99,
Next=101

### 参数中的默认值

在声明函数时，我们可以为每个最后的参数指定一个默认值。如果在调用函数时相应的参数留空，则将使用此值。为此，我们只需在函数声明中为参数使用赋值运算符和一个值。如果在调用函数时未传递该参数的值，则使用默认值，但如果指定了值，则忽略此默认值，改用传递的值。例如：

## C++ 语言教程

// default values in functions

```cpp
#include <iostream>
using namespace std;
int divide (int a, int b=2)
{
  int r;
  r=a/b;
  return (r);
}
int main ()
{
  cout << divide (12);
  cout << endl;
  cout << divide (20,4);
  return 0;
}
```

6
5

正如我们在程序主体中所见，函数 divide 有两次调用。第一次：divide (12)。我们只指定了一个参数，但函数 divide 最多允许两个。因此，函数 divide 假设第二个参数是 2，因为我们指定了如果未传递此参数则发生这种情况（注意函数声明，它以 int b=2 结尾，而不仅仅是 int b）。因此，此函数调用的结果是 6（12/2）。在第二次调用：divide (20,4) 中，有两个参数，因此 b 的默认值（int b=2）被忽略，b 采用作为参数传递的值，即 4，使得返回结果等于 5（20/4）。

### 重载函数

在 C++ 中，如果两个不同函数的参数类型或数量不同，它们可以具有相同的名称。这意味着，如果函数具有不同数量的参数或参数中不同的类型，你可以给多个函数相同的名称。例如：

```cpp
// overloaded function
#include <iostream>
using namespace std;
int operate (int a, int b)
{
  return (a*b);
}
float operate (float a, float b)
{
  return (a/b);
}
int main ()
{
  int x=5,y=2;
  float n=5.0,m=2.0;
  cout << operate (x,y);
  cout << "\n";
  cout << operate (n,m);
  cout << "\n";
  return 0;
}
```

在此示例中，我们定义了两个同名函数 operate，但其中一个接受两个 int 类型的参数，另一个接受两个 float 类型的参数。编译器通过检查调用函数时作为参数传递的类型，知道在每种情况下调用哪一个。如果用两个 int 作为参数调用，它将调用原型中有两个 int 参数的函数；如果用两个 float 调用，它将调用原型中有两个 float 参数的函数。

在第一次调用 operate 时，传递的两个参数是 int 类型，因此调用了第一个原型的函数；该函数返回两个参数相乘的结果。而第二次调用传递两个 float 类型的参数，因此调用了第二个原型的函数。该函数行为不同：它将一个参数除以另一个。因此，对 operate 的调用行为取决于传递的参数类型，因为该函数已被重载。

请注意，函数不能仅通过其返回类型来重载。至少一个参数必须具有不同的类型。

### 内联函数

inline 说明符指示编译器，对于特定函数，优先使用内联替换而非常规函数调用机制。这不会改变函数本身的行为，而是用于向编译器建议：由函数体生成的代码应插入到每个调用该函数的位置，而不是只插入一次并对其执行常规调用，后者通常涉及运行时的一些额外开销。

其声明格式为：

```cpp
inline type name ( arguments ... ) { instructions ... }
```

