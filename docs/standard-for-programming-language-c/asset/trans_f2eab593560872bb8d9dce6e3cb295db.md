
允许检查任何标准布局结构体成员的公共初始序列；参见 9.2。—— 附注结束

- 2 联合体的大小足以容纳其最大的非静态数据成员。每个非静态数据成员的分配方式就好像它是结构体中唯一的成员。[注：联合体对象及其非静态数据成员是指针可互转的（3.9.2, 5.2.9）。因此，联合体对象的所有非静态数据成员都具有相同的地址。—— 附注结束]

- 3 联合体可以具有成员函数（包括构造函数和析构函数），但不得具有虚函数（10.3）。联合体不得具有基类。联合体不得用作基类。如果联合体包含引用类型的非静态数据成员，则程序格式错误。[注：在没有默认成员初始化器（9.2）的情况下，如果联合体的任何非静态数据成员具有非平凡的默认构造函数（12.1）、拷贝构造函数（12.8）、移动构造函数（12.8）、拷贝赋值运算符（12.8）、移动赋值运算符（12.8）或析构函数（12.4），则联合体的相应成员函数必须由用户提供，否则对于联合体将被隐式删除（8.4.3）。—— 附注结束]

- 4 [示例：考虑以下联合体：
```cpp
union U {
    int i;
    float f;
    std::string s;
};
```
由于 std::string（21.3）声明了所有特殊成员函数的非平凡版本，U 将具有隐式删除的默认构造函数、拷贝/移动构造函数、拷贝/移动赋值运算符和析构函数。要使用 U，必须提供其中一些或所有这些成员函数。—— 示例结束]

- 5 当赋值运算符的左操作数涉及提名联合体成员的成员访问表达式（5.2.5）时，它可能会启动该联合体成员的生存期，如下所述。对于表达式 E，定义 E 的子表达式集合 S(E) 如下：

- (5.1) — 如果 E 形式为 A.B，则 S(E) 包含 S(A) 的元素，并且如果 B 命名非类非数组类型的联合体成员，或者具有未删除的平凡默认构造函数的类类型的联合体成员，或此类类型的数组，则还包含 A.B。

- (5.2) — 如果 E 形式为 A[B] 且被解释为内置数组下标运算符，则如果 A 是数组类型，S(E) 为 S(A)；如果 B 是数组类型，S(E) 为 S(B)；否则为空。

- (5.3) — 否则，S(E) 为空。

