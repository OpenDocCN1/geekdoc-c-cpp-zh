
struct Q {};
struct S : Q {};
struct T : Q {};
struct U : S, T {}; // not a standard-layout class

8 标准布局结构体是使用类关键字 struct 或类关键字 class 定义的标准布局类。标准布局联合体是使用类关键字 union 定义的标准布局类。

9 [注意：标准布局类对于与其他编程语言编写的代码进行通信很有用。它们的布局在 9.2 中指定。—— 结束注意]

10 POD 结构体 109 是一种非联合体类，它既是平凡类也是标准布局类，且没有类型为非 POD 结构体、非 POD 联合体（或此类类型的数组）的非静态数据成员。同样，POD 联合体是一种既是平凡类也是标准布局类的联合体，且没有类型为非 POD 结构体、非 POD 联合体（或此类类型的数组）的非静态数据成员。POD 类是 POD 结构体或 POD 联合体之一的类。

[Example:
```
struct N { // neither trivial nor standard-layout
    int i;
    int j;
    virtual ~N();
};
struct T { // trivial but not standard-layout
    int i;
private:
    int j;
};
struct SL { // standard-layout but not trivial
    int i;
    int j;
    ~SL();
};
struct POD { // both trivial and standard-layout
    int i;
    int j;
};
```
— end example]

11 如果类头名称包含嵌套名称说明符，则类说明符应指向先前直接在嵌套名称说明符所指的类或命名空间中声明的类，或指向该命名空间的内联命名空间集合（7.3.1）中的元素（即，不仅仅是通过继承或 using-声明引入的），并且类说明符应出现在先前声明所在的封闭命名空间中。在这种情况下，定义的类头名称的嵌套名称说明符不得以 decltype-说明符开头。

## 9.1 类名 [class.name]

1 类定义引入一个新类型。[ 示例：

109) 缩写 POD 代表“plain old data”。

```
struct X { int a; };
struct Y { int a; };
X a1;
Y a2;
int a3;
```

声明三个不同类型的三个变量。这意味着

```
a1 = a2; // error: Y assigned to X
a1 = a3; // error: int assigned to X
```

是类型不匹配，而且

```
int f(X);
int f(Y);
```

声明一个重载（第 13 条）函数 f()，而不仅仅是声明两次单个函数 f()。出于同样的原因，

```
struct S { int a; };
struct S { int a; }; // error, double definition
```

格式错误，因为它定义了两次 S。—— 结束示例]

2 类声明将类名引入其声明所在的作用域，并隐藏封闭作用域（3.3）中任何同名的类、变量、函数或其他声明。如果在某个作用域中声明了类名，而该作用域中也声明了同名的变量、函数或枚举常量，那么当两个声明都在作用域内时，该类只能通过 elaborated-type-specifier（3.4.4）来引用。[ 示例：

```
struct stat {
// ...
};
```

```
stat gstat; // use plain stat to define variable
```

```
int stat(struct stat*); // redeclare stat as function
```

```
void f() {
struct stat* ps; // struct prefix needed to name struct stat
stat(ps); // call stat()
}
```

— end example] 仅由 class-key 标识符 ; 组成的声明要么是当前作用域中该名称的重新声明，要么是将标识符作为类名的前向声明。它将类名引入当前作用域。[ 示例：

```
struct s { int a; };
```

```
void g() {
struct s; // hide global struct s with a block-scope declaration
s* p; // refer to local struct s
struct s { char* p; }; // define local struct s
struct s; // redeclaration, has no effect
}
```

— end example] [ 注意：此类声明允许定义互相引用的类。[ 示例：

```
class Vector;
class Matrix {
// ...
friend Vector operator*(const Matrix&, const Vector&);
};

class Vector {
// ...
friend Vector operator*(const Matrix&, const Vector&);
};
```

友元的声明在 11.3 中描述，运算符函数在 13.5 中描述。—— 结束示例 ] —— 结束注释 ]

3 [注意：elaborated-type-specifier（7.1.7.3）也可用作声明的一部分的类型说明符。它与类声明不同之处在于，如果带有该详细名称的类在作用域内，则详细名称将引用该类。—— 结束注释] [示例：

```
struct s { int a; };
void g(int s) {
struct s * p = new struct s; // global s
p->a = s; // parameter s
}
```
— end example ]

