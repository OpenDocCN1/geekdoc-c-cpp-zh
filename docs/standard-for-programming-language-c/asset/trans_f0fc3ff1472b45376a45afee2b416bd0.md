

```
void f(int, int);           // a parameter with a default argument
void f(int, int = 7);
void h();
f(3);                  // OK, calls f(3, 7)
void f(int = 1, int);       // error: does not use default from surrounding scope
}
void m() {
    void f(int, int);       // has no defaults
    f(4);                   // error: wrong number of arguments
    void f(int, int = 5);   // OK
    f(4);                   // OK, calls f(4, 5);
    void f(int, int = 5);   // error: cannot redefine, even to same value
}
void n() {
    f(6);                   // OK, calls f(6, 7)
}
```

— 示例结束] 对于在不同翻译单元中定义的给定内联函数，在翻译单元末尾累积的默认参数集应当相同；参见 3.2。如果友元声明指定了默认参数表达式，则该声明应当是定义，并且应当是翻译单元中该函数或函数模板的唯一声明。

- 5 默认参数具有与使用复制初始化语义（8.6）的参数类型变量声明中的初始化器相同的语义约束。默认参数中的名称在默认参数出现的位置绑定，并且语义约束在该位置进行检查。函数模板和类模板成员函数中默认参数的名称查找和语义约束检查按 14.7.1 中所述执行。[示例：在以下代码中，g 将以 f(2) 的值被调用：

```
int a = 1;
int f(int);
int g(int x = f(a));        // default argument: f(::a)

void h() {
    a = 2;
    {
    int a = 3;
    int g();                // g(f(::a))
    }
}
```

— 示例结束] [注：在成员函数声明中，默认参数中的名称按 3.4.1 所述进行查找。默认参数中的名称按第 11 章所述进行访问检查。—— 注结束]

