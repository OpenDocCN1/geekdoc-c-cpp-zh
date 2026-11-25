

vector<double> vd1(10);      // small vector
vector<double> vd2(1000000); // large vector
vector<double> vd3(s);       // vector of some unknown size
// ... fill vd1, vd2, vd3 with values ...
print(vd1);
print(vd2);
print(vd3);
}

这段代码可以工作，但第一次调用 print() 必须拷贝十个 double（大约 80 字节），第二次调用必须拷贝一百万个 double（大约 8 兆字节），而我们不知道第三次调用要拷贝多少。我们必须问自己一个问题：“我们为什么要拷贝任何东西？”我们只是想打印这些向量，而不是复制它们的元素。显然，必须有一种方法可以让我们向函数传递变量而不拷贝它。打个比方，如果你被要求列出图书馆里的书，图书管理员不会把图书馆大楼及其所有内容的副本寄给你；他们会把图书馆的地址发给你，这样你就可以去查看那些书。所以，我们需要一种方法，把向量的“地址”而不是向量的副本传给 print() 函数。这样的“地址”称为引用，用法如下：

```cpp
void print(const vector<double>& v)      // pass-by-const-reference
{
    cout << "{ ";
    for (int i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i != v.size() - 1) cout << ", ";
    }
    cout << " }\n";
}
```

& 表示“引用”，const 的作用是防止 print() 意外修改其参数。除了参数声明的变化之外，其他一切都与之前相同；唯一的变化是，print() 不再对副本进行操作，而是通过引用回到参数。注意短语“refer back”；这样的参数称为引用，因为它们“引用”定义在其他地方的对象。我们可以像之前一样调用这个 print()：

```cpp
void f(int x)
{
    vector<double> vd1(10);      // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(s);       // vector of some unknown size
    // ... fill vd1, vd2, vd3 with values
    print(vd1);
    print(vd2);
    print(vd3);
}
```

我们可以用图形说明这一点：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_311_0.png)

const 引用有一个有用的特性：我们不会意外修改传递的对象。例如，如果我们犯了一个愚蠢的错误，试图在 print() 内部给一个元素赋值，编译器会捕获它：

```cpp
void print(const vector<double>& v) // pass-by-const-reference
{
    v[i] = 7; // error: v is a const (is not mutable)
    // ...
}
```

按 const 引用传递是一种有用且流行的机制。再考虑一下 my_find() 函数（§8.5.1），它在字符串向量中查找字符串。按值传递会不必要地昂贵：

```cpp
int my_find(vector<string>& vs, string s); // pass-by-value: copy
```

如果向量包含成千上万个字符串，即使在快速计算机上，你也可能会注意到花费的时间。因此，我们可以通过让 my_find() 按 const 引用传递其参数来改进它：

```cpp
// pass-by-const-reference: no copy; read-only access
int my_find(const vector<string>& vs, const string& s);
```

## 8.5.5 按引用传递

但是，如果我们确实希望函数修改其参数怎么办？有时，这是完全合理的愿望。例如，我们可能希望有一个 init() 函数，为向量元素赋值：

```cpp
void init(vector<double>& v)    // pass-by-reference
{
    for (int i = 0; i < v.size(); ++i) v[i] = i;
}
```

```cpp
void g(int x)
{
    vector<double> vd1(10);        // small vector
    vector<double> vd2(1000000);   // large vector
    vector<double> vd3(x);         // vector of some unknown size

    init(vd1);
    init(vd2);
    init(vd3);
}
```

在这里，我们希望 init() 修改参数向量，因此我们没有拷贝（没有使用按值传递）也没有将引用声明为 const（没有使用按 const 引用传递），而是简单地向向量传递了一个“普通引用”。

让我们从更技术的角度考虑引用。引用是一种结构，允许用户为对象声明一个新名称。例如，int& 是 int 的引用，因此我们可以写：

```cpp
int i = 7;

int& r = i;        // r is a reference to i
r = 9;             // i becomes 9
i = 10;
cout << r << ' ' << i << '\n';    // write: 10 10
```

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_312_0.png)

也就是说，对 r 的任何使用实际上都是对 i 的使用。

引用可以作为简写很有用。例如，我们可能有一个

```cpp
vector<vector<double> > v;    // vector of vector of double
```

