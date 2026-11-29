

## 10.5.2.2 浮点数转换

浮点值可以转换为另一种浮点类型。如果源值可以在目标类型中精确表示，则结果为原始数值。如果源值介于两个相邻的目标值之间，则结果是其中之一。否则，行为未定义。例如：

```
float f = FLT_MAX;     // largest float value
double d = f;          // OK: d == f

double d2 = DBL_MAX;   // largest double value
float f2 = d2;         // undefined if FLT_MAX < DBL_MAX

long double ld = d2;   // OK: ld == d2
long double ld2 = numeric_limits<double>::max();
double d3 = ld2;       // undefined if sizeof(long double) > sizeof(double)
```

DBL_MAX 和 FLT_MAX 定义于 <climits>；numeric_limits 定义于 <limits>（§40.2）。

## 10.5.2.3 指针和引用转换

指向对象类型的任何指针都可以隐式转换为 void*（§7.2.1）。指向派生类的指针（引用）可以隐式转换为可访问且无歧义基类的指针（引用）（§20.2）。请注意，指向函数的指针或指向成员的指针不能隐式转换为 void*。

求值为 0 的常量表达式（§10.4）可以隐式转换为任何指针类型的空指针。同样，求值为 0 的常量表达式可以隐式转换为指向成员的类型（§20.6）。例如：

```
int* p = (1+2)*(2-(1+1));  // OK, but weird
```

推荐使用 nullptr（§7.2.2）。

T* 可以隐式转换为 const T*（§7.5）。同样，T& 可以隐式转换为 const T&。

## 10.5.2.4 指向成员的转换

指向成员的指针和引用可以按 §20.6.3 中所述进行隐式转换。

## 10.5.2.5 布尔转换

指针、整型和浮点值可以隐式转换为 bool（§6.2.2）。非零值转换为 true；零值转换为 false。例如：

```
void f(int* p, int i)
{
    bool is_not_zero = p;   // true if p!=0
    bool b2 = i;            // true if i!=0
    ...                     // ...
}
```

指向 `bool` 的转换在条件中很有用，但在其他地方则令人困惑：

```
void fi(int);
void fb(bool);

void ff(int* p, int* q)
{
  if (p) do_something(*p);      // OK
  if (q!=nullptr) do_something(*q);   // OK, but verbose
  // ...
  fi(p);                       // error: no pointer to int conversion
  fb(p);                       // OK: pointer to bool conversion (surprise!?)
}
```

希望编译器对 `fb(p)` 发出警告。

## 10.5.2.6 浮点-整型转换

当浮点值转换为整型值时，小数部分被丢弃。换句话说，从浮点类型到整型的转换会截断。例如，`int(1.6)` 的值为 **1**。如果截断后的值无法在目标类型中表示，则行为未定义。例如：

```
int i = 2.7;       // i becomes 2
char b = 2000.7;   // undefined for 8-bit chars: 2000 cannot be represented as an 8-bit char
```

从整型到浮点类型的转换在硬件允许的范围内尽可能数学正确。如果整型值无法精确表示为浮点类型的值，则会发生精度丢失。例如：

```
int i = float(1234567890);
```

在 `int` 和 `float` 均使用 32 位表示的机器上，`i` 的值为 **1234567936**。

显然，最好避免可能破坏值的隐式转换。事实上，编译器可以检测并警告一些明显危险的转换，例如浮点到整型以及 `long int` 到 `char`。然而，一般的编译时检测不切实际，因此程序员必须小心。当“小心”还不够时，程序员可以插入显式检查。例如：

```
char checked_cast(int i)
{
  char c = i;    // warning: not portable (§10.5.2.1)
  if (i != c) throw std::runtime_error("int-to-char check failed");
  return c;
}

void my_code(int i)
{
  char c = checked_cast(i);
  // ...
}
```

更通用的表达检查转换的技术将在 §25.2.5.1 中介绍。

要以可移植的方式进行截断，需要使用数值限制（§40.2）。

在初始化中，可以通过使用 {}–初始化符号（§6.3.5）来避免截断。

## 10.5.3 通常的算术转换

这些转换作用于二元运算符的操作数，以将它们带到一个共同类型，然后将其用作结果的类型：

- [1] 如果任一操作数的类型为 long double，则将另一个转换为 long double。
  - 否则，如果任一操作数为 double，则将另一个转换为 double。
  - 否则，如果任一操作数为 float，则将另一个转换为 float。
  - 否则，对两个操作数进行整型提升（§10.5.1）。

