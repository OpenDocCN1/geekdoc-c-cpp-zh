

也就是说，对 r 的任何使用实际上都是对 x 的使用。

引用可作为简写非常有用。例如，我们可能有一个

```
vector< vector<double> > v; // vector of vector of double
```

并且我们需要多次引用某个元素 `v[f(i)][g(y)]`。显然，`v[f(i)][g(y)]` 是一个我们不想重复超过必要次数的复杂表达式。如果我们只需要它的值，可以写

```
double val = v[f(i)][g(y)]; // val is the value of v[f(i)][g(y)]
```

并反复使用 `val`。但是，如果我们既需要从 `v[f(i)][g(y)]` 读取，又需要向 `v[f(i)][g(y)]` 写入呢？这时，引用就很有用了：

```
double& var = v[f(i)][g(y)]; // var is a reference to v[f(i)][g(y)]
```

现在我们可以通过 `var` 读取和写入 `v[f(i)][g(y)]`。例如：

```
var = var/2+sqrt(var);
```

引用的这一关键特性，即引用可以作为某个对象的方便简写，使得它们作为参数非常有用，如 §7.4.4 中 `print()` 所示。

按引用传递显然是一种非常强大的机制：我们可以让函数直接对传递引用的任何对象进行操作。例如，交换两个值是许多算法（如排序）中极其重要的操作。使用引用，我们可以编写一个交换 double 的函数，如下所示：

```
void swap(double& d1, double& d2)
{
    double temp = d1; // copy d1's value to temp
    d1 = d2; // copy d2's value to d1
    d2 = temp; // copy d1's old value to d2
}
```

```
int main()
{
    double x = 1;
    double y = 2;
    cout << "x=" << x << " y=" << y << "\n"; // write: x=1 y=2
    swap(x,y);
    cout << "x=" << x << " y=" << y << "\n"; // write: x=2 y=1
}
```

标准库为每种可复制的类型提供了 `swap()`，因此你不必为每种类型自己编写 `swap()`。

## 7.4.6 按值传递与按引用传递

何时应该使用按值传递、按引用传递和按常量引用传递？首先考虑一个技术示例：

```
void f(int a, int& r, const int& cr)
{
 ++a; // change the local a
 ++r; // change the object referred to by r
 ++cr; // error: cr is const
}
```

如果你想更改传递对象的值，必须使用非常量引用：按值传递会给你一个副本，而按常量引用传递会阻止你更改传递对象的值。因此，我们可以尝试

```
void g(int a, int& r, const int& cr)
{
 ++a; // change the local a
 ++r; // change the object referred to by r
 int x = cr; // read the object referred to by cr
}
```

```
int main()
{
 int x = 0;
 int y = 0;
 int z = 0;

 g(x,y,z); // x=0; y=1; z=0
 g(1,2,3); // error: reference argument r needs a variable to refer to
 g(1,y,3); // OK: since cr is const we can pass a literal
}
```

因此，如果你想更改通过引用传递的对象的值，就必须传递一个对象。从技术上讲，整数字面量 2 只是一个值（右值），而不是持有值的对象。你需要为 g() 的参数 r 提供一个左值，即可以出现在赋值语句左侧的东西。

请注意，常量引用不需要左值。它可以像初始化或按值传递一样执行转换。基本上，在最后一次调用 g(1,y,3) 中，编译器会预留一个 int 供 g() 的参数 r 引用：

```
g(1,y,3); // means: int compiler_generated = 3; g(1,y, compiler_generated)
```

这样的编译器生成的对象称为临时对象，或简称临时对象。

### 我们的经验法则是：

- [1] 使用按值传递来传递非常小的对象。
- [2] 使用按常量引用传递来传递不需要修改的大对象。
- [3] 返回结果，而不是通过引用参数修改对象。
- [4] 只有在不得不的情况下才使用按引用传递。

这些规则能产生最简单、最不易出错且最高效的代码。所谓“非常小”，是指一两个 int、一两个 double 或类似的东西。

第三条规则反映了当你想使用函数来更改变量值时，你有选择。考虑：

