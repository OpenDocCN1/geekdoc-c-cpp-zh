

```cpp
void f() {
  [x]()->int {
    return operator()(this->x + y); // equivalent to S1::operator()(this->x + (*this).y)
    // this has type S1*
  };
};
};
```

— end example ] 此外，变量 `__func__` 在 lambda-expression 的 compound-statement 开始处被隐式定义，语义如 8.4.1 所述。

9 如果 lambda-capture 包含的 capture-default 为 `&`，则该 lambda-capture 的 simple-capture 中不得有任何标识符前面带有 `&`。如果 lambda-capture 包含的 capture-default 为 `=`，则该 lambda-capture 的每个 simple-capture 必须为 `& identifier` 或 `* this` 的形式。[Note: 形式 `[&,this]` 是多余的，但为与 ISO C++ 2014 兼容而被接受。— end note] 忽略 init-capture 的初始化器中的出现，标识符或 `this` 在 lambda-capture 中不得出现多次。[Example:

```cpp
struct S2 { void f(int i) { };
void S2::f(int i) {
  [&, i] { // OK
  [&, i] {}; // error: i preceded by & when & is the default
  [=, *this] {}; // OK
  [=, this] {}; // error: this when = is the default
  [i, i] {}; // error: i repeated
  [this, this] {}; // error: this appears twice
}
```

— end example ]

10 如果 lambda-expression 的最小封闭作用域 (3.3.3) 是块作用域 (3.3.3)，则该 lambda-expression 是局部 lambda expression；任何其他 lambda-expression 不得在其 lambda-introducer 中具有 capture-default 或 simple-capture。局部 lambda expression 的可达作用域是包括最内层封闭函数及其参数在内的一组封闭作用域。[Note: 该可达作用域包括任何中间的 lambda-expression。— end note]

11 simple-capture 中的标识符使用常规的非限定名查找规则 (3.4.1) 进行查找；每次此类查找都应找到一个实体。由 simple-capture 指定的实体被认为是显式捕获的，并且应为 `*this`（当 simple-capture 为 `"this"` 或 `"* this"` 时）或在局部 lambda expression 的可达作用域中声明的具有自动存储期的变量。

12 init-capture 的行为就好像它声明并显式捕获了形式为 `"auto init-capture ;"` 的变量，其声明区域是 lambda-expression 的 compound-statement，但以下情况除外：

- (12.1) — 如果捕获是按拷贝（见下文），则为捕获声明的非静态数据成员和该变量被视为引用同一对象的两种不同方式，该对象的生命周期为非静态数据成员的生命周期，并且不执行额外的拷贝和销毁，以及

- (12.2) — 如果捕获是按引用，则该变量的生命周期在闭包对象的生命周期结束时结束。

[Note: 这使得像 `"x = std::move(x)"` 这样的 init-capture 成为可能；第二个 `"x"` 必须绑定到周围上下文中的声明。— end note ] [Example:

```cpp
int x = 4;
auto y = [&r = x, x = x+1]()->int {
  r += 2;
  return x+2;
}(); // Updates :x to 6, and initializes y to 7.
```

— end example ]

13 具有关联 capture-default 但不显式捕获 `*this*` 或具有自动存储期的变量（这排除了任何已被发现指向 init-capture 的关联非静态数据成员的 `*id-expression*`）的 lambda-expression，如果 compound-statement：

- (13.1) — odr-uses (3.2) 该实体（在变量的情况中），
- (13.2) — odr-uses (3.2) `*this*`（在由 `*this*` 指定的对象的情况中），或
- (13.3) — 在潜在求值表达式 (3.2) 中命名该实体，而封闭的完整表达式依赖于在 *lambda-expression* 的可达作用域内声明的泛型 lambda 参数，

则被认为隐式捕获该实体（即 `*this*` 或变量）。