- [2] 否则，如果任一操作数为 unsigned long long，则将另一个转换为 unsigned long long。
  - 否则，如果一个操作数是 long long int 而另一个是 unsigned long int，则如果 long long int 可以表示 unsigned long int 的所有值，将 unsigned long int 转换为 long long int；否则，将两个操作数都转换为 unsigned long long int。
  - 否则，如果一个操作数是 long int 而另一个是 unsigned int，则如果 long int 可以表示 unsigned int 的所有值，将 unsigned int 转换为 long int；否则，将两个操作数都转换为 unsigned long int。
  - 否则，如果任一操作数为 long，则将另一个转换为 long。
  - 否则，如果任一操作数为 unsigned，则将另一个转换为 unsigned。
  - 否则，两个操作数均为 int。

这些规则使得将无符号整数转换为可能更大的有符号整数的结果由实现定义。这是避免混合使用无符号和有符号整数的又一个理由。

## 10.6 建议

- [1] 优先使用标准库而非其他库和“手工编写的代码”；§10.2.8。
- [2] 仅在不得已时才使用字符级输入；§10.2.3。
- [3] 读取时，始终考虑格式错误的输入；§10.2.3。
- [4] 优先使用合适的抽象（类、算法等），而非直接使用语言特性（例如 int、语句）；§10.2.8。
- [5] 避免复杂的表达式；§10.3.3。
- [6] 对运算符优先级存疑时，加上括号；§10.3.3。
- [7] 避免求值顺序未定义的表达式；§10.3.2。
- [8] 避免收窄转换；§10.5.2。
- [9] 定义符号常量以避免“魔术常量”；§10.4.1。
- [10] 避免收窄转换；§10.5.2。

*本页故意留空*

## 选择操作

> “我只需要一种编程语言，让我只需说出我想做的事，”然后给他一根棒棒糖。
> - Alan Perlis

- 杂项运算符
  - 逻辑运算符；按位逻辑运算符；条件表达式；自增和自减
- 自由存储
  - 内存管理；数组；获取内存空间；重载 `new`
- 列表
  - 实现模型；限定列表；非限定列表
- Lambda 表达式
  - 实现模型；Lambda 的替代方案；捕获；调用与返回；Lambda 的类型
- 显式类型转换
  - 构造；具名转换；C 风格转换；函数风格转换
- 建议

### 11.1 杂项运算符

本节考察了一组简单的运算符：逻辑运算符（&&、|| 和 !）、按位逻辑运算符（&、|、^、~、<< 和 >>）、条件表达式（?）以及自增和自减运算符（++ 和 --）。除了细节不适合放在运算符的其他讨论中之外，它们几乎没有共同点。

### 11.1.1 逻辑运算符

逻辑运算符 &&（与）、||（或）和 !（非）接受算术和指针类型的操作数，将它们转换为 bool，并返回 bool 结果。&& 和 || 运算符仅在必要时才对第二个参数求值，因此可以用于控制求值顺序（§10.3.2）。例如：

```
while (p && !whitespace(*p)) ++p;
```

在这里，如果 p 是 nullptr，则不会对其解引用。

### 11.1.2 按位逻辑运算符

按位逻辑运算符 &（与）、|（或）、^（异或，xor）、~（取补）、>>（右移）和 <<（左移）应用于整型对象——即 char、short、int、long、long long 及其无符号对应类型，以及 bool、wchar_t、char16_t 和 char32_t。普通枚举（但不是枚举类）可以隐式转换为整型并用作按位逻辑运算的操作数。通常的算术转换（§10.3.3）确定结果的类型。

按位逻辑运算符的典型用途是实现小集合（位向量）的概念。在这种情况下，无符号整数的每一位代表集合的一个成员，位数限制了成员数量。二元运算符 & 被解释为交集，| 为并集，^ 为对称差，~ 为补集。枚举可以用于命名此类集合的成员。下面是从 ostream 实现中借用的一个小示例：

```
enum ios_base::iostate {
    goodbit=0, eofbit=1, failbit=2, badbit=4
};
```

流的实现可以这样设置和测试其状态：

```
state = goodbit;
// ...
if (state&(badbit|failbit)) // stream not good
```

额外的括号是必要的，因为 & 的优先级高于 |（§10.3）。

当函数到达输入末尾时，可能会这样报告：

```
state |= eofbit;
```

|= 运算符用于向状态添加位。简单的赋值 state=eofbit 会清除所有其他位。

这些流状态标志可以从流实现之外观察到。例如，我们可以这样查看两个流的状态有何不同：

```
int old = cin.rdstate(); // rdstate() returns the state
// ... use cin ...
if (cin.rdstate() != old) { // has anything changed?
    // ...
}
```

计算流状态差异并不常见。对于其他类似类型，计算差异是必不可少的。例如，考虑比较表示正在处理的中断集合的位向量与表示等待处理的中断集合的另一个位向量。

