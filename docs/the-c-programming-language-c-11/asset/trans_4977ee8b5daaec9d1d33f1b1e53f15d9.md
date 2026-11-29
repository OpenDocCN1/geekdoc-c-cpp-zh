

```cpp
template<class Target, class Source>
Target narrow_cast(Source v)
{
  auto r = static_cast<Target>(v);    // convert the value to the target type
  if (static_cast<Source>(r) == v)
    throw runtime_error("narrow_cast<> failed");
  return r;
}
```

也就是说，如果我能将一个值转换为目标类型，再将结果转换回源类型，并得到原始值，我就对结果满意。这是语言对 {} 初始化中值应用的规则的一种推广（§6.3.5.2）。例如：

```cpp
void test(double d, int i, char* p)
{
  auto c1 = narrow_cast<char>(64);
  auto c2 = narrow_cast<char>(-64);    // will throw if chars are unsigned
  auto c3 = narrow_cast<char>(264);    // will throw if chars are 8-bit and signed

  auto d1 = narrow_cast<double>(1/3.0F); // OK
  auto u1 = narrow_cast<float>(1/3.0);   // will probably throw

  auto c4 = narrow_cast<char>(i);        // may throw
  auto f2 = narrow_cast<float>(d);       // may throw

  auto p1 = narrow_cast<char*>(i);       // compile-time error
  auto i1 = narrow_cast<int>(p);         // compile-time error

  auto d2 = narrow_cast<double>(i);      // may throw (but probably will not)
  auto i2 = narrow_cast<int>(d);         // may throw
}
```

根据你对浮点数的使用情况，为浮点数转换使用范围测试可能是有价值的，而非这种方式。这可以通过特化（§25.3.4.1）或类型萃取（§35.4.1）轻松完成。

### 11.5.1 构造

从值 e 构造类型 T 的值可以用表示法 T(e) 表示（§iso.8.5.4）。例如：

```cpp
auto d1 = double{2};    // d1==2.0
double d2 {double{2}/4};  // d1==0.5
```

T(v) 表示法的部分吸引力在于它只执行“行为良好”的转换。例如：

```cpp
void f(int);
void f(double);
void g(int i, double d)
{
    f(i);            // call f(int)
    f((double)i);    // error: {} doesn't do int to floating conversion

    f(d);            // call f(double)
    f(int(d));       // error: {} doesn't truncate
    f(static_cast<int>(d)); // call f(int) with a truncated value

    f(round(d));     // call f(double) with a rounded value
    f(static_cast<int>(round(d))); // call f(int) with a rounded value
    // if d overflows the int, this still truncates
}
```

我不认为浮点数的截断（例如，7.9 到 7）是“行为良好”的，因此在需要时必须显式指定是一件好事。如果希望进行四舍五入，我们可以使用标准库函数 round()；它执行“常规四舍五入”，例如 7.9 到 8 和 7.4 到 7。

有时令人惊讶的是，{} 构造不允许 int 到 double 的转换，但如果（这并不罕见）int 的大小与 double 的大小相同，那么某些此类转换必然会丢失信息。请考虑：

```cpp
static_assert(sizeof(int)==sizeof(double),"unexpected sizes");
```

```cpp
int x = numeric_limits<int>::max(); // largest possible integer
double d = x;
int y = x;
```

我们不会得到 x==y。但是，我们仍然可以用可以精确表示的整数字面量初始化 double。例如：

```cpp
double d { 1234 }; // fine
```

用所需类型进行显式限定并不能启用行为不良的转换。例如：

```cpp
void g2(char* p)
{
    int x = int(p);    // error: no char* to int conversion
    using Pint = int*;
    int* p2 = Pint(p); // error: no char* to int conversion
    ...
}
```

对于 T{v}，“合理行为良好”定义为从 v 到 T 具有“非收窄”（§10.5）转换，或为 T 具有适当的构造函数（§17.3）。

构造函数表示法 T{} 用于表示类型 T 的默认值。例如：

```cpp
template<class T> void f(const T&);
void g3()
{
    f(int()); // default int value
    f(complex<double>()); // default complex value
    // ...
}
```

对内置类型显式使用构造函数的值是转换为该类型的 0（§6.3.5）。因此，`int()` 是书写 `0` 的另一种方式。对于用户定义的类型 `T`，`T()` 由默认构造函数定义（§3.2.1.1, §17.6），如果有的话，否则由每个成员的默认构造 `M{}` 定义。