```
int incr1(int a) { return a+1; } // return the new value as the result
void incr2(int& a) { a += 1; } // modify object passed as reference
```

```
int x = 7;
x = incr1(x); // pretty obvious
incr2(x); // pretty obscure
```

我们为什么要使用非常量引用参数？偶尔，它们是必不可少的

- 用于操作容器（例如 vector）和其他大对象
- 用于更改多个对象的函数

例如：

```
void larger(vector<int>& v1, vector<int>& v2)
// make each element in v1 the larger of the corresponding elements in v1 and v2;
// similarly, make each element of v2 the smaller
{
if (v1.size()<=v2.size())
error("larger(): different sizes");
for (int i=0; i<v1.size(); ++i)
if (v1[i]<v2[i])
swap(v1[i], v2[i]);
}
```

对于 larger() 这样的函数，使用按引用传递参数（或其逻辑等价物；§19.3.2）是唯一合理的选择。

如果我们仅仅为了避免复制而使用引用，则使用常量引用。因此，当我们看到非常量引用参数时，我们假设该函数会更改其参数的值；也就是说，当我们看到按非常量引用传递时，我们假设该函数不仅可以修改传递的参数，而且会修改，因此我们必须仔细检查调用，以确保它按我们预期的方式工作。

## 7.4.7 参数检查和转换

传递参数是用调用中指定的实际参数初始化函数的形式参数。考虑：

```
void f(T x);
f(y); // initialize x with y (see §7.2.2)
T x = y;
```

只要初始化 T x = y; 合法，调用 f(y) 就是合法的，并且当合法时，两个 x 获得相同的值。例如：

```
void f(double x);
void g(int y)
{
f(y);
double x = y; // initialize x with y (see §7.2.2)
}
```

请注意，要用 y 初始化 x，我们需要将 int 转换为 double。在调用 f() 时也会发生同样的情况。f() 接收到的 double 值与存储在 x 中的值相同。

转换通常很有用，但偶尔会产生令人惊讶的结果（参见 §2.9）。因此，我们必须小心处理它们，并希望编译器发出警告。例如：

```
g(7.8); // truncate 7.8 to 7; did you really mean to do that?
int x = 7.8; // truncate 7.8 to 7; did you really mean to do that?
```

如果你确实想将 double 值截断为 int，请明确说明 [CG: ES.46]。我们可以使用 Core Guideline 支持库中的缩小操作，作为 PPP_support 的一部分提供：narrow<T>(x)：检查 x，如果将 x 转换为 T 后会丢失信息，则抛出 narrowing_error。例如：

```
void conv1(double y)
{
    int x = narrow<int>(y); // checked conversion
}
```

这样，下一个查看此代码的程序员就可以看出你考虑过潜在问题，并且如果丢失信息，你会得到一个错误。另一方面，当我们想要四舍五入时，可以使用 PPP_support 中的 round_to()。例如：

```
void conv2(double y)
{
    int x = round_to<int>(y); // 4/5 rounding
}
```

在科学计算中，我们经常需要在整数和浮点值之间进行转换。你可以在我们的图形库中找到示例（§11.7.5 和 §13.3）。对于从 int 到 double 的转换，我们使用 double() 表示法：例如：

```
void conv3(int x, int y)
{
    double z = double(x)/y; // x/y would have truncated
}
```

> 试试这个
> 尝试类似上面的示例，转换 int、double 和 char 的所有组合。使用值 1001、7.7 和 'x'。尝试隐式转换和 narrow。写出程序能够编译的情况的结果。你得到了哪些错误和警告？

## 7.4.8 函数调用实现

但是，计算机究竟如何执行函数调用？第 5 章和第 6 章中的 expression()、term() 和 primary() 函数非常适合用来说明这一点，除了一个细节：它们不接受任何参数，因此我们无法用它们来解释参数是如何传递的。但是等等！它们必须接受一些输入；如果不接受，它们就无法做任何有用的事情。它们确实接受一个隐式参数：它们使用一个名为 ts 的 Token_stream 来获取输入；ts 是一个全局变量。这有点

