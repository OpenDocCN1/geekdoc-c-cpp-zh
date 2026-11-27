

3 除了构造函数、析构函数或转换函数的声明外，在完整的 *type-specifier-seq* 或完整的 *decl-specifier-type* 中，至少应出现一个不是 *cv-qualifier* 的 *defining-type-specifier*。95)

4 [注：*enum-specifier*s、*class-specifier*s 和 *typedef-name-specifier*s 分别在 7.2、第 9 章和 14.6 中讨论。其余 *type-specifier* 在本节其余部分中讨论。—— *注 结束*]

## 7.1.7.1 cv 限定符 [dcl.type.cv]

1 有两个 *cv-qualifier*，即 *const* 和 *volatile*。每个 *cv-qualifier* 在 *cv-qualifier-seq* 中最多出现一次。如果 *cv-qualifier* 出现在 *decl-specifier-seq* 中，则该声明的 *init-declarator-list* 或 *member-declarator-list* 不得为空。[注：3.9.3 和 8.3.5 描述了 cv 限定符如何影响对象和函数类型。—— *注 结束*] 冗余的 cv 限定将被忽略。[注：例如，这些可能通过 typedef 引入。—— *注 结束*]

2 [注：将变量声明为 *const* 可能会影响其链接（7.1.1）及其在常量表达式（5.20）中的可用性。如 8.6 所述，const 限定类型的对象或子对象的定义必须指定初始化器或接受默认初始化。—— *注 结束*]

3 指向 cv 限定类型的指针或引用不必实际指向或引用 cv 限定对象，但会被视为如此；const 限定的访问路径不能用于修改对象，即使被引用的对象是非 const 对象且可以通过其他访问路径修改。[注：类型系统支持 cv 限定符，因此除非进行强制转换（5.2.11），否则无法破坏它们。—— *注 结束*]

4 除在生命周期（3.8）内声明为 *mutable*（7.1.1）的任何类成员可以被修改外，任何试图修改 *const* 对象的行为都会导致未定义行为。[示例：

```
const int ci1 = 3;        // cv-qualified (initialized as required)
ci1 = 4;                  // ill-formed: attempt to modify const

int i = 2;                // not cv-qualified
const int* cip;           // pointer to const int
cip = &i;                 // OK: cv-qualified access path to unqualified
*cip = 4;                 // ill-formed: attempt to modify through ptr to const

int* ip;
ip = const_cast<int*>(cip); // cast needed to convert const int* to int*
*ip = 4;                  // defined: *ip points to i, a non-const object

const int* ciq = new const int (3); // initialized as required
int* iq = const_cast<int*>(ciq);    // cast required
*iq = 4;                  // undefined: modifies a const object
```

另一个示例，

```
struct X {
  mutable int i;
  int j;
};
struct Y {
  X x;
  Y();
};

const Y y;
y.x.i++;        // well-formed: mutable member can be modified
y.x.j++;        // ill-formed: const-qualified member modified
```

Y* p = const_cast<Y*>(&y);       // cast away const-ness of y
p->x.i = 99;                    // well-formed: mutable member can be modified
p->x.j = 99;                    // undefined: modifies a const member
— 示例结束]

95) 对于缺少 *type-specifier* 或其 *type-specifier* 仅指定 *cv-qualifier*s 的 *decl-specifier-seq*，没有特别规定。C 的“隐式 int”规则不再受支持。

5 对 volatile 限定类型对象的访问构成什么由实现定义。如果尝试通过使用非 volatile 限定类型的 glvalue 来引用定义为 volatile 限定类型的对象，则行为未定义。

6 [注：volatile 是对实现的提示，要求避免涉及该对象的激进优化，因为对象的值可能通过实现无法检测的方式被更改。此外，对于某些实现，volatile 可能表明访问该对象需要特殊的硬件指令。有关详细语义，请参见 1.9。一般来说，volatile 的语义在 C++ 中旨在与 C 中相同。—— *注 结束*]

## 7.1.7.2 简单类型说明符 [decl.type.simple]

- 1 简单类型说明符为
- simple-type-specifier:
- nested-name-specifier_opt type-name
- nested-name-specifier template simple-template-id
- nested-name-specifier_opt template-name
- char
- char16_t
- char32_t
- wchar_t
- bool
- short
- int
- long
- signed
- unsigned
- float
- double
- void
- auto
- decltype-specifier
- type-name:
- class-name
- enum-name
- typedef-name
- simple-template-id
- decltype-specifier:
- decltype ( expression )
- decltype ( auto )

2 简单类型说明符 *auto* 是待推导类型的占位符（7.1.7.4）。形式为 *typenameopt nested-name-specifier_opt type-name* 的类型说明符是推导类类型的占位符，且只能作为简单声明（7.1.7）的 *decl-specifier-seq* 中的 *decl-specifier*，或作为显式转换（函数表示法）（5.2.3）中的 *simple-type-specifier* 出现。*type-name* 应命名一个不是注入类名称的类模板。其他简单类型说明符指定先前声明的类型、由表达式确定的类型，或基本类型（3.9.1）之一。表 11 总结了简单类型说明符的有效组合及其指定的类型。

