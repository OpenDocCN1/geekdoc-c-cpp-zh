

## A.2.6 指针字面量

只有一个 *指针字面量*：空指针，nullptr。为保持兼容性，任何求值为 0 的常量表达式也可用作空指针。例如：

```
int* p1 = 0; // OK: null pointer
int* p2 = 2-2; // OK: null pointer
int* p3 = 1; // error: 1 is an int, not a pointer
int z = 0;
int* p4 = z; // error: z is not a constant
```

值 0 会被隐式转换为空指针。

在 C++ 中（但在 C 中不是，因此要小心 C 头文件），NULL 被定义为 0，因此你可以写：

```
int* p4 = NULL; // (given the right definition of NULL) the null pointer
```

## A.3 标识符

*标识符* 是由字母或下划线开头，后跟零个或多个（大写或小写）字母、数字或下划线组成的字符序列：

```
int foo_bar; // OK
int fooBar; // OK
int foo bar; // error: space can't be used in an identifier
int foo$bar; // error: $ can't be used in an identifier
```

以下划线开头或包含双下划线的标识符保留给实现使用；请勿使用。例如：

```
int _foo; // don't
int foo_bar; // OK
int foo__bar; // don't
int foo_; // OK
```

## A.3.1 关键字

*关键字* 是语言本身用于表达语言结构的标识符。

| 作用域解析 | |
| :--- | :--- |
| N::m | m 在命名空间 N 中；N 是命名空间或类的名称。 |
| ::m | m 在全局命名空间中。 |

请注意，成员本身可以嵌套，因此你可以得到 N::C::m；另见 §8.7。

| 后缀表达式 | |
| :--- | :--- |
| x.m | 成员访问；x 必须是类对象 |
| p->m | 成员访问；p 必须指向类对象；等价于 (*p).m |
| p[x] | 下标；等价于 (*(p+x)) |
| f(lst) | 函数调用：使用参数列表 lst 调用 f |
| T(lst) | 构造：使用参数列表 lst 构造 T |
| v++ | （后自增；v++ 的值是自增前 v 的值） |
| v-- | （后自减；v-- 的值是自减前 v 的值） |
| typeid(x) | 对 x 进行运行时类型识别 |
| typeid(T) | 对 T 进行运行时类型识别 |
| dynamic_cast<T>(x) | 将 x 转换为 T 的运行时检查转换 |
| static_cast<T>(x) | 将 x 转换为 T 的编译时检查转换 |
| const_cast<T>(x) | 向 x 的类型添加或移除 const 以获得 T 的未检查转换 |
| reinterpret_cast<T>(x) | 通过重新解释 x 的位模式将 x 转换为 T 的未检查转换 |

## A.4 作用域、存储类和生存期

C++ 中的每个名称（预处理器名称除外，令人遗憾；另见 §A.17）都存在于一个作用域中；也就是说，该名称属于可以使用它的文本区域。数据（对象）存储在内存的某个位置；用于存储对象的内存类型称为其存储类。对象的生存期是从首次初始化到最终销毁的时间段。

### A.4.1 作用域

有五种 *作用域* (§8.4)：

- 全局作用域：除非名称在某个语言结构（例如类或函数）内部声明，否则它处于全局作用域。
- 命名空间作用域：如果名称在命名空间内定义且不在某个语言结构（例如类或函数）内部，则它处于命名空间作用域。从技术上讲，全局作用域是带有“空名称”的命名空间作用域。
- 局部作用域：如果名称在函数内部声明（包括函数参数），则它处于局部作用域。
- 类作用域：如果名称是类的成员名称，则它处于类作用域。
- 语句作用域：如果名称在 for、while、switch 或 if 语句的 (...) 部分中声明，则它处于语句作用域。

变量的作用域仅延伸至其定义所在语句的末尾。例如：

```
for (int i = 0; i<v.size(); ++i) {
    // i can be used here
}
if (i < 27) // the i from the for-statement is not in scope here
```

类和命名空间作用域有名称，因此我们可以从“其他地方”引用成员。例如：

```
void f(); // in global scope

namespace N {
    void f() // in namespace scope N
    {
        int v; // in local scope
        ::f(); // call the global f()
    }
}

void f()
{
    N::f(); // call N’s f()
}
```

如果你调用 N::f() 或 ::f() 会发生什么？另见 §A.15。

### A.4.2 存储类

有三种存储类 (§17.4)：

- 自动存储：在函数中定义的变量（包括函数参数）被放置在自动存储中（即“栈上”），除非显式声明为 static。自动存储在函数调用时分配，在调用返回时释放；因此，如果函数（直接或间接）由自身调用，则可能存在多个自动数据副本：每次调用一个（§8.5.8）。
- 静态存储：在全局和命名空间作用域中声明的变量存储在静态存储中，函数和类中显式声明为 static 的变量也是如此。链接器在“程序开始运行前”分配静态存储。
- 自由存储（堆）：由 new 创建的对象在自由存储中分配。