- 6 除类模板的成员函数外，出现在类定义之外的成员函数定义中的默认参数将添加到类定义中成员函数声明提供的默认参数集中；如果以这种方式声明默认构造函数（12.1）、拷贝或移动构造函数，或拷贝或移动赋值运算符（12.8），则程序格式错误。类模板成员函数的默认参数应当在类模板内成员函数的初始声明中指定。[示例：

```
class C {
    void f(int i = 3);
    void g(int i, int j = 99);
};
```

```
void C::f(int i = 3) {} // error: default argument already specified in class scope
void C::g(int i = 88, int f) {} // in this translation unit, C::g can be called with no argument
— end example]
```

- 7 局部变量不得作为默认参数中潜在求值的表达式出现。[ 示例：

```
void f() {
  int i;
  extern void g(int x = i); // error
  extern void h(int x = sizeof(i)); // OK
  ...
}
— end example]
```

- 8 [注：关键字 this 不得出现在成员函数的默认参数中；参见 5.1.2。[ 示例：

```
class A {
  void f(A* p = this) { } // error
};
— end example] — end note]
```

- 9 每次函数调用中对应参数未提供实参时，默认参数都会被求值。参数不得作为默认参数中潜在求值的表达式出现。在默认参数之前声明的函数参数处于作用域中，并可以隐藏命名空间和类成员名称。[ 示例：

```
int a;
int f(int a, int b = a); // error: parameter a used as default argument
typedef int I;
int g(float I, int b = I(2)); // error: parameter I found
int h(int a, int b = sizeof(a)); // OK, unevaluated operand
— end example]
```

非静态成员不得出现在默认参数中，除非它作为类成员访问表达式（5.2.5）的 id-expression 出现，或者用于形成指向成员的指针（5.3.1）。[ 示例：以下示例中 X::mem1() 的声明格式错误，因为未为用作初始化器的非静态成员 X::a 提供对象。

```
int b;
class X {
  int a;
  int mem1(int i = a); // error: non-static member a used as default argument
  int mem2(int i = b); // OK, use X::b
  static int b;
};
```

然而，X::mem2() 的声明是有意义的，因为访问静态成员 X::b 不需要对象。类、对象和成员在第 9 章中描述。—— 示例结束] 默认参数不是函数类型的一部分。[ 示例：

```
int f(int = 0);
void h() {
  int j = f();
  int k = f(); // OK, means f(0)
}
```

```
int (*p1)(int) = &f;
int (*p2)() = &f; // error: type mismatch
```

— 示例结束] 当通过 using-声明（7.3.3）引入函数声明时，与该声明关联的任何默认参数信息也会被知晓。如果此后在命名空间中重新声明该函数并带有额外的默认参数，则在 using-声明处于作用域的任何重新声明之后的位置，这些额外参数也会被知晓。

- 10 虚函数调用（10.3）使用由表示对象的指针或引用的静态类型确定的虚函数声明中的默认参数。派生类中的覆盖函数不会从它覆盖的函数获取默认参数。[示例：

```
struct A {
  virtual void f(int a = 7);
};
struct B : public A {
  void f(int a);
};
void m() {
  B* pb = new B;
  A* pa = pb;
  pa->f();      // OK, calls pa->B::f(7)
  pb->f();      // error: wrong number of arguments for B::f()
}
```

— 示例结束]

## 8.4 函数定义

### 8.4.1 一般情况

- 1 函数定义具有如下形式

```
function-definition:
  attribute-specifier-seq_opt decl-specifier-seq_opt declarator virt-specifier-seq_opt function-body
function-body:
  ctor-initializer_opt compound-statement
  function-try-block
  = default ;
  = delete ;
```

对函数定义中的 attribute-specifier-seq 的任何非正式引用均涉及函数体。函数定义中的可选 attribute-specifier-seq 涉及函数。virt-specifier-seq 只能在它是成员声明（9.2）时才能成为函数定义的一部分。

- 2 在函数定义中，void declarator ; 或 declarator ; 必须是 8.3.5 中所述的格式正确的函数声明。函数只能在命名空间或类作用域中定义。

- 3 [示例：完整函数定义的简单示例是

```
int max(int a, int b, int c) {
  int m = (a > b) ? a : b;
  return (m > c) ? m : c;
}
```

这里 int 是 decl-specifier-seq：max(int a, int b, int c) 是 declarator；{ /* ... */ } 是函数体。—— 示例结束]

- 4 ctor-initializer 仅用于构造函数；参见 12.1 和 12.6。

- 5 [注：cv-限定符序列影响成员函数体中 this 的类型；参见 8.3.2。—— 注结束]

- 6 [注：未使用的参数无需命名。例如，

```
void print(int a, int) {
std::printf("a = %d\n", a);
}
```

—— 注结束]

- 7 在函数体中，函数局部预定义变量表示一个隐式定义的（参见 3.3.3）静态存储持续时间的块作用域对象。

- 8 函数局部预定义变量 __func__ 定义得好像提供了如下形式的定义

```
static const char __func__[] = "function-name";
```

已提供，其中 function-name 是实现定义的字符串。未指定这样的变量是否具有与程序中任何其他对象不同的地址。103) [ 示例：
struct S {
    S() : s(__func__) {} // OK
    const char* s;
};
void f(const char* s = __func__); // error: __func__ is undeclared
— end example]

### 8.4.2 显式默认函数 [dcl.fct.def.default]

- 1 形式如下的函数定义：
attribute-specifier-seq_opt decl-specifier-seq_opt declarator virt-specifier-seq_opt = default ;

称为显式默认定义。显式默认的函数应当

- (1.1) — 是特殊成员函数，
- (1.2) — 具有与隐式声明时相同的已声明函数类型（除了可能不同的 ref-限定符以及在拷贝构造函数或拷贝赋值运算符的情况下，参数类型可以是“非 const T 的引用”，其中 T 是成员函数所在类的名称），并且
- (1.3) — 不得有默认参数。

- 2 未定义为删除的显式默认函数只有在隐式声明时会是 constexpr 时，才可以被声明为 constexpr。如果函数在其首次声明时被显式默认，则如果隐式声明会是 constexpr，它会被隐式视为 constexpr。

- 3 如果显式默认的函数声明带有与隐式声明（15.4）不产生相同异常规范的 noexcept-说明符，则

- (3.1) — 如果函数在其首次声明时被显式默认，则它被定义为删除；
- (3.2) — 否则，程序格式错误。

- 4 [ 示例：
struct S {
    constexpr S() = default; // ill-formed: implicit S() is not constexpr
    S(int a = 0) = default; // ill-formed: default argument
    void operator=(const S&) = default; // ill-formed: non-matching return type
    ~S() noexcept(false) = default; // deleted: exception specification does not match
    private:
    int i;
    S(S&); // OK: private copy constructor
};
]

103) 实现被允许提供名称保留给实现的其他预定义变量（2.10）。如果预定义变量未被 odr-使用（3.2），则其字符串值不必出现在程序映像中。

