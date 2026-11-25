

基于多个参数的重载解析时，我们首先为每个参数找到最佳匹配。如果一个函数对每个参数的匹配程度至少和其他所有函数一样好，并且对其中一个参数的匹配程度优于其他所有函数，则选择该函数；否则该调用是歧义的。例如：

```
void f(int, const string&, double);
void f(int, const char*, int);
```

```
f(1,"hello",1);        // OK: call f(int, const char*, int)
f(1,string("hello"),1.0); // OK: call f(int, const string&, double)
f(1, "hello",1.0);     // error: ambiguous
```

在最后一次调用中，"hello" 无需转换即可匹配 const char*，但匹配 const string& 仅需一次转换。另一方面，1.0 无需转换即可匹配 double，但匹配 int 仅需一次转换，因此两个 f() 都不是比另一个更好的匹配。

如果这些简化规则与您的编译器所说的以及您认为合理的内容不一致，请首先考虑您的代码是否比必要的更复杂。如果是，请简化您的代码；如果不是，请查阅专家级参考资料。

## A.9.2 默认参数

通用函数有时需要的参数比最常见情况所需的更多。为处理这种情况，程序员可以提供默认参数，以便在函数调用者未指定参数时使用。例如：

```
void f(int, int=0, int=0);
f(1,2,3);
f(1,2);        // calls f(1,2,0)
f(1);          // calls f(1,0,0)
```

只有尾随参数可以设为默认值并在调用时省略。例如：

```
void g(int, int =7, int); // error: default for non-trailing argument
f(1,,1);        // error: second argument missing
```

重载可以作为使用默认参数的替代方案（反之亦然）。

## A.9.3 未指定的参数

可以在不指定参数数量或类型的情况下声明函数。这由省略号 (. . .) 表示，意为“以及可能更多参数”。例如，以下是 arguably 最著名的 C 函数 printf() (§27.6.1, §B.11.2) 的声明及一些调用：

```
void printf(const char* format ...); // takes a format string and maybe more
int x = 'x';
printf("hello, world!\n");
printf("print a char %c\n", x); // print the int x as a char
printf("print a string %s\n", x); // shoot yourself in the foot
```

格式字符串中的“格式说明符”，例如 %c 和 %s，决定是否以及如何使用后续参数。如所示，这可能导致棘手的类型错误。在 C++ 中，最好避免使用未指定的参数。

## A.9.4 链接规范

C++ 代码常与 C 代码用于同一程序；也就是说，程序的部分用 C++ 编写（并由 C++ 编译器编译），其他部分用 C 编写（并由 C 编译器编译）。为便于此，C++ 提供了链接规范，供程序员声明函数遵循 C 链接约定。C 链接规范可以放在函数声明前面：

```
extern "C" void callable_from_C(int);
```

或者它可以应用于块中的所有声明：

```
extern "C" {
    void callable_from_C(int);
    int and_this_one_also(double, int*);
    /* ... */
}
```

有关使用详情，请参见 §27.2.3。

C 不提供函数重载，因此您最多只能将 C 链接规范应用于 C++ 重载函数的一个版本。

## A.10 用户定义的类型

程序员定义新（用户定义）类型有两种方式：作为类（class、struct 或 union；参见 §A.12）和作为枚举（enum；参见 §A.11）。

### A.10.1 运算符重载

程序员可以定义大多数运算符的含义，以接受一个或多个用户定义类型的操作数。无法更改内置类型的运算符标准含义或引入新运算符。用户定义运算符（“重载运算符”）的名称是由关键字 `operator` 前缀加上运算符组成：例如，定义 `+` 的函数名称为 `operator +`：

```
Matrix operator+(const Matrix&, const Matrix&);
```

示例请参见 `std::ostream`（第 10–11 章）、`std::vector`（第 17–19 章，§B.4）、`std::complex`（§B.9.3）和 `Matrix`（第 24 章）。

除以下运算符外，所有运算符都可以由用户定义：

- ?: . .* :: sizeof typeid alignas noexcept

定义以下运算符的函数必须是类的成员：

- = [] () ->

