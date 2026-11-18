

5 [Example:

```
int f(double);
int f(int);
int (*pfd)(double) = &f; // selects f(double)
int (*pf1)(int) = &f; // selects f(int)
int (*pf2)(...) = &f; // error: type mismatch
int (&rf1)(int) = f; // selects f(int)
int (&rf2)(double) = f; // selects f(double)
void g() {
  int (&r)(int) = f; // cast expression as selector
}
```

pf 的初始化格式不正确，因为没有声明类型为 int(...) 的 f()，而不是因为存在歧义。另一个示例，

```
struct X {
  int f(int);
  static int f(long);
};
```

```
int (X::*p1)(int) = &X::f; // OK
int (*p2)(int) = &X::f; // error: mismatch
int (*p3)(long) = &X::f; // OK
int (X::*p5)(long) = &X::f; // error: mismatch
int (X::*p6)(int) = &(X::f); // error: wrong syntax for
// pointer to member
int (*p6)(long) = &(X::f); // OK
```

— end example]

6 [Note: 如果 f() 和 g() 都是重载函数，则必须考虑可能性的笛卡尔积来解析 f(&g)，或等效表达式 f(g)。— end note]

7 [Note: 即使 B 是 D 的公有基类，我们也有

```
D* f();
B* (*p1)() = &f; // error
void g(D*);
void (*p2)(B*) = &g; // error
```

— end note]

## 16.5 重载运算符 [over.oper]

1 函数声明若其名称是以下某个运算符函数 ID，则声明一个运算符函数。函数模板声明若其名称是以下某个运算符函数 ID，则声明一个运算符函数模板。运算符函数模板的特例化也是运算符函数。运算符函数被认为实现其运算符函数 ID 中命名的运算符。

```
operator-function-id:
  operator-operator

operator: one of
new delete new[] delete[]
+ - * / % ~ & |
! = < > << >> == != <= >=
-= %= ^= |= &= <<= >>= && || ++ -- , ->* ->
( ) []
```

[Note: 最后两个运算符是函数调用（8.2.2）和下标运算（8.2.1）。运算符 `new[]`、`delete[]`、`()` 和 `[]` 由多个标记组成。— end note]

2 一元和二元形式的 + - * / 均可重载。

3 以下运算符不可重载：
. .* :: ?:
也不可重载预处理符号 # 和 ##（第 19 章）。

4 运算符函数通常不会被直接调用；相反，它们被调用以求值其所实现的运算符（16.5.1 – 16.5.7）。不过，可以使用 `operator-function-id` 作为函数名在函数调用语法（8.2.2）中显式调用它们。[Example:
`complex z = a.operator+(b); // complex z = a+b;`
`void* p = operator new(sizeof(int)*n);`
— end example]

5 分配和释放函数，`operator new`、`operator new[]`、`operator delete` 和 `operator delete[]`，在 6.7.4 中有完整描述。除非在 6.7.4 中明确说明，否则本小节其余部分中的属性和限制不适用于它们。

6 运算符函数应当是非静态成员函数，或者是至少具有一个参数（其类型为类、类的引用、枚举或枚举的引用）的非成员函数。不可能更改运算符的优先级、结合性或操作数数量。针对每种类型预定义的运算符 `=`、(一元) `&`、`&&` 和 `,`（逗号）的含义，可以通过定义实现这些运算符的运算符函数，为特定类和枚举类型更改其含义。运算符函数的继承方式与其他基类函数相同。

7 针对基本类型应用的某些预定义运算符之间的恒等式（例如，`++a ≡ a+=1`）不一定对运算符函数成立。某些预定义运算符，例如 `+=`，在应用于基本类型时要求操作数为左值；运算符函数不要求此条件。

8 运算符函数不能有默认实参（11.3.6），除非下文明确说明。运算符函数的参数数量不能多于或少于相应运算符所需的数量，如本小节其余部分所述。

9 在 16.5.3 至 16.5.7 小节中未明确提及的运算符，作为普通的一元和二元运算符，遵循 16.5.1 或 16.5.2 的规则。

### 16.5.1 一元运算符 [over.unary]

1 前置一元运算符应当由无参数的非静态成员函数（12.2.1）或具有一个参数的非成员函数实现。因此，对于任何前置一元运算符 `@`，`@x` 可以解释为 `x.operator@()` 或 `operator@(x)`。如果两种形式的运算符函数都已声明，则 16.3.1.2 中的规则确定使用哪种（如果有）解释。有关后置一元运算符 `++` 和 `--` 的说明，请参见 16.5.7。

2 相同运算符的一元形式和二元形式被视为具有相同的名称。[Note: 因此，一元运算符可以隐藏封闭作用域中的二元运算符，反之亦然。— end note]

### 16.5.2 二元运算符 [over.binary]