在形式为 E1 = E2 的赋值表达式中，该表达式使用内置赋值运算符（5.18）或平凡赋值运算符（12.8），对于 S(E1) 的每个元素 X，如果根据 3.8 修改 X 将具有未定义行为，则在提名存储中隐式创建 X 类型的对象；不执行初始化，其生存期的开始在左右操作数的值计算之后、赋值之前排序。[注：这将结束联合体先前活动成员的生存期（如果有的话）（3.8）。—— 附注结束] [示例：

```cpp
union A { int x; int y[4]; };
struct B { A a; };
union C { B b; int k; };
int f() {
    C c;        // does not start lifetime of any union member
    c.b.a.y[3] = 4; // OK: S(c.b.a.y[3]) contains c.b and c.b.a.y;
                    // creates objects to hold members c.b and c.b.a.y
    return c.b.a.y[3]; // OK: c.b.a.y refers to newly created object (see 3.8)
}
struct X { const int a; int b; };
union Y { X x; int k; };
void g() {
  Y y = { { 1, 2 } }; // OK, y.x is active union member (9.2)
  int n = y.x.a;
  y.x = 4; // OK: ends lifetime of y.x, y.k is active member of union
  y.x.b = n; // undefined behavior: y.x.b modified outside its lifetime,
             // S(y.x.b) is empty because X's default constructor is deleted,
             // so union member y.x's lifetime does not implicitly start
}
```

- 6 [注：一般来说，必须使用显式析构函数调用和定位 new 表达式来更改联合体的活动成员。—— 附注结束] [示例：考虑联合体类型 U 的对象 u，其具有类型 M 的非静态数据成员 m 和类型 N 的非静态数据成员 n。如果 M 具有非平凡析构函数且 N 具有非平凡构造函数（例如，如果它们声明或继承虚函数），则可以使用析构函数和定位 new 表达式安全地将 u 的活动成员从 m 切换到 n，如下所示：u.m.~M(); new (&u.n) N; —— 示例结束]

## 9.3.1 匿名联合体

- 1 形式为
```cpp
union { member-specification } ;
```
的联合体称为匿名联合体；它定义未命名类型的未命名对象。匿名联合体的 member-specification 中的每个 member-declaration 要么定义非静态数据成员，要么为 static_assert 声明。[注：不能在匿名联合体内声明嵌套类型、匿名联合体和函数。—— 附注结束] 匿名联合体成员的名称应与匿名联合体声明所在作用域中任何其他实体的名称不同。为了名称查找的目的，在匿名联合体定义之后，匿名联合体的成员被视为已在声明匿名联合体的作用域中定义。[示例：
```cpp
void f() {
  union { int a; const char* p; };
  a = 1;
  p = "Jennifer";
}
```
这里 a 和 p 如同普通（非成员）变量一样使用，但由于它们是联合体成员，因此具有相同的地址。—— 示例结束]

- 2 在具名命名空间或全局命名空间中声明的匿名联合体应声明为 static。在块作用域中声明的匿名联合体应使用块作用域变量允许的任何存储类声明，或不使用存储类。在类作用域中声明匿名联合体时不允许使用存储类。匿名联合体不得具有 private 或 protected 成员（第 11 章）。匿名联合体不得具有成员函数。

- 3 为其声明对象、指针或引用的联合体不是匿名联合体。[示例：
```cpp
void f() {
  union { int aa; char* p; } obj, *ptr = &obj;
  aa = 1; // error
  ptr->aa = 1; // OK
}
```
对普通 aa 的赋值格式错误，因为成员名称在联合体外不可见，即使可见，它也不与任何特定对象关联。—— 示例结束] [注：没有用户声明构造函数的联合体的初始化在 8.6.1 中描述。—— 附注结束]

- 4 联合体类是联合体或具有匿名联合体作为直接成员的类。联合体类 X 具有一组变体成员。如果 X 是联合体，则 X 的非静态数据成员（如果不是匿名联合体）是 X 的变体成员。此外，作为 X 成员的匿名联合体的非静态数据成员也是 X 的变体成员。联合体的最多一个变体成员可以具有默认成员初始化器。[示例：
```cpp
union U {
    int x = 0;
    union {
        int k;
    };
    union {
        int z;
        int y = 1; // error: initialization for second variant member of U
    };
};
```
—— 示例结束]

## 9.4 局部类声明 [class.local]

- 1 类可以在函数定义内声明；这样的类称为局部类。局部类的名称局限于其封闭作用域。局部类位于封闭作用域中，并且对函数外名称的访问权限与封闭函数相同。局部类中的声明不得 odr-use（3.2）来自封闭作用域的自动存储期变量。[示例：

```cpp
int x;
void f() {
    static int s;
    int x;
    const int N = 5;
    extern int g();

    struct local {
        int g() { return x; } // error: odr-use of automatic variable x
        int h() { return s; } // OK
        int k() { return ::x; } // OK
        int l() { return g(); } // OK
        int m() { return N; } // OK, not an odr-use
        int* n() { return &N; } // error: odr-use of automatic variable N
    };
}
```

local* p = 0; // 错误：local 不在作用域内

—— 示例结束]

- 2 封闭函数对局部类成员没有特殊访问权限；它遵循通常的访问规则（第 11 章）。局部类的成员函数如果定义，应在其类定义内定义。

- 3 如果类 X 是局部类，则嵌套类 Y 可以在类 X 中声明，并在类 X 的定义中稍后定义，或在与类 X 定义相同的作用域中稍后定义。在局部类中嵌套的类是局部类。
