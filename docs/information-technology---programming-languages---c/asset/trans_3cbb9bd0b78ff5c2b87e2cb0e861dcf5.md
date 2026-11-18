
然后，在第一种情况下，引用绑定到初始化表达式的左值；在第二种情况下，绑定到转换的左值结果（或者，在任一种情况下，绑定到对象的适当基类子对象）。[注：在对左值进行此类直接绑定时，通常的左值到右值（4.1）、数组到指针（4.2）和函数到指针（4.3）标准转换不需要，因此被抑制。——注 结束]

```cpp
double d = 2.0;
double& rd = d;        // rd refers to d
const double& rcd = d; // rcd refers to d

struct A { };
struct B : A { operator int&(); } b;
A& ra = b;             // ra refers to A subobject in b
const A& rca = b;      // rca refers to A subobject in b
int& ir = B();         // ir refers to the result of B::operator int&
```

- 否则，引用应为指向非易变 const 类型的左值引用（即 cv1 应为 const），或者引用应为右值引用。

```cpp
double& rd2 = 2.0;     // error: not an lvalue and reference not const
int i = 2;
double& rd3 = i;       // error: type mismatch and reference not const
```

- 如果初始化表达式是将亡值、类 纯右值、数组 纯右值 或函数左值，且“cv1 T1”与“cv2 T2”引用兼容，或者具有类类型（即 T2 是类类型），其中 T1 与 T2 无引用关系，并且可以隐式转换为类型为“cv3 T3”的将亡值、类 纯右值 或函数左值，其中“cv1 T1”与“cv3 T3”引用兼容，

那么，在第一种情况下，引用绑定到初始化表达式的值；在第二种情况下，绑定到转换的结果（或者，在任一种情况下，绑定到适当的基类子对象）。在第二种情况下，如果引用是右值引用，并且用户定义转换序列的第二个标准转换序列包含左值到右值转换，则程序格式错误。

```cpp
struct A { };
struct B : A { } b;
extern B f();
const A& rca2 = f();   // bound to the A subobject of the B rvalue.
A&& rra = f();         // same as above
struct X {
  operator B();
  operator int&();
} x;
const A& r = x;        // bound to the A subobject of the result of the conversion
int i2 = 42;
int&& rri = static_cast<int&&>(i2); // bound directly to i2
B&& rrb = x;       // bound directly to the result of operator B
int&& rri2 = X();  // error: lvalue-to-rvalue conversion applied to the
                   // result of operator int&&
```

## § 8.5.3

否则，将创建类型为“cv1 T1”的临时对象，并使用非引用复制初始化（8.5）的规则从初始化表达式进行初始化。然后，引用绑定到该临时对象。如果 T1 与 T2 有引用关系，则 cv1 的 cv 限定应与 cv2 相同或更高。如果 T1 与 T2 有引用关系且引用是右值引用，则初始化表达式不得是左值。

```cpp
const double& rcd2 = 2;       // rcd2 refers to temporary with value 2.0
double&& rd = 2;            // rrd refers to temporary with value 2.0
const volatile int cv1 = 1;
const int&& r2 = cv1;       // error: type qualifiers dropped
double d2 = 1.0;
double&& rrd2 = d2;         // error: copying lvalue of related type
int i3 = 2;
double&& rrd3 = 13;         // rrd3 refers to temporary with value 2.0
```

在除最后一种情况（即从初始化表达式创建并初始化临时对象）之外的所有情况下，引用被认为直接绑定到初始化表达式。

6 [注：12.2 描述了绑定到引用的临时对象的生存期。——注 结束]

## 8.5.4 列表初始化 [dcl.init.list]