1 二元运算符应当由具有一个参数的非静态成员函数（12.2.1）或具有两个参数的非成员函数实现。因此，对于任何二元运算符 `@`，`x@y` 可以解释为 `x.operator@(y)` 或 `operator@(x,y)`。如果两种形式的运算符函数都已声明，

则 16.3.1.2 中的规则确定使用哪种（如果有）解释。

### 16.5.3 赋值 [over.ass]

1 赋值运算符应当由恰好具有一个参数的非静态成员函数实现。因为如果用户未声明，则会为类隐式声明复制赋值运算符 operator=（15.8），所以基类赋值运算符总是被派生类的复制赋值运算符隐藏。

2 任何赋值运算符，甚至复制和移动赋值运算符，都可以是虚函数。[ Note: 对于带有基类 B 的派生类 D，如果为 B 声明了虚复制/移动赋值，则 D 中的复制/移动赋值运算符不会覆盖 B 的虚复制/移动赋值运算符。[ Example:

```
```cpp
struct B {
  virtual int operator= (int);
  virtual B& operator= (const B&);
};
struct D : B {
  virtual int operator= (int);
  virtual D& operator= (const B&);
};

D dobj1;
D dobj2;
B* bptr = &dobj1;
void f() {
  bptr->operator=(99);      // calls D::operator=(int)
  *bptr = 99;               // ditto
  bptr->operator=(dobj2);   // calls D::operator=(const B&)
  *bptr = dobj2;            // ditto
  dobj1 = dobj2;            // calls implicitly-declared D::operator=(const D&)
}
```
— end example ] — end note ]

### 16.5.4 函数调用 [over.call]

1 operator() 应当是具有任意数量参数的非静态成员函数。它可以有默认实参。它实现函数调用语法 postfix-expression ( expression-list_opt )

其中 postfix-expression 求值为类对象，而可能为空的 expression-list 与类的 operator() 成员函数的参数列表匹配。因此，对于类型为 T 的类对象 x，调用 x(arg1, ...) 会被解释为 x.operator()(arg1, ...)，前提是 T::operator()(T1, T2, T3) 存在，并且该运算符被重载解析机制（16.3.3）选为最佳匹配函数。

### 16.5.5 下标运算 [over.sub]

1 operator[] 应当是恰好具有一个参数的非静态成员函数。它实现下标语法 postfix-expression [ expr-or-braced-init-list ]

因此，对于类型为 T 的类对象 x，下标表达式 x[y] 会被解释为 x.operator[](y)，前提是 T::operator[](T1) 存在，并且该运算符被重载解析机制（16.3.3）选为最佳匹配函数。[ Example:

```
```cpp
struct X {
  Z operator[] (std::initializer_list<int>);
};
x[{1,2,3}] = 7;   // OK: meaning x.operator[]({1,2,3})
int a[10];
a[{1,2,3}] = 7;   // error: built-in subscript operator
```
— end example]

### 16.5.6 类成员访问 [over.ref]

1 operator-> 应当是不带参数的非静态成员函数。它实现使用 -> 的类成员访问语法。

```
postfix-expression -> template_opt id-expression
postfix-expression -> pseudo-destructor-name
```

如果类型为 T 的类对象 x 中存在 T::operator->()，并且该运算符被重载解析机制（16.3）选为最佳匹配函数，则表达式 x->m 会被解释为 (x.operator->())->m。

### 16.5.7 自增和自减 [over.inc]

1 用户定义的名为 operator++ 的函数实现前置和后置 ++ 运算符。如果该函数是不带参数的非静态成员函数，或具有一个参数的非成员函数，则它为该类型的对象定义前置自增运算符 ++。如果该函数是具有一个参数（该参数应为 int 类型）的非静态成员函数，或具有两个参数（第二个参数应为 int 类型）的非成员函数，则它为该类型的对象定义后置自增运算符 ++。当作为使用 ++ 运算符的结果调用后置自增时，int 实参的值将为零。[134]

[Example:
```
struct X {
    X& operator++();     // prefix ++a
    X  operator++(int);   // postfix a++
};

struct Y { };
Y& operator++(Y&);       // prefix ++b
Y  operator++(Y&, int);  // postfix b++

void f(X a, Y b) {
    ++a;                 // a.operator++();
    a++;                 // a.operator++(0);
    ++b;                 // operator++(b);
    b++;                 // operator++(b, 0);

    a.operator++();      // explicit call: like ++a;
    a.operator++(0);     // explicit call: like a++;
    operator++(b);       // explicit call: like ++b;
    operator++(b, 0);    // explicit call: like b++;
}
```
— end example]

2 前置和后置自减运算符 -- 的处理方式类似。

134 显式调用 operator++，例如在表达式 a.operator++(2) 中，没有特殊属性。传递给 operator++ 的实参是 2。

