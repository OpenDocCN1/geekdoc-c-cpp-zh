

~SL();
};

struct POD { // both trivial and standard-layout
int i;
int j;
};
```

— 示例结束]

11 如果类头名称包含嵌套名称说明符，则类说明符应引用在嵌套名称说明符所指的类或命名空间中先前直接声明的类，或在该命名空间的内联命名空间集（7.3.1）的元素中（即，不仅仅是继承或由 using 声明引入）的类，并且类说明符应出现在先前声明所在的封闭命名空间中。在这种情况下，定义的类头名称的嵌套名称说明符不应以 decltype 说明符开头。

## 9.1 类名称 [class.name]

1 类声明引入一种新类型。[示例：

```
struct X { int a; };
struct Y { int a; };
X a1;
Y a2;
int a3;
```

声明三种不同类型的三个变量。这意味着

```
a1 = a2; // error: Y assigned to X
a1 = a3; // error: int assigned to X
```

是类型不匹配，并且

```
int f(X);
int f(Y);
```

声明一个重载（第 13 章）函数 f()，而不仅仅是声明两次单个函数 f()。出于同样的原因，

```
struct S { int a; };
struct S { int a; }; // error, double definition
```

是格式错误的，因为它定义了两次 S。—— 示例结束]

2 类声明将类名称引入其声明所在的作用域，并隐藏封闭作用域（3.3）中任何同名的类、变量、函数或其他声明。如果在某个作用域中声明了类名称，而同名的变量、函数或枚举值也在该作用域中声明，那么当两个声明都在作用域内时，该类只能使用详细类型说明符（3.4.4）来引用。[示例：

```
struct stat { ... };
```

```
stat getstat; // use plain stat to
// define variable
```

```
int stat(struct stat*);       // redeclare stat as function
void f() {
struct stat* ps;             // struct prefix needed
stat(ps);                    // to name struct stat
call stat();
}
```

— 示例结束] 仅由类关键字标识符组成的声明要么是当前作用域中名称的重新声明，要么是将标识符作为类名称的前向声明。它将类名称引入当前作用域。[示例：

```
struct s (int a, );
void g() {
struct s;                    // hide global struct s
// with a block-scope declaration
s* p;                        // refer to local struct s
struct s { char* p; };       // define local struct s
struct s;                    // redeclaration, has no effect
}
```

— 示例结束] [注意：此类声明允许定义相互引用的类。[示例：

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

友元声明的描述见 11.3，运算符函数见 13.5。—— 示例结束] — 结束注意]

3 (注意：详细类型说明符（7.1.6.3）也可用作声明的一部分的类型说明符。它与类声明的区别在于，如果详细名称的类在作用域内，则详细名称将引用它。—— 结束注意] [示例：

```
struct s ( int a );
void g(int s) {
struct s* p = new struct s; // global s
p->a = s;                   // parameter s
}
```

— 示例结束]

4 [注意：类名称的声明在类定义或详细类型说明符中看到标识符后立即生效。例如，

```
class A * A;
```

首先将 A 指定为类的名称，然后将其重新定义为指向该类对象的指针的名称。这意味着必须使用详细形式 class A 来引用该类。这种名称技巧令人困惑，最好避免。—— 结束注意]

5 一个 typedef 名称（7.1.3），如果它命名类类型或其 cv 限定版本，也是类名称。如果在需要类名称的地方使用命名 cv 限定类类型的 typedef 名称，则忽略 cv 限定符。typedef 名称不得用作类头中的标识符。

### 9.2 类成员 [class.mem]

```
member-specification:
  member-declaration member-specification_opt
  access-specifier : member-specification_opt
member-declaration:
  attribute-specifier-seq decl-specifier-seq_opt member-declarator-list_opt ;
  function-definition ;opt
  using-declaration
  static_assert-declaration
  template-declaration
  alias-declaration
member-declarator-list:
  member-declarator
  member-declarator-list , member-declarator
member-declarator:
  declarator virt-specifier-seq_opt pure-specifier_opt
  declarator brace-or-equal-initializer_opt
  identifier_opt attribute-specifier-seq_opt : constant-expression