Table 11 — 简单类型说明符及其指定的类型

| 说明符 | 类型 |
| :--- | :--- |
| type-name | 命名的类型 |
| simple-template-id | 如 14.2 所定义的类型 |
| template-name | 待推导类型的占位符 |
| char | "char" |
| unsigned char | "unsigned char" |
| signed char | "signed char" |
| char16_t | "char16_t" |
| char32_t | "char32_t" |
| bool | "bool" |
| unsigned int | "unsigned int" |
| unsigned | "unsigned int" |
| signed int | "int" |
| signed | "int" |
| int | "int" |
| unsigned short int | "unsigned short int" |
| unsigned short | "unsigned short int" |
| unsigned long int | "unsigned long int" |
| unsigned long | "unsigned long int" |
| unsigned long long int | "unsigned long long int" |
| unsigned long long | "unsigned long long int" |
| signed long int | "long int" |
| signed long | "long int" |
| signed long long int | "long long int" |
| signed long long | "long long int" |
| long long int | "long long int" |
| long long | "long long int" |
| long int | "long int" |
| long | "long int" |
| signed short int | "short int" |
| signed short | "short int" |
| short int | "short int" |
| short | "short int" |
| wchar_t | "wchar_t" |
| float | "float" |
| double | "double" |
| long double | "long double" |
| void | "void" |
| auto | 待推导类型的占位符 |
| decltype(auto) | 待推导类型的占位符 |
| decltype(expression) | 如下定义的类型 |

3 当允许使用多个简单类型说明符时，它们可以与其他 *decl-specifier* 以任意顺序自由混合。[注：char 类型的对象是表示为有符号还是无符号数量由实现定义。*signed* 说明符强制 char 对象为有符号；在其他上下文中它是冗余的。—— *注 结束*]

4 对于表达式 e，decltype(e) 所表示的类型定义如下：

- (4.1) — 如果 e 是未加括号的 id-expression，命名来自分解声明的 identifier-list 的左值或引用，则 decltype(e) 是分解声明规范中给出的引用类型（8.5）；
- (4.2) — 否则，如果 e 是未加括号的 id-expression 或未加括号的类成员访问（5.2.5），则 decltype(e) 是 e 所命名实体的类型。如果不存在这样的实体，或者 e 命名一组重载函数，则程序格式错误；
- (4.3) — 否则，如果 e 是 xvalue，则 decltype(e) 是 T&&，其中 T 是 e 的类型；
- (4.4) — 否则，如果 e 是 lvalue，则 decltype(e) 是 T&，其中 T 是 e 的类型；
- (4.5) — 否则，decltype(e) 是 e 的类型。

decltype 说明符的操作数是未求值的操作数（第 5 章）。

[示例：
```
const int&& foo();
int i;
struct A { double x; };
const A* a = new A();
decltype(foo()) x1 = 17;          // type is const int&&
decltype(i) x2;                   // type is int
decltype(a->x) x3;                // type is double
decltype((a->x)) x4 = x3;         // type is const double&
```
— 示例结束 ] [注：涉及 decltype(auto) 的类型确定规则在 7.1.7.4 中指定。
— *注 结束*]

5 如果 *decltype-specifier* 的操作数是 prvalue，则不应用临时材料化转换（4.4），并且不为 prvalue 提供结果对象。prvalue 的类型可以是不完全的。[注：因此，不为 prvalue 分配存储并且它不会被销毁。因此，在此上下文中，类类型不会因作为函数调用的类型而被实例化。在此上下文中，编写表达式的常见目的仅是引用其类型。从这个意义上说，*decltype-specifier* 类似于使用 *typedef-name*，因此通常要求完整类型的原因不适用。特别是，不需要为临时对象分配存储或强制执行与调用类型的析构函数相关的语义约束。—— *注 结束*] [注：与前面的规则不同，括号在此上下文中没有特殊含义。—— *注 结束*] [示例：

```
template<class T> struct A { ~A() = delete; };
template<class T> auto h()
  -> A<T>;
template<class T> auto i(T)
  -> T;
template<class T> auto f(T)
  // #1
  -> decltype((h<T>()));          // forces completion of A<T> and implicitly uses A<T>::~A()
                                  // for the temporary introduced by the use of h().
                                  // (A temporary is not introduced as a result of the use of i().)
template<class T> auto g(T)
  // #2
  auto f() -> void {
  f(42);                          // OK: calls #2. (#1 is not a viable candidate: type deduction
                                  // fails (14.8.2) because A<int>::~A() is implicitly used in its
                                  // decltype-specifier)
}
template<class T> auto q(T)
  -> decltype((h<T>()));          // does not force completion of A<T>; A<T>::~A() is not implicitly

