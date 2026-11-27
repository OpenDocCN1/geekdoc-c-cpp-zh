
带有前置初始化的对象，用常量表达式初始化，或

- (2.7.2) — 指向字符串字面量 (2.13.5) 的子对象的非易失性 glvalue，或
- (2.7.3) — 指向用 constexpr 定义的非易失性对象，或指向该对象的非可变子对象的非易失性 glvalue，或
- (2.7.4) — 字面类型的非易失性 glvalue，它指向一个非易失性对象，该对象的生命周期在 `e` 的求值过程中开始；
- (2.8) — 应用于指向联合体非活跃成员或其子对象的 glvalue 的左值到右值转换 (4.1)；
- (2.9) — 会更改联合体活跃成员的赋值表达式 (5.18) 或赋值运算符 (12.8) 的调用；
- (2.10) — 引用引用类型的变量或数据成员的标识符表达式，除非该引用具有前置初始化，并且满足以下条件之一
  - (2.10.1) — 它用常量表达式初始化，或
  - (2.10.2) — 其生命周期在 `e` 的求值过程中开始；
- (2.11) — 在 lambda 表达式中，对 `this` 或在该 lambda 表达式外部定义的具有自动存储期的变量的引用，且该引用将构成 odr-use (3.2, 5.1.5)；[示例：

```
void g() {
  const int n = 0;
  [=] {
    constexpr int i = n;        // OK, n is not odr-used and not captured here
    constexpr int j = *&n;      // ill-formed, &n would be an odr-use of n
  };
}
```

— 示例结束 ] [注释：如果 odr-use 发生在闭包类型的函数调用运算符的调用中，则由于 (5.1.5) 将标识符表达式转换为对相应数据成员的访问，它不再指向 `this` 或封闭的自动变量。[示例：

```
auto monad = [] (auto v) { return [=] { return v; }; };
auto bind = [] (auto m) {
  return [=](auto fvm) { return fvm(m()) ; };
};
```

```
// OK to have captures to automatic objects created during constant expression evaluation.
```

```
static_assert(bind(monad(2))(monad)() == monad(2) );
```

```
// end note
```

- (2.12) — 从类型 cv void* 到指向对象类型的指针的转换；
- (2.13) — dynamic_cast (5.2.7)；
- (2.14) — reinterpret_cast (5.2.10)；
- (2.15) — 伪析构函数调用 (5.2.4)；
- (2.16) — 对象的修改 (5.18, 5.2.6, 5.3.2)，除非它应用于指向其生命周期在 `e` 的求值过程中开始的非易失性对象的字面类型的非易失性左值；
- (2.17) — 操作数为多态类类型的 glvalue 的 typeid 表达式 (5.2.8)；
- (2.18) — new 表达式 (5.3.4)；
- (2.19) — delete 表达式 (5.3.5)；
- (2.20) — 结果未指定的关系 (5.9) 或相等 (5.10) 运算符；或
- (2.21) — throw 表达式 (5.17)。

如果 `e` 满足核心常量表达式的约束，但 `e` 的求值将求值出本国际标准第 17 至 30 章规定的具有未定义行为的操作，则 `e` 是否为核心常量表达式未指定。

[示例：
int x;                 // not constant
struct A {
  constexpr A(bool b) : m(b?42:x) { }
  int m;
};
constexpr int v = A(true).m;   // OK: constructor call initializes m with the value 42
constexpr int w = A(false).m;  // error: initializer for m is x, which is non-constant
constexpr int f1(int k) {
  constexpr int x = k;         // error: x is not initialized by a constant expression
  return x;                    // because lifetime of k began outside the initializer of x
}
constexpr int f2(int k) {
  int x = k;                   // OK: not required to be a constant expression
  return x;                    // because x is not constexpr
}
constexpr int incr(int &m) {
  return ++m;
}
constexpr int g(int k) {
  constexpr int x = incr(k);   // error: incr(k) is not a core constant expression
  return x;                    // because lifetime of k began outside the expression incr(k)
}
constexpr int h(int k) {
  int x = incr(k);             // OK: incr(k) is not required to be a core constant expression
  return x;
}
constexpr int y = h(1);        // OK: initializes y with the value 2
                             // h(1) is a core constant expression because
                             // the lifetime of k begins inside h(1)
] — 示例结束]

3 整型常量表达式是整型或未作用域枚举类型的表达式，隐式转换为纯右值，且转换后的表达式是核心常量表达式。[注释：此类表达式可用作位字段长度 (9.2.4)、在底层类型未固定时用作枚举常量初始化器 (7.2)，以及用作对齐方式 (7.6.2)。— 注释结束]

4 类型 T 的转换后常量表达式是隐式转换为类型 T 的表达式，其中转换后的表达式是常量表达式，且隐式转换序列仅包含

- (4.1) — 用户定义的转换，
- (4.2) — 左值到右值转换 (4.1)，
- (4.3) — 数组到指针转换 (4.2)，
- (4.4) — 函数到指针转换 (4.3)，
- (4.5) — 资格转换 (4.5)，
- (4.6) — 整型提升 (4.6)，
- (4.7) — 除收窄转换 (8.6.4) 外的整型转换 (4.8)，
- (4.8) — 来自 `std::nullptr_t` 的空指针转换 (4.11)，
- (4.9) — 来自 `std::nullptr_t` 的空成员指针转换 (4.12)，以及
- (4.10) — 函数指针转换 (4.13)。

且引用绑定（如果有）直接绑定。[注释：此类表达式可用于 `new` 表达式 (5.3.4)、作为 case 表达式 (6.4.2)、在底层类型固定时用作枚举常量初始化器 (7.2)、作为数组边界 (8.3.4)，以及作为非类型模板参数 (14.3)。— 注释结束] 类型 `bool` 的上下文转换后常量表达式是上下文转换为 `bool` (第 4 章) 的表达式，其中转换后的表达式是常量表达式，且转换序列仅包含上述转换。

5 常量表达式是指向常量表达式允许结果的实体的 glvalue 核心常量表达式，或者是值满足以下约束的 prvalue 核心常量表达式：

- (5.1) — 如果值是类类型的对象，则每个非静态引用类型数据成员都指向常量表达式允许结果的实体，
- (5.2) — 如果值是指针类型，则它包含具有静态存储期的对象的地址、该对象末尾之后的地址 (5.7)、函数的地址或空指针值，以及
- (5.3) — 如果值是类或数组类型的对象，则每个子对象都对值满足这些约束。

如果实体是具有静态存储期的对象（该对象既不是临时对象，也不是临时对象但其值满足上述约束），或者它是函数，则该实体是常量表达式的允许结果。

6 [注释：由于本国际标准对浮点运算的精度不施加任何限制，因此在翻译期间求值浮点表达式是否会产生与在程序执行期间求值相同表达式（或对相同值执行相同操作）相同的结果是未指定的。89) [ 示例：
```cpp
bool f() {
char array[1 + int(1 + 0.2 - 0.1 - 0.1)]; // Must be evaluated during translation
int size = 1 + int(1 + 0.2 - 0.1 - 0.1); // May be evaluated at runtime
return sizeof(array) == size;
}
```
`f()` 的值是 `true` 还是 `false` 是未指定的。— 示例结束] — 注释结束]

7 如果字面类类型的表达式用于需要整型常量表达式的上下文中，则该表达式将上下文隐式转换 (第 4 章) 为整型或未作用域枚举类型，并且所选转换函数应为 `constexpr`。[ 示例：
```cpp
struct A {
constexpr A(int i) : val(i) { }
constexpr operator int() const { return val; }
constexpr operator long() const { return 43; }
private:
int val;
}
```

89) 尽管如此，实现被鼓励提供一致的结果，无论求值是在翻译期间和/或在程序执行期间进行的。
