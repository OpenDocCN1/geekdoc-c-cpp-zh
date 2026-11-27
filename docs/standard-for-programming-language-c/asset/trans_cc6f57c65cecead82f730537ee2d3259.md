

```
sizeof(int(a)); // expression
sizeof(int(unsigned(a))); // type-id (ill-formed)
(int())++; // type-id (ill-formed)
(int(a))++; // expression
(int(unsigned(a)))*1; // type-id (ill-formed)
}
-- end example --
```

3 在函数声明的参数声明子句中，或在 sizeof 或 typeid 运算符的操作数为 type-id 时，如果类型名嵌套在括号中，就会产生另一种歧义。在这种情况下，选择在于声明指向函数的指针类型的参数，还是声明在 declarator-id 周围带有冗余括号的参数。解决方法是将类型名视为 simple-type-specifier 而非 declarator-id。[示例：

```
class C { };
void f(int(C)) { // void f(int(*fp)(C c)) { }
// not: void f(int C) { }

int g(C);

void foo() {
  f(1); // error: cannot convert 1 to function pointer
  f(g); // OK
}
```

另一个示例，

```
class C { };
void h(int * (*C[10])); // void h(int *(**fp)(C_parm[10]));
// not: void h(int *C[10]);
```

-- end example --

## 8.3 声明符的含义 [decl.meaning]

1 声明符包含且仅包含一个 declarator-id；它命名被声明的标识符。出现在声明符中的未限定 ID 除非是某些特殊函数（12.1, 12.3, 12.4, 13.5）的声明，或是模板特化或偏特化（14.7）的声明，否则应为简单标识符。当 declarator-id 是限定的时，声明应引用限定符所指的类或命名空间（或在命名空间的情况下，引用该命名空间的内联命名空间集合中的元素（7.3.1））中先前声明的成员，或引用其特化；该成员不应仅由 declarator-id 的 nested-name-specifier 所提名的类或命名空间作用域中的 using-声明引入。限定 declarator-id 的 nested-name-specifier 不应以 decltype-specifier 开头。[注：如果限定符是全局 :: 作用域解析运算符，则 declarator-id 引用在全局命名空间作用域中声明的名称。-- 结束注] 声明符后跟随的可选 attribute-specifier-seq 归属于被声明的实体。

2 static、thread_local、extern、mutable、friend、inline、virtual、constexpr、explicit 或 typedef 说明符直接应用于 init-declarator-list 或 member-declarator-list 中的每个 declarator-id；每个 declarator-id 指定的类型既取决于 decl-specifier-seq 也取决于其声明符。

3 因此，特定标识符的声明形式为

```
T D
```

其中 T 的形式为 attribute-specifier-seq_opt decl-specifier-seq，D 是一个声明符。以下是通过此类声明确定所含 declarator-id 指定类型的递归过程。

4 首先，decl-specifier-seq 确定一种类型。在声明 T D 中，decl-specifier-seq T 确定类型 T。[示例：在声明 int unsigned i; 中，类型说明符 int unsigned 确定类型“unsigned int”（7.1.7.2）。-- 结束示例]

5 在声明 attribute-specifier-seq_opt T D 中，如果 D 是一个未修饰的标识符，则该标识符的类型为“T”。

6 在声明 T D 中，如果 D 的形式为 ( D1 )，则所含 declarator-id 的类型与声明 T D1 中所含 declarator-id 的类型相同。括号不会改变嵌入 declarator-id 的类型，但可以改变复杂声明符的绑定。

### 8.3.1 指针

1 在声明 T D 中，如果 D 的形式为 * attribute-specifier-seq_opt cv-qualifier-seq_opt D1，且声明 T D1 中标识符的类型为“derived-declarator-type-list T”，则 D 的标识符的类型为“derived-declarator-type-list cv-qualifier-seq pointer to T”。cv 限定符应用于指针而非所指向的对象。同样，可选的 attribute-specifier-seq（7.6.1）归属于指针而非所指向的对象。

2 [示例：以下声明

```
const int ci = 10, *pc = &ci, *const cpc = pc, **ppc;
int i, *p, *const cp = &i;
```

声明 ci 为常量整数；pc 为指向常量整数的指针；cpc 为指向常量整数的常量指针；ppc 为指向指向常量整数的指针的指针；i 为整数；p 为指向整数的指针；cp 为指向整数的常量指针。ci、cpc 和 cp 的值在初始化后不能更改。pc 的值可以更改，pc 所指向的对象也可以更改。一些正确操作的示例为

- i = ci;
- *pc = ci;
- pc++;
- pc = cpc;
- pc = p;
- ppc = &pc;

一些格式错误的操作示例为

- ci = 1; // error
- ci++; // error
- *pc = 2; // error
- pc = &ci; // error
- cp++; // error
- p = pc; // error
- ppc = &p; // error

每个操作都是不可接受的，因为它要么会更改声明为 const 的对象的值，要么会允许以后通过 cv-非限定指针更改它，例如：

```
*ppc = &ci; // OK, but would make p point to ci because of previous error
*p = 5; // clobber ci
```
-- 结束示例 --]

另见 5.18 和 8.6。

> [注：形成指向引用类型的指针是格式错误的；参见 8.3.2。如果函数类型具有 cv 限定符或 ref 限定符，则形成函数指针类型是格式错误的；参见 8.3.5。由于不能取位字段（9.2.4）的地址，指针永远不能指向位字段。-- 结束注]

### 8.3.2 引用

1 在声明 T D 中，如果 D 具有以下形式之一
& attribute-specifier-seq_opt D1
&& attribute-specifier-seq_opt D1
且声明 T D1 中标识符的类型为 "derived-declarator-type-list T"，则 D 的标识符的类型为 "derived-declarator-type-list reference to T"。可选的 attribute-specifier-seq 归属于引用类型。cv 限定的引用是格式错误的，除非 cv 限定符是通过使用 typedef-name（7.1.3, 14.1）或 decltype-specifier（7.1.7.2）引入的，在这种情况下 cv 限定符被忽略。[示例：

```
typedef int& A;
const aref = 3; // ill-formed; lvalue reference to non-const initialized with rvalue
```
aref 的类型为 "lvalue reference to int"，而非 "lvalue reference to const int"。-- 结束示例] [注：引用可以被视为对象的名称。-- 结束注] 指定类型 "reference to cv void" 的声明符是格式错误的。

2 使用 & 声明的引用类型称为左值引用，使用 && 声明的引用类型称为右值引用。左值引用和右值引用是不同的类型。除非另有明确说明，否则它们在语义上等价，通常统称为引用。

3 [示例：

```
void f(double& a) { a += 3.14; }
// ...
double d = 0;
f(d);
```
声明 a 为 f 的引用参数，因此调用 f(d) 会将 3.14 加到 d 上。
```
int v[20];
// ...
int& g(int i) { return v[i]; }
// ...
g(3) = 7;
```
声明函数 g() 返回指向整数的引用，因此 g(3)=7 会将 7 赋给数组 v 的第四个元素。另一个示例，
```
struct link {
 link* next;
};
link* first;
void h(link*& p) { // p is a reference to pointer
 p->next = first;
 first = p;
 p = 0;
 }
}
void k() {
    link* q = new link;
    h(q);
}
```
声明 p 为指向 link 的指针的引用，因此 h(q) 会使 q 的值为零。另见 8.6.3。-- 结束示例]

4 引用是否需要存储是未指定的（3.7）。

5 不得存在引用的引用、引用的数组和指向引用的指针。引用的声明应包含一个初始化器（8.6.3），除非声明包含显式 extern 说明符（7.1.1）、是在类定义中的类成员（9.2）声明，或是参数或返回类型的声明（8.3.5）；参见 3.1。引用应初始化为引用有效的对象或函数。[注：特别是，在定义良好的程序中不能存在空引用，因为创建此类引用的唯一方法是将其绑定到通过空指针间接访问获得的“对象”，这会导致未定义行为。如 9.2.4 中所述，引用不能直接绑定到位字段。-- 结束注]

6 如果 typedef-name（7.1.3, 14.1）或 decltype-specifier（7.1.7.2）表示一种引用类型 T 的类型 TR，则尝试创建类型 "lvalue reference to cv TR" 会创建类型 "lvalue reference to T"，而尝试创建类型 "rvalue reference to cv TR" 会创建类型 TR。[注：此规则称为引用折叠。-- 结束注] [示例：

```
int i;
typedef int& LRI;
typedef int&& RRI;

LRI& r1 = i;        // r1 has the type int&
const LRI& r2 = i;  // r2 has the type int&
const LRI&& r3 = i; // r3 has the type int&

RRI& r4 = i;        // r4 has the type int&
RRI&& r5 = 5;       // r5 has the type int&&

decltype(r2)& r6 = i;   // r6 has the type int&
decltype(r2)&& r7 = i;  // r7 has the type int&
```
-- 结束示例]

7 [ 注：如果函数类型具有 cv 限定符或 ref 限定符，则形成指向函数类型的引用是格式错误的；参见 8.3.5。-- 结束注 ]

### 8.3.3 成员指针 [dcl.mptr]

1 在声明 T D 中，如果 D 具有形式
nested-name-specifier * attribute-specifier-seq_opt cv-qualifier-seq_opt D1
且 nested-name-specifier 表示一个类，并且声明 T D1 中标识符的类型为 “derived-declarator-type-list T”，则 D 的标识符的类型为 “derived-declarator-type-list cv-qualifier-seq pointer to member of class nested-name-specifier of type T”。可选的 attribute-specifier-seq（7.6.1）归属于成员指针。

2 [ 示例：
struct X {
    void f(int);
}

