
typedef 名称。它的语义与由 `typedef` 说明符引入时相同。特别是，它不定义新类型，且不得出现在 `type-id` 中。[ 示例：

```
using handler_t = void (*)(int);
extern handler_t ignore;
extern void (*ignore)(int); // redeclare ignore
using cell = pair<void*, cell*>; // ill-formed
- 示例结束 ]
```

3 在给定的非类作用域中，`typedef` 说明符可用于重新定义该作用域中声明的任何类型的名称，以使其指向其已引用的类型。[ 示例：

```
typedef struct s { /* ... */ } s;
typedef int I;
typedef I I;
typedef I I;
- 示例结束 ]
```

4 在给定的类作用域中，`typedef` 说明符可用于重新定义该作用域中声明的任何非 `typedef-name` 的 `class-name`，以使其指向其已引用的类型。[ 示例：

```
struct S {
  typedef struct A { } A; // OK
  typedef struct B B; // OK
  typedef A A; // error
};
- 示例结束 ]
```

5 如果在给定作用域中使用 `typedef` 说明符重新定义一个可通过 `elaborated-type-specifier` 引用的实体，则该实体仍可通过 `elaborated-type-specifier` 引用，或分别在枚举或类定义中作为枚举名或类名引用。[ 示例：

```
struct S;
typedef struct S S;
int main() {
  struct S* p; // OK
}
struct S { }; // OK
- 示例结束 ]
```

6 在给定作用域中，不得使用 `typedef` 说明符重新定义该作用域中声明的任何类型的名称，以使其指向不同的类型。[ 示例：

```
class complex { /* ... */ };
typedef int complex; // error: redefinition
- 示例结束 ]
```

7 同样，在给定作用域中，不得声明与该作用域中已声明的、且指向该类或枚举本身以外类型的 `typedef-name` 同名的类或枚举。[ 示例：

```
typedef int complex;
class complex { /* ... */ }; // error: redefinition
```

### 7.1.3

8 [ 注：为类类型（或其 cv 限定版本）命名的 typedef 名称也是 类名称（9.1）。如果 typedef 名称用于标识 `elaborated-type-specifier`（7.1.6.3）、类定义（第 9 章）、构造函数声明（12.1）或析构函数声明（12.4）的主体，则程序是格式错误的。— 结束注 ] [ 示例：

```
struct S {
S();
~S();
};

typedef struct S T;

S a = T(0); // OK
struct T * p; // error
```

9 如果 typedef 声明定义了一个未命名的类（或枚举），则该声明中声明的第一个 typedef 名称（用于表示该类类型或枚举类型）仅用于链接目的（3.5）来表示该类类型（或枚举类型）。[ 示例：

```
typedef struct { } *ps, S; // S is the class name for linkage purposes
```

### 7.1.4 friend 说明符

1 friend 用于指定对类成员的访问；参见 11.3。

### 7.1.5 constexpr 说明符

1 constexpr 说明符仅应用于变量的定义、函数或函数模板的声明，或字面量类型的静态数据成员的声明（3.9）。如果函数或函数模板的任何声明具有 constexpr 说明符，则其所有声明都应包含 constexpr 说明符。[ 注：显式特例化可以在 constexpr 说明符方面与模板声明不同。— 结束注 ] [ 注：函数参数不能声明为 constexpr。— 结束注 ] [ 示例：

```
constexpr int square(int x); // OK: declaration
constexpr int bufsiz = 1024; // OK: definition
constexpr struct pixel { // error: pixel is a type
int x;
int y;
};
constexpr pixel(int); // OK: declaration
};
constexpr pixel::pixel(int a) // OK: definition
: x(square(a)), y(square(a))
{}
constexpr pixel small(2); // error: square not defined, so small(2)
// not constant (5.19) so constexpr not satisfied

constexpr int square(int x) { // OK: definition
return x * x;
}
constexpr pixel large(4); // OK: square defined
int next(constexpr int x) { // error: not for parameters
    return x * 1;
}
extern constexpr int nemsz; // error: not a definition
- 示例结束 ]
```

2 在非构造函数的函数声明中使用的 constexpr 说明符将该函数声明为 constexpr 函数。同样，在构造函数声明中使用的 constexpr 说明符将该构造函数声明为 constexpr 构造函数。constexpr 函数和 constexpr 构造函数隐式为 inline（7.1.2）。

3 constexpr 函数的定义应满足以下约束：

- 它不得是虚函数（10.3）；
- 其返回类型应为字面量类型；
- 其每个参数类型应为字面量类型；
- 其函数体应为 = delete、= default，或仅包含以下内容的复合语句：
  - 空语句，
  - static_assert 声明
  - 不定义类或枚举的 typedef 声明和别名声明，
  - using 声明，
  - using 指令，
  - 以及恰好一个 return 语句；
- 用于初始化返回值的每个构造函数调用和隐式转换（6.6.3, 8.5）应为常量表达式（5.19）中允许的那些。

[ 示例：

```
constexpr int square(int x)
{ return x * x; } // OK
constexpr long long max()
{ return 2147483647; } // OK
constexpr int abs(int x)
{ return x < 0 ? -x : x; } // OK
constexpr void f(int x) // error: return type is void
{ /* ... */ }
constexpr int prev(int x)
{ return --x; } // error: use of decrement
constexpr int g(int x, int n) { // error: body not just "return expr"
    int r = 1;
    while (--n > 0) r *= x;
    return r;
}
```

- 示例结束 ]

4 在 constexpr 构造函数的定义中，每个参数类型应为字面量类型。此外，其函数体应为 = delete 或 = default，或应满足以下约束：

- 类不得有任何虚基类；
- 其函数体不得是函数 try 块；
- 其函数体的复合语句应仅包含：
  - 空语句，
  - static_assert 声明
  - 不定义类或枚举的 typedef 声明和别名声明，
  - using 声明，
  - using 指令；
- 每个非静态数据成员和基类子对象应被初始化（12.6.2）；
- 参与初始化非静态数据成员和基类子对象的每个构造函数应为 constexpr 构造函数；
- 作为非静态数据成员（未由 成员初始化器 ID 命名）的花括号或等号初始化器中直接或间接出现的每个初始化子句的赋值表达式应为常量表达式；以及
- 用于将构造函数参数转换为对应参数类型以及将完全使用的构造函数参数转换为对应成员类型的每个隐式转换应为常量表达式中允许的那些。

[ 示例：
struct Length {
explicit constexpr Length(int i = 0) : val(i) { }
private:
int val;
};
- 示例结束 ]

constexpr 函数或 constexpr 构造函数调用的函数调用替换，是指将每个参数隐式转换为对应的参数类型（仿佛通过复制初始化），将该转换后的表达式替换为函数体中对应参数的每次使用，并且对于 constexpr 函数，将生成的返回表达式或花括号初始化列表隐式转换为函数的返回类型（仿佛通过复制初始化）。这种替换不会改变含义。

[ 示例：
constexpr int f(void *) { return 0; }
constexpr int f(...) { return 1; }
constexpr int g1() { return f(0); } // calls f(void *)
constexpr int g2(int n) { return f(n); } // calls f(...) even for n == 0
constexpr int g3(int n) { return f(n0); } // calls f(...)
namespace N {
constexpr int c = 5;
constexpr int h() { return c; }
}
constexpr int c = 0;
constexpr int g4() { return N::h(); } // value is 5, c is not looked up again after the substitution
- 示例结束 ]

91) 如果相应的复制初始化需要，则生成的转换值将包括左值到右值转换（4.1）。