所有其他运算符可以定义为成员函数或独立函数。

请注意，每个用户定义类型默认都定义了 `=`（赋值和初始化）、`&`（取地址）和 `,`（逗号）。

使用运算符重载时应谨慎并遵循惯例。

## A.11 枚举

一个 `enumeration` 定义了一组命名值（`enumerators`）的类型：

```
enum Color { green, yellow, red };        // "plain" enumeration
enum class Traffic_light { yellow, red, green }; // scoped enumeration
```

enum class 的枚举值位于枚举的作用域中，而 "plain" enum 的枚举值则导出到枚举的作用域。例如：

```
Color col = red;          // Ok
Traffic_light tl = red;   // error: cannot convert integer value
                            //   i.e., Color:red to Traffic_light
```

默认情况下，第一个枚举值的值为 0，因此 Color::green=0，值依次递增，因此 Color 的 yellow=1 和 red=2。也可以显式定义枚举值的值：

```
enum Day { Monday=1, Tuesday, Wednesday };
```

在这里，我们得到 Monday=1、Tuesday=2 和 Wednesday=3。

“plain” enum 的枚举值和枚举值会隐式转换为整数，但整数不会隐式转换为枚举类型：

```
int x = green;        // OK: implicit Color-to-int conversion
Color c = green;      // Ok
c = 2;                // error: no implicit int-to-Color conversion
c = Color(2);         // OK: (unchecked) explicit conversion
int y = c;            // OK: implicit Color-to-int conversion
```

enum class 的枚举值和枚举值不会转换为整数，且整数不会隐式转换为枚举类型：

```
int x = Traffic_light::green; // error: no implicit Traffic_light-to-int conversion
Traffic_light c = green;      // error: no implicit int-to-Traffic_light conversion
```

有关枚举用途的讨论，请参见 §9.5。

## A.12 类

类是一种类型，用户为其定义对象的表示形式以及允许对这些对象执行的操作：

```
class X {
public:
    // user interface
private:
    // implementation
};
```

在类声明中定义的变量、函数或类称为类的成员。有关类的技术细节，请参见第 9 章。

### A.12.1 成员访问

公共成员可以被用户访问；私有成员只能由类的自身成员访问：

```
class Date {
public:
// ...
int next_day();
private:
int y, m, d;
};
void Date::next_day() { return d+1; } // OK
void f(Date d)
{
int nd = d.d+1; // error: Date::d is private
// ...
}
```

结构体是一种类，其成员默认为公共：

```
struct S {
// members (public unless explicitly declared private)
};
```

有关成员访问的更多详情（包括对 protected 的讨论），请参见 §14.3.4。对象的成员可以通过变量访问，或使用 .（点）运算符引用，或通过指针使用 ->（箭头）运算符：

```
struct Date {
int d, m, y;
int day() const { return d; } // defined in-class
int month() const; // just declared; defined elsewhere
int year() const; // just declared; defined elsewhere
};
```

```
Date x;
x.d = 15; // access through variable
int y = x.day(); // call through variable
Date* p = &x;
p->m = 7; // access through pointer
int z = p->month(); // call through pointer
```

类的成员可以使用 ::（作用域解析）运算符引用：

```
int Date::year() const { return y; } // out-of-class definition
```

在成员函数内，可以通过非限定名称引用其他成员：

```
struct Date {
    int d, m, y;
    int day() const { return d; }
    // ...
};
```

此类非限定名称引用的是调用成员函数的对象的成员：

```
void f(Date d1, Date d2)
{
    d1.day();     // will access d1.d
    d2.day();     // will access d2.d
    // ...
}
```

### A.12.1.1 this 指针

如果在引用调用成员函数的对象时希望明确指明，可以使用预定义指针 this：

```
struct Date {
    int d, m, y;
    int month() const { return this->m; }
    // ...
};
```

声明为 const 的成员函数（const 成员函数）不能修改其调用对象的成员值：

```
struct Date {
    int d, m, y;
    int month() const { ++m; } // error: month() is const
    // ...
};
```

有关 const 成员函数的更多信息，请参见 §9.7.4。