[Example:
void f(int, const int (&)[2] = {}) { } // #1
void f(const int&, const int (&)[1]) { } // #2
void test() {
    const int x = 17;
    auto g = [](auto a) { // OK: calls #1, does not capture x
        f(x);
    };
    auto g2 = [=](auto a) {
        int selector[sizeof(a) == 1 ? 1 : 2]{};
        f(x, selector); // OK: is a dependent expression, so captures x
    };
}
```

— end example] 所有此类隐式捕获的实体都应在 lambda-expression 的可达作用域内声明。[Note: 嵌套 lambda-expression 对实体的隐式捕获可能导致包含 lambda-expression 对其的隐式捕获（见下文）。对 `*this*` 的隐式 odr-use 可能导致隐式捕获。— end note]

14 如果实体被显式或隐式捕获，则认为该实体被捕获。被 *lambda-expression* 捕获的实体在包含 *lambda-expression* 的作用域中被 odr-used (3.2)。如果 `*this*` 被局部 lambda expression 捕获，则其最近的封闭函数应为非静态成员函数。如果 *lambda-expression* 或泛型 lambda 的函数调用运算符模板的实例化 odr-uses (3.2) 来自其可达作用域的 `*this*` 或具有自动存储期的变量，则该实体应被 *lambda-expression* 捕获。如果 *lambda-expression* 捕获了一个实体，而该实体未在紧邻的封闭 lambda expression 或函数中定义或捕获，则程序格式错误。[Example:

```cpp
void f1(int i) {
    int const N = 20;
    auto m1 = [=]{
        int const M = 30;
        auto m2 = [i]{
            int x[M][N]; // OK: N and M are not odr-used
            x[0][0] = i; // OK: i is explicitly captured by m2 and implicitly captured by m1
        };
    };
}
struct s1 {
    int f;
    void work(int n) {
        int m = *n;
        int j = 40;
        auto m3 = [this,m] { // error: j not captured by m3
            auto m4 = [&,j] { // error: n implicitly captured by m4 but not captured by m3
                int x = n;
                x += m;        // OK: m implicitly captured by m4 and explicitly captured by m3
                x += i;        // error: i is outside of the reaching scope
                x += f;        // OK: this captured implicitly by m4 and explicitly by m3
            };
        };
    };
};
```

```cpp
struct s2 {
  double ohseven = .007;
  auto f() {
    return [this] {
      return [*this] {
        return ohseven;   // OK
      }();
    };
  }
  auto g() {
    return [] {
      return [*this] {};  // error: *this not captured by outer lambda-expression
    };
  }
};
```

— end example]
15 [ 出现在默认参数中的 lambda-expression 不得隐式或显式捕获任何实体。

[ Example:
void f2() {
  int i = 1;
  void g1(int = ([]{ return i; })());        // ill-formed
  void g2(int = ([]{ return 0; })());        // ill-formed
  void g3(int = ([]{ return i; })());        // ill-formed
  void g4(int = ([]{ return 0; })());        // OK
  void g5(int = ([]{ return sizeof i; })()); // OK
}
— end example]

16 — 如果满足以下条件，则实体按拷贝捕获：

- (16.1) — 它被隐式捕获，capture-default 为 `=`，且被捕获的实体不是 `*this`，或
- (16.2) — 它被显式捕获，且捕获的形式不是 `this`、`& identifier` 或 `& identifier initializer`。

对于每个按拷贝捕获的实体，在闭包类型中声明一个未命名的非静态数据成员。这些成员的声明顺序未指定。此类数据成员的类型是：如果实体是对对象的引用，则为引用类型；如果实体是对函数的引用，则为引用函数类型的左值引用；否则为相应被捕获实体的类型。匿名联合体的成员不得按拷贝捕获。

17 lambda-expression 的 compound-statement 中每个对按拷贝捕获的实体进行 odr-use (3.2) 的 id-expression 都将被转换为对闭包类型中相应未命名数据成员的访问。[ Note: 不是 odr-use 的 id-expression 指的是原始实体，而绝不是闭包类型的成员。此外，此类 id-expression 不会导致实体的隐式捕获。— end note ] 如果 `*this` 按拷贝捕获，则对 this 的每个 odr-use 都将被转换为指向相应