显式构造的无名对象是临时对象，并且（除非绑定到引用）其生存期仅限于使用它们的完整表达式（§6.4.2）。在这方面，它们与使用 `new` 创建的无名对象不同（§11.2）。

### 11.5.2 命名强制转换

某些类型转换行为不良或难以进行类型检查；它们不是从一组明确定义的参数值简单构造值。例如：

```cpp
IO_device* d1 = reinterpret_cast<IO_device*>(0xFF00); // device at 0xFF00
```

编译器无法得知整数 `0xFF00` 是否是有效地址（I/O 设备寄存器的地址）。因此，转换的正确性完全取决于程序员。显式类型转换，通常称为 _强制转换_，偶尔是必不可少的。但是，传统上它被严重滥用，是错误的主要来源。

显式类型转换的另一个经典示例是处理“原始内存”，即持有或将持有编译器未知类型对象的内存。例如，内存分配器（如 `operator new()`；§11.2.3）可能返回指向新分配内存的 `void*`：

```cpp
void* my_allocator(size_t);
void f()
{
    int* p = static_cast<int*>(my_allocator(100)); // new allocation used as ints
    // ...
}
```

编译器不知道 `void*` 指向的对象的类型。

命名强制转换背后的基本思想是使类型转换更加可见，并允许程序员表达强制转换的意图。

- `static_cast` 在相关类型之间进行转换，例如同一类层次结构中的一种指针类型到另一种、整数类型到枚举、或浮点类型到整数类型。它还执行由构造函数（§16.2.6, §18.3.3, §iso.5.2.9）和转换运算符（§18.4）定义的转换。
- `reinterpret_cast` 处理不相关类型之间的转换，例如整数到指针或指针到不相关的指针类型（§iso.5.2.10）。
- `const_cast` 在仅在 `const` 和 `volatile` 限定符上不同的类型之间进行转换（§iso.5.2.11）。
- `dynamic_cast` 对指针和引用进行类层次结构中的运行时检查转换（§22.2.1, §iso.5.2.7）。

命名强制转换之间的这些区别允许编译器应用一些最小的类型检查，并使程序员更容易找到表示为 `reinterpret_cast` 的更危险的转换。某些 `static_cast` 是可移植的，但很少有 `reinterpret_cast` 是可移植的。对 `reinterpret_cast` 几乎不做任何保证，但通常它会生成一个新类型的值，该值与其参数具有相同的位模式。如果目标至少具有与原始值一样多的位，我们可以将结果 `reinterpret_cast` 回其原始类型并使用它。只有当 `reinterpret_cast` 的结果转换回精确的原始类型时，其结果才保证可用。请注意，`reinterpret_cast` 是必须用于函数指针的转换类型（§12.5）。请考虑：

```cpp
char x = 'a';
int* p1 = &x; // error: no implicit char* to int* conversion
int* p2 = static_cast<int*>(&x); // error: no implicit char* to int* conversion
int* p3 = reinterpret_cast<int*>(&x); // OK: on your head be it
```

```cpp
struct B { /* ... */ };
struct D : B { /* ... */ };

B* pb = new D; // OK: implicit conversion from D* to B*
D* pd = pb; // error: no implicit conversion from B* to D*
D* pd = static_cast<D*>(pb); // OK
```

类指针之间和类引用类型之间的转换在 §22.2 中讨论。

如果你想使用显式类型转换，请花时间考虑它是否 _真正_ 必要。在 C++ 中，在 C 需要它的大多数情况下（§13.3）以及早期版本的 C++ 需要它的许多情况下（§13.2, §44.2.3），显式类型转换都是不必要的。在许多程序中，可以完全避免显式类型转换；在其他程序中，其使用可以局限于少数几个例程。

### 11.5.3 C 风格强制转换

C++ 从 C 继承了表示法 `(T)e`，它执行可以表示为 `static_cast`、`reinterpret_cast` 和 `const_cast` 组合的任何转换，以从表达式 `e` 生成类型 `T` 的值（§44.2.3）。不幸的是，C 风格强制转换还可以将指向类的指针转换为指向该类私有基类的指针。绝不要这样做，如果误操作，请希望编译器发出警告。这种 C 风格强制转换比命名转换运算符危险得多，因为该表示法在大型程序中难以发现，并且程序员意图的转换类型并不明确。也就是说，`(T)e` 可能正在执行相关类型之间的可移植转换、不相关类型之间的不可移植转换，或者从指针类型中删除 `const` 修饰符。如果不了解 `T` 和 `e` 的精确类型，你就无法判断。