列表初始化是从带花括号的初始化列表（braced-init-list）对对象或引用进行初始化。这样的初始化器称为初始化器列表（initializer-list），列表中逗号分隔的初始化子句称为初始化列表的元素。初始化列表可以为空。列表初始化可以发生在直接初始化或复制初始化上下文中；直接初始化上下文中的列表初始化称为直接列表初始化，复制初始化上下文中的列表初始化称为复制列表初始化。[注：列表初始化可以用于

- 作为变量定义（8.5）中的初始化器
- 作为 new 表达式（5.3.4）中的初始化器
- 在 return 语句（6.6.3）中
- 作为函数参数（5.2.2）
- 作为下标（5.2.1）
- 作为构造函数调用（8.5, 5.2.3）的参数
- 作为非静态数据成员（9.2）的初始化器
- 在 mem-initializer（12.6.2）中
- 在赋值表达式（5.17）的右侧

```cpp
int a = {1};
std::complex<double> z{1,2};
new std::vector<std::string>{"once", "upon", "a", "time"}; // 4 string elements
f( {"Nicholas", "Annemarie"} );        // pass list of two elements
return { "Norah" };                    // return list of one element
int* e = {};                           // initialization to zero / null pointer
x = double{1};                         // explicitly construct a double
std::map<std::string,int> anim = { {"bear",4}, {"cassowary",2}, {"tiger",7} };
```

2 如果构造函数的第一个参数类型为 std::initializer_list<E> 或某个类型 E 的可能带 cv 限定的 std::initializer_list<E> 的引用，并且没有其他参数或所有其他参数都有默认参数（8.3.6），则该构造函数是初始化器列表构造函数。[注：在列表初始化中，初始化器列表构造函数优先于其他构造函数（13.3.1.7）。——注 结束] 模板 std::initializer_list 不是预定义的；如果在使用 std::initializer_list 之前未包含头文件 <initializer_list> —— 即使是类型未被命名的隐式使用（7.16.4） —— 程序也是格式错误的。

3 类型 T 的对象或引用的列表初始化定义如下：

- 如果初始化列表没有元素且 T 是带有默认构造函数的类类型，则对象被值初始化。
- 否则，如果 T 是聚合类型，则执行聚合初始化（8.5.1）。

```cpp
double ad[] = { 1, 2.0 };        // OK
int ai[] = { 1, 2.0 };           // error: narrowing

struct S2 {
  int m1;
  double m2, m3;
};
S2 s21 = { 1, 2, 3.0 };          // OK
S2 s22 { 1.0, 2, 3 };            // error: narrowing
S2 s23 { };                      // OK: default to 0,0,0
```

- 否则，如果 T 是 std::initializer_list<E> 的特化，则按下文所述构造一个 initializer_list 对象，并用于根据从同类类型的对象进行初始化的规则（8.5）来初始化该对象。
- 否则，如果 T 是类类型，则考虑构造函数。将枚举适用的构造函数，并通过重载决议（13.3, 13.3.1.7）选择最佳构造函数。如果将任何参数转换为所需类型需要收窄转换（见下文），则程序格式错误。

```cpp
struct S {
  std::initializer_list<double>;   // #1
  S(std::initializer_list<int>);   // #2
  S();                             // #3
  // ...
};
S s1 = { 1.0, 2.0, 3.0 };          // invoke #1
S s2 = { 1, 2, 3 }; // invoke #2
S s3 = {}; // invoke #3
```

```cpp
struct Map {
Map(std::initializer_list<std::pair<std::string,int>>);
};
Map ship = {{"Sophia",14}, {"Surprise",28}};
```

```cpp
struct S {
// no initializer-list constructors
S(int, double, double); // #1
S(); // #2
// ...
};
S s1 = { 1, 2, 3.0 }; // OK: invoke #1
S s2 { 1.0, 2, 3 }; // error: narrowing
S s3 { }; // OK: invoke #2
```

- 否则，如果 T 是引用类型，则对 T 引用的类型的 纯右值 临时对象进行列表初始化，并将引用绑定到该临时对象。[ 注：像往常一样，如果引用类型是指向非 const 类型的左值引用，则绑定将失败且程序格式错误。——注 结束 ]

```cpp
struct S {
std::initializer_list<double>; // #1
S(const std::string&); // #2
// ...
};
const S& r1 = { 1, 2, 3.0 }; // OK: invoke #1
const S& r2 = {"Spinach"}; // OK: invoke #2
S& r3 = { 1, 2, 3 }; // error: initializer is not an lvalue
const int& i1 = { 1 }; // OK
const int& i2 = { 1.1 }; // error: narrowing
const int (&iar)[2] = { 1, 2 }; // OK: iar is bound to temporary array
```

- 否则，如果初始化列表只有一个元素，则对象或引用从该元素初始化；如果将该元素转换为 T 需要收窄转换（见下文），则程序格式错误。

```cpp
int x1 (2); // OK
int x2 {2.0}; // error: narrowing
```

§ 8.5.4

## § 8.5.4