并且我们需要多次引用某个元素 v(f(x))[g(y)]。显然，v(f(x))[g(y)] 是一个复杂的表达式，我们不想重复多次。如果我们只需要它的值，可以写：

```cpp
double val = v(f(x))[g(y)]; // val is the value of v(f(x))[g(y)]
```

并反复使用 val。但是，如果我们需要既从 v(f(x))[g(y)] 读取，又向 v(f(x))[g(y)] 写入怎么办？那么，引用就派上用场了：

```cpp
double& var = v(f(x))[g(y)]; // var is a reference to v(f(x))[g(y)]
```

现在我们可以通过 var 读取和写入 v(f(x))[g(y)]。例如：

```cpp
var = var / 2 + sqrt(var);
```

引用的这一关键特性，即引用可以作为某个对象的方便简写，正是它们作为参数有用的原因。例如：

```cpp
// pass-by-reference let the function refer back to the variable passed
int f(int& x)
{
    x = x + 1;
    return x;
}
int main()
{
    int xx = 0;
    cout << f(xx) << '\n'; // write: 1
    cout << xx << '\n'; // write: 1; it changed the value of xx
    int yy = 7;
    cout << f(yy) << '\n'; // write: 8
    cout << yy << '\n'; // write: 8; it changed the value of yy
}
```

我们可以这样说明按引用传递参数：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_313_0.png)

将其与 §8.5.3 中的类似示例进行比较。

按引用传递显然是一种非常强大的机制：我们可以让函数直接对传递引用的任何对象进行操作。例如，交换两个值是许多算法（如排序）中极其重要的操作。使用引用，我们可以编写一个交换 double 的函数，如下所示：

```cpp
void swap(double& d1, double& d2)
{
    double temp = d1;    // copy d1's value to temp
    d1 = d2;             // copy d2's value to d1
    d2 = temp;           // copy d1's old value to d2
}
```

```cpp
int main()
{
    double x = 1;
    double y = 2;
    cout << "x=" << x << " y=" << y << "\n"; // write: x=1 y=2
    swap(x, y);
    cout << "x=" << x << " y=" << y << "\n"; // write: x=2 y=1
}
```

标准库为每种可拷贝的类型提供了 swap()，因此你不需要为每种类型自己编写 swap()。

## 8.5.6 按值传递与按引用传递

你应该何时使用按值传递、按引用传递和按 const 引用传递？首先考虑一个技术示例：

```cpp
void f(int a, int& t, const int& cr)
{
    ++a;    // change the local a
    ++t;    // change the object referred to by t
    ++cr;   // error: cr is const
}
```

如果你想更改传递对象的值，必须使用非 const 引用：按值传递会给你一个副本，而按 const 引用传递会阻止你更改传递对象的值。因此我们可以尝试：

```cpp
void g(int a, int& r, const int& cr)
{
    ++a;        // change the local a
    ++r;        // change the object referred to by r
    int x = cr; // read the object referred to by cr
}
```

```cpp
int main()
{
    int x = 0;
    int y = 0;
    int z = 0;

    g(x, y, z);   // x==0; y==1; z==0
    g(1, 2, 3);   // error: reference argument r needs a variable to refer to
    g(1, y, 3);   // OK: since cr is const we can pass a literal
}
```

因此，如果你想更改按引用传递的对象的值，就必须传递一个对象。从技术上讲，整数字面量 2 只是一个值（右值），而不是持有值的对象。你需要为 g() 的参数 r 提供一个左值，即可以出现在赋值语句左侧的东西。

请注意，const 引用不需要左值。它可以像初始化或按值传递一样执行转换。基本上，在最后一次调用 g(1, y, 3) 中发生的情况是，编译器为 g() 的参数 cr 预留了一个 int 供其引用：

```cpp
g(1, y, 3);   // means: int __compiler_generated = 3; g(1, y, __compiler_generated)
```

这样的编译器生成对象称为临时对象或简称临时对象。我们的经验法则是：

- 1. 使用按值传递来传递非常小的对象。
- 2. 使用按 const 引用传递来传递不需要修改的大对象。
- 3. 返回结果，而不是通过引用参数修改对象。
- 4. 只有在不得不的情况下才使用按引用传递。