virt-specifier-seq:
  virt-specifier
  virt-specifier-seq virt-specifier
virt-specifier:
  override
  final
pure-specifier:
  = 0
```

1 类定义中的成员规范声明类的完整成员集；不能在其他地方添加成员。类的成员包括数据成员、成员函数（9.3）、嵌套类型和枚举值。数据成员和成员函数是静态或非静态的；参见 9.4。嵌套类型是在类中定义的类（9.1、9.7）和枚举（7.2），以及通过 typedef 声明（7.1.3）作为成员声明的任意类型。在类中定义的无作用域枚举（7.2）的枚举值是类的成员。除在声明友元（11.3）或将基类成员名称引入派生类（7.3.3）时使用外，成员声明声明类的成员，并且每个此类成员声明应至少声明类的一个成员名称。成员不得在成员规范中声明两次，但嵌套类或成员类模板可以先声明后定义，并且枚举可以通过不透明枚举声明引入，随后用枚举说明符重新声明。

2 类在类说明符的右花括号 } 处被视为完全定义的对象类型（3.9）（或完整类型）。在类成员规范内，类在函数体、默认参数、异常规范以及非静态数据成员的花括号或等号初始化器中被视为完整的（包括嵌套类中的此类内容）。否则，在其自身的类成员规范内，它被视为不完整。

[ 注意：只要类型足够不同，单个名称可以表示多个函数成员（第 13 章）。— 结束注意 ]

成员可以使用构造函数初始化；参见 12.1。[ 注意：构造函数和其他特殊成员函数的描述见第 12 章。—— 结束注意 ]

成员可以使用花括号或等号初始化器初始化。（对于静态数据成员，参见 9.4.2；对于非静态数据成员，参见 12.6.2）。

成员不得使用 extern 或 register 存储类说明符声明。在类定义中，除非同时声明为 static，否则成员不得使用 thread_local 存储类说明符声明。

decl-specifier-seq 仅可在构造函数、析构函数和转换函数声明中省略；在声明其他类型的成员时，decl-specifier-seq 应包含不是 cv 限定符的类型说明符。member-declarator-list 仅可在类说明符或枚举说明符之后，或在友元声明（11.3）中省略。pure-specifier 仅可用于虚函数（10.3）的声明中。

成员声明中的可选 attribute-specifier-seq 适用于 member-declarators 声明的每个实体；如果可选的 member-declarator-list 被省略，则不得出现它。

virt-specifier-seq 最多包含每个 virt-specifier 一个。virt-specifier-seq 仅可出现在虚成员函数（10.3）的声明中。

非静态（9.4）数据成员不得具有不完全类型。特别是，类 C 不得包含类 C 的非静态成员，但可以包含指向类 C 对象的指针或引用。

[ 注意：非静态数据成员和非静态成员函数的使用限制见 5.1。—— 结束注意 ]

[ 注意：非静态成员函数的类型是普通函数类型，非静态数据成员的类型是普通对象类型。没有特殊的成员函数类型或数据成员类型。—— 结束注意 ]

[ 示例：类定义的简单示例是

```
struct tnode {
    char tword[20];
    int count;
    tnode *left;
    tnode *right;
};
```

它包含二十个字符的数组、一个整数和两个指向同类型对象的指针。一旦给出此定义，声明

```
tnode s, *sp;
```

将 s 声明为 tnode，将 sp 声明为指向 tnode 的指针。有了这些声明，sp->count 引用 sp 所指向对象的 count 成员；s.left 引用对象 s 的左子树指针；s.right->tword[0] 引用 s 的右子树中 tword 成员的初始字符。—— 示例结束 ]

非静态数据成员在（非联合）类中，如果具有相同的访问控制（第 11 章），则分配方式使得后续成员在类对象中具有更高的地址。不同访问控制的非静态数据成员的分配顺序未指定（11）。实现对齐要求可能导致两个相邻成员不紧挨着分配；管理虚函数（10.3）和虚基类（10.1）所需的空间也可能如此。