例如：

```
vector<int> vg(10); // constructed once at program start (“before main!”)
vector<int>* f(int x)
{
    static vector<int> vs(x); // constructed in first call of f() only
    vector<int> v4(x); // constructed in each call of f()
    for (int i=1; i<10; ++i) {
        vector<int> v1(v4); // constructed in each iteration
    } // v1 destroyed here (in each iteration)
    return new vector<int>(v4); // constructed on free store as a copy of v4
    // v4 destroyed here
}
void ff()
{
    vector<int>* p = f(10); // get vector from f()
    // ...
    delete p; // delete the vector from f()
}
```

静态分配的变量 vg 和 vs 在程序终止时（“main() 之后”）销毁，前提是它们已被构造。

类成员本身不进行分配。当你在某处分配对象时，非静态成员也会被放置在那里（与它们所属的类对象具有相同的存储类）。

代码与数据分开存储。例如，成员函数不会存储在其类的每个对象中；只有一个副本与程序的其余代码一起存储。

另见 §14.3 和 §17.4。

### A.4.3 生存期

在对象可以（合法地）使用之前，必须对其进行初始化。这种初始化可以使用初始化器显式进行，也可以使用构造函数或内置类型默认初始化规则隐式进行。对象的生存期在由其作用域和存储类确定的点结束（例如，另见 §17.4 和 §B.4.2）：

- 局部（自动）对象在执行线程到达它们时构造，并在作用域结束时销毁。
- 临时对象由特定子表达式创建，并在其完整表达式结束时销毁。完整表达式是不作为其他表达式子表达式的表达式。
- 命名空间对象和静态类成员在程序开始时（“main() 之前”）构造，并在程序结束时（“main() 之后”）销毁。
- 局部静态对象在执行线程到达它们时构造，（如果已构造）在程序结束时销毁。
- 自由存储对象由 new 构造，并可选择使用 delete 销毁。

绑定到局部或命名空间引用的临时变量“生存”时间与引用一样长。例如：

```
const char* string_tbl [] = { "Mozart", "Grieg", "Haydn", "Chopin" };
const char* f(int i) { return string_tbl[i]; }
void g(string s);
void h()
{
    const string& r = f(0); // bind temporary string to r
    g(f(1)); // make a temporary string and pass it
    string s = f(2); // initialize s from temporary string
    cout << "(f3): " << f(3) // make a temporary string and pass it
         << " s: " << s
         << " r: " << r << "\n";
}
```

结果是

(f3): Chopin s: Haydn r: Mozart

为调用 f(1)、f(2) 和 f(3) 生成的字符串临时对象在其创建所在的表达式结束时销毁。但是，为 f(0) 生成的临时对象绑定到 r，并“生存”直到 h() 结束。

## A.5 表达式

本节总结了 C++ 的运算符。我们使用容易记忆的缩写，例如 m 表示成员名称，T 表示类型名称，p 表示生成指针的表达式，x 表示表达式，v 表示左值表达式，lst 表示参数列表。算术运算的结果类型由“常规算术转换”（§A.5.2.2）确定。本节中的描述是内置运算符的描述，而不是你可能自己定义的任何运算符，不过当你定义自己的运算符时，建议遵循内置运算符描述的语义规则（§9.6）。

| 作用域解析 | |
| :--- | :--- |
| N::m | m 在命名空间 N 中；N 是命名空间或类的名称。 |
| ::m | m 在全局命名空间中。 |

请注意，成员本身可以嵌套，因此你可以得到 N::C::m；另见 §8.7。

| 后缀表达式 | |
| :--- | :--- |
| x.m | 成员访问；x 必须是类对象 |
| p->m | 成员访问；p 必须指向类对象；等价于 (*p).m |
| p[x] | 下标；等价于 (*(p+x)) |
| f(lst) | 函数调用：使用参数列表 lst 调用 f |
| T(lst) | 构造：使用参数列表 lst 构造 T |
| v++ | （后自增；v++ 的值是自增前 v 的值） |
| v-- | （后自减；v-- 的值是自减前 v 的值） |
| typeid(x) | 对 x 进行运行时类型识别 |
| typeid(T) | 对 T 进行运行时类型识别 |
| dynamic_cast<T>(x) | 将 x 转换为 T 的运行时检查转换 |
| static_cast<T>(x) | 将 x 转换为 T 的编译时检查转换 |
| const_cast<T>(x) | 向 x 的类型添加或移除 const 以获得 T 的未检查转换 |
| reinterpret_cast<T>(x) | 通过重新解释 x 的位模式将 x 转换为 T 的未检查转换 |

