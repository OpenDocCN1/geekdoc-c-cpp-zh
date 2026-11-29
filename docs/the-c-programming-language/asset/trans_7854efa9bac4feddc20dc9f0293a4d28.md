
### 10.5.2.2 浮点转换

浮点值可以转换为另一种浮点类型。如果源值可以在目标类型中精确表示，则结果是原始的数值。如果源值介于两个相邻的目标值之间，则结果是其中之一。否则，行为未定义。例如：

```cpp
float f1 = FLT_MAX;        // largest float value
double d = f1;             // OK: d == f1

double d2 = DBL_MAX;       // largest double value
float f2 = d2;             // undefined if FLT_MAX<DBL_MAX

long double ld = d2;       // OK: ld = d2
long double ld2 = numeric_limits<long double>::max();
double d3 = ld2;           // undefined if sizeof(long double)>sizeof(double)
```

DBL_MAX 和 FLT_MAX 定义在 <climits> 中；numeric_limits 定义在 <limits> 中（§40.2）。

### 10.5.2.3 指针和引用转换

任何指向对象类型的指针都可以隐式转换为 void*（§7.2.1）。指向派生类的指针（引用）可以隐式转换为指向可访问且无二义性的基类的指针（引用）（§20.2）。注意，函数指针或成员指针不能隐式转换为 void*。

一个求值为 0 的常量表达式（§10.4）可以隐式转换为任何指针类型的空指针。类似地，求值为 0 的常量表达式可以隐式转换为指向成员的指针类型（§20.6）。例如：

```cpp
int* p = (1+2)*(2-(1-1));   // OK, but weird
```

优先使用 nullptr（§7.2.2）。

T* 可以隐式转换为 const T*（§7.5）。类似地，T& 可以隐式转换为 const T&。

### 10.5.2.4 指向成员的指针转换

指向成员的指针和引用可以按照 §20.6.3 中所述进行隐式转换。

### 10.5.2.5 布尔转换

指针、整型和浮点值可以隐式转换为 bool（§6.2.2）。非零值转换为 true；零值转换为 false。例如：

```cpp
void f(int* p, int i)
{
    bool is_not_zero = p;       // true if p!=0
    bool b2 = i;                // true if i!=0
    // ...
}
```

指针到 bool 的转换在条件中很有用，但在其他地方令人困惑：

```cpp
void f(int);
void fb(bool);

void ff(int* p, int* q)
{
    if (p) do_something(p);        // OK
    if (q!=nullptr) do_something(q); // OK, but verbose
    // ...
    int i = p;                     // error: no pointer to int conversion
    fb(p);                         // OK: pointer to bool conversion (surprise!?)
}
```

希望编译器会对 fb(p) 发出警告。

### 10.5.2.6 浮点-整型转换

当浮点值转换为整数值时，小数部分会被丢弃。换句话说，从浮点类型到整型类型的转换会截断。例如，int(1.6) 的值是 1。如果截断后的值无法在目标类型中表示，则行为未定义。例如：

```cpp
int i = 2.7;            // i becomes 2
char b = 2000.7;        // undefined for 8-bit chars: 2000 cannot be represented as an 8-bit char
```

从整型到浮点类型的转换在硬件允许的范围内是数学上正确的。如果整型值不能精确表示为浮点类型的值，就会发生精度损失。例如：

```cpp
int i = float(1234567890);
```

在 int 和 float 都使用 32 位表示的机器上，i 的值是 1234567936。

显然，最好避免可能破坏值的隐式转换。事实上，编译器可以检测并对一些明显危险的转换发出警告，例如从浮点到整型以及从 long int 到 char。然而，通用的编译时检测不切实际，因此程序员必须小心。当“小心”还不够时，程序员可以插入显式检查。例如：

```cpp
char checked_cast(int i)
{
    char c = i;      // warning: not portable (§10.5.2.1)
    if (i != c) throw std::runtime_error("Int-to-char check failed");
    return c;
}

void my_code(int i)
{
    char c = checked_cast(i);
    // ...
}
```

§25.2.5.1 中介绍了一种更通用的表示带检查的转换的技术。

要以保证可移植的方式进行截断，需要使用 `numeric_limits`（§40.2）。在初始化中，可以通过使用 `{}`-初始化器表示法（§6.3.5）来避免截断。

### 10.5.3 通常算术转换

这些转换在二元运算符的操作数上执行，以将它们转换为公共类型，然后该类型用作结果的类型：

- [1] 如果任一操作数的类型为 `long double`，则另一个操作数转换为 `long double`。
  - 否则，如果任一操作数为 `double`，则另一个操作数转换为 `double`。
  - 否则，如果任一操作数为 `float`，则另一个操作数转换为 `float`。
  - 否则，对两个操作数执行整型提升（§10.5.1）。
- [2] 否则，如果任一操作数为 `unsigned long long`，则另一个操作数转换为 `unsigned long long`。
  - 否则，如果一个操作数是 `long long int`，另一个是 `unsigned long int`，那么如果 `long long int` 可以表示 `unsigned long int` 的所有值，则将 `unsigned long int` 转换为 `long long int`；否则，两个操作数都转换为 `unsigned long long int`。
  - 否则，如果一个操作数是 `long int`，另一个是 `unsigned int`，那么如果 `long int` 可以表示 `unsigned int` 的所有值，则将 `unsigned int` 转换为 `long int`；否则，两个操作数都转换为 `unsigned long int`。
  - 否则，如果任一操作数为 `long`，则另一个操作数转换为 `long`。
  - 否则，如果任一操作数为 `unsigned`，则另一个操作数转换为 `unsigned`。
  - 否则，两个操作数都是 `int`。

这些规则使得将一个无符号整数转换为可能具有更大尺寸的有符号整数类型时，结果由实现定义。这是避免混用无符号整数和有符号整数的又一个理由。

### 10.6 建议

- [1] 优先使用标准库，而不是其他库和“手工编写的代码”；§10.2.8。
- [2] 只有在必须时才使用字符级输入；§10.2.3。
- [3] 读取时，始终考虑非良构输入；§10.2.3。
- [4] 优先使用合适的抽象（类、算法等），而不是直接使用语言特性（例如 `ints`、语句）；§10.2.8。
- [5] 避免复杂的表达式；§10.3.3。
- [6] 如果对运算符优先级有疑问，请加括号；§10.3.3。
- [7] 避免求值顺序未定义的表达式；§10.3.2。
- [8] 避免窄化转换；§10.5.2。
- [9] 定义符号常量以避免“魔法常量”；§10.4.1。
- [10] 避免窄化转换；§10.5.2。

本页有意留空

## 11 选择操作

> *当有人说*
> *“我想要一种编程语言，*
> *在其中我只需说出我希望完成的事情，”*
> *就给他一根棒棒糖。*
> — Alan Perlis

- 其他运算符
  - 逻辑运算符；位逻辑运算符；条件表达式；递增和递减
- 自由存储区
  - 内存管理；数组；获取内存空间；重载 new
- 列表
  - 实现模型；限定列表；非限定列表
- Lambda 表达式
  - 实现模型；Lambda 的替代方案；捕获；调用和返回；Lambda 的类型
- 显式类型转换
  - 构造；命名强制转换；C 风格强制转换；函数风格强制转换
- 建议

### 11.1 其他运算符

本节考察一组大杂烩式的简单运算符：逻辑运算符（&&、|| 和 !）、位逻辑运算符（&、|、^、<< 和 >>）、条件表达式（?:），以及递增和递减运算符（++ 和 --）。除了它们的细节不适合放在运算符讨论的其他部分之外，它们几乎没有共同之处。