4 [注意：类名的声明在类定义或 elaborated-type-specifier 中看到标识符后立即生效。例如，
class A * A;
首先将 A 指定为类名，然后将其重新定义为指向该类对象的指针名。这意味着必须使用 elaborated 形式 class A 来引用该类。这种名称上的技巧可能会令人困惑，最好避免。—— 结束注释]

5 将类类型或其 cv-限定版本命名的 typedef-name（7.1.3）也是类名。如果在需要类名的地方使用了将 cv-限定类类型命名的 typedef-name，则忽略 cv-限定符。typedef-name 不得用作类头中的标识符。

## 9.2 类成员 [class.mem]

```
member-specification:
member-declaration member-specification_opt
access-specifier : member-specification_opt
member-declaration:
attribute-specifier-seq_opt decl-specifier-seq_opt member-declarator-list_opt ;
function-definition
using-declaration
static_assert-declaration
template-declaration
deduction-guide
alias-declaration
empty-declaration
member-declarator-list:
member-declarator
member-declarator-list , member-declarator
member-declarator:
declarator virt-specifier-seq_opt pure-specifier_opt
declarator brace-or-equal-initializer_opt
identifier_opt attribute-specifier-seq_opt : constant-expression
```

```
virt-specifier-seq:
  virt-specifier
  virt-specifier-seq virt-specifier
virt-specifier:
  override
  final
pure-specifier:
  = 0
```

1 类定义中的 member-specification 声明类的完整成员集合；不能在其他地方添加成员。类的成员包括数据成员、成员函数（9.2.1）、嵌套类型、枚举常量以及成员模板（14.5.2）及其特例化。[ 注意：静态数据成员模板的特例化是静态数据成员。成员函数模板的特例化是成员函数。成员类模板的特例化是嵌套类。—— 结束注释 ]

2 如果 member-declaration 是以下情况，则它不声明类的新成员：

- (2.1) — 友元声明（11.3），
- (2.2) — static_assert-声明，
- (2.3) — using-声明（7.3.3），或
- (2.4) — 空声明。

对于任何其他 member-declaration，每个非未命名位段（9.2.4）的已声明实体都是类的成员，并且每个此类 member-declaration 应该至少声明一个类的成员名称或至少声明一个未命名位段。

3 数据成员是由 member-declarator 引入的非函数成员。成员函数是是函数的成员。嵌套类型是在类中声明的类（9.1, 9.2.5）和枚举（7.2），以及通过 typedef 声明（7.1.3）或 alias-declaration 作为成员声明的任意类型。在类中定义的未作用域枚举（7.2）的枚举常量是类的成员。

4 数据成员或成员函数可以在其 member-declaration 中声明为 static，在这种情况下，它是类的静态成员（分别是静态数据成员（9.2.3.2）或静态成员函数（9.2.3.1））（参见 9.2.3）。任何其他数据成员或成员函数都是非静态成员（分别是非静态数据成员或非静态成员函数（9.2.2））。[ 注意：非引用类型的非静态数据成员是类对象的成员子对象（1.8）。—— 结束注释 ]

5 成员不得在 member-specification 中声明两次，但以下情况除外：

- (5.1) — 嵌套类或成员类模板可以先声明后定义，且
- (5.2) — 枚举可以通过 opaque-enum-declaration 引入，随后通过 enum-specifier 重新声明。

> [ 注意：只要类型足够不同（第 13 条），单个名称可以表示多个成员函数。—— 结束注释 ]

6 类在 class-specifier 的右大括号 } 处被视为完全定义的对象类型（3.9）（或完整类型）。在类 member-specification 内部，类在函数体、默认参数、noexcept-specifiers 和默认成员初始化器（包括嵌套类中的此类内容）中被视为完整。否则，在其自身的 member-specification 内部被视为不完整。

7 在 member-declarator 中，紧跟在 declarator 后面的 = 如果 declarator-id 具有函数类型，则被解释为引入 pure-specifier，否则被解释为引入 brace-or-equal-initializer。[ Example:

```
struct S {
  using T = void;
};
```
