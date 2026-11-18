

```
struct A { A(); };
struct B: public A { B(); };

A::A() {}
B::B() {}

B::B ba;        // object of type A
A::A a;         // error: A::A is not a type name
struct A::A a2; // object of type A

— end example]

3 如果类成员名被嵌套声明区域中的名字或派生类成员的名字所隐藏，只要用其类名后跟 :: 运算符进行限定，仍然可以找到它。

## 3.4.3.2 命名空间成员 [namespace.qual]

- 1 如果限定 ID 的嵌套名称说明符指定一个命名空间，则在嵌套名称说明符之后指定的名称将在该命名空间的作用域中查找。如果限定 ID 以 :: 开头，则 :: 之后的名称将在全局命名空间中查找。在任一情况下，模板 ID 的模板参数中的名称都在整个后缀表达式出现的上下文中查找。

- 2 对于命名空间 X 和名称 m，命名空间限定查找集 S(X,m) 定义如下：令 S'(X,m) 为命名空间 X 及其内联命名空间集（7.3.1）中 m 的所有声明的集合。如果 S'(X,m) 不为空，则 S(X,m) 为 S'(X,m)；否则，S(X,m) 为 X 及其内联命名空间集中 using 指令所提名的所有命名空间 Ni 的 S(Ni,m) 之并集。

- 3 给定 X::m（其中 X 是用户声明的命名空间），或给定 ::m（其中 X 是全局命名空间），如果 S(X,m) 为空集，则程序格式错误。否则，如果 S(X,m) 恰好有一个成员，或者引用的上下文是 using 声明（7.3.3），则 S(X,m) 是 m 的所需声明集。否则，如果 m 的使用不允许从 S(X,m) 中选择唯一的声明，则程序格式错误。[ 示例：

```
int x;
namespace Y {
  void f(float);
  void h(int);
}

namespace Z {
  void h(double);
}

namespace A {
  using namespace Y;
  void f(int);
  void g(int);
  int i;
}

namespace B {
  using namespace Z;
  void f(char);
  int i;
}
```

```
namespace AB {
using namespace A;
using namespace B;
void g();
}

void h()
{
AB::g(); // g is declared directly in AB,
// therefore S is { AB::g() } and AB::g() is chosen
AB::f(1); // f is not declared directly in AB so the rules are
// applied recursively to A and B,
// f is not declared directly in A or B so the rules are
// applied recursively to Y and Z:
// S is { A::f(int), B::f(char) } and overload
// resolution chooses A::f(int)
AB::f('c'); // as above but resolution chooses B::f(char)
AB::x++; // x is not declared directly in AB, and
// is not declared in A or B , so the rules are
// applied recursively to Y and Z,
// S is { } so the program is ill-formed
AB::i++; // i is not declared directly in AB so the rules are
// applied recursively to A and B,
// S is { A::i , B::i } so the use is ambiguous
// and the program is ill-formed
AB::h(16.8); // h is not declared directly in AB and
// not declared directly in A or B so the rules are
// applied recursively to Y and Z,
// S is { Y::h(int), Z::h(double) } and overload
// resolution chooses Z::h(double)
}
```

- 4 同一声明被多次找到并不是歧义（因为它仍然是唯一的声明）。例如：

```
namespace A {
int a;
}

namespace B {
using namespace A;
}

namespace C {
using namespace A;
}

namespace BC {
using namespace B;
using namespace C;
}

void f()
{
BC::a++; // OK: S is { A::a, A::a::a }
}

namespace D {
using A::a;
}

namespace BD {
using namespace B;
using namespace D;
}

void g()
{
BD::a++; // OK: S is { A::a, A::a::a }
}
```

— end example]

- 5 因为每个被引用的命名空间最多被搜索一次，以下定义良好：

```
namespace B {
int b;
}

namespace A {
using namespace B;
int a;
}

namespace B {
using namespace A;
}

void f()
{
A::a++; // OK: a declared directly in A, S is { A::a }
B::a++; // OK: both A and B searched (once), S is { A::a }
A::b++; // OK: both A and B searched (once), S is { B::b }
B::b++; // OK: b declared directly in B, S is { B::b }
}
```

— end example]

- 6 在查找限定命名空间成员名称期间，如果查找找到该成员的多个声明，并且一个声明引入类名或枚举名，而其他声明要么引入相同的变量，要么引入相同的枚举常量，要么引入一组函数，则非类型名称当且仅当声明来自同一命名空间时才隐藏类名或枚举名；否则（声明来自不同命名空间），程序格式错误。[ 示例：

```
namespace A {
struct x { };
int x;
int y;
}

namespace B {
struct y { };
}

namespace C {
 using namespace A;
 using namespace B;
 int i = C::i; // OK, A::i:x (of type int)
 int j = C::y; // ambiguous, A::y or B::y
 }
```

— end example]

7 在命名空间成员的声明中，如果声明符 ID 是限定 ID，且命名空间成员的限定 ID 形式为

nested-name-specifier unqualified-id

则非限定 ID 应命名嵌套名称说明符所指定的命名空间或该命名空间内联命名空间集（7.3.1）的元素中的成员。[ 示例：

```
namespace A {
 namespace B {
   void f1(int);
 }
 }
 using namespace B;
 void A::f1(int){ } // ill-formed, f1 is not a member of A
```

— end example] 但是，在这样的命名空间成员声明中，嵌套名称说明符可以依赖 using 指令来隐式提供嵌套名称说明符的初始部分。[ 示例：

```
namespace A {
 namespace B {
   void f1(int);
 }
 }
```

```
namespace C {
 namespace D {
   void f1(int);
 }
 }
```

```
using namespace A;
 using namespace C::D;
 void B::f1(int){ } // OK, defines A::B::f1(int)
```

— end example]

## 3.4.4 详细类型说明符 [basic.lookup.elab]

- 1 详细类型说明符（7.1.6.3）可用于引用先前声明的类名或枚举名，即使该名称已被非类型声明隐藏（3.3.10）。

- 2 如果详细类型说明符没有嵌套名称说明符，并且详细类型说明符不出现于以下形式的声明中：

```
class-key attribute-specifier-seq_opt identifier ;
```

则标识符根据 3.4.1 进行查找，但忽略任何已声明的非类型名称。如果详细类型说明符由 enum 关键字引入，且此查找未找到先前声明的类型名，则详细类型说明符格式错误。如果详细类型说明符由 class-key 引入，且此查找未找到先前声明的类型名，或者详细类型说明符出现于以下形式的声明中：

```
class-key attribute-specifier-seq_opt identifier ;
```

则详细类型说明符是一个声明，如 3.3.2 所述引入类名。

- 3 如果详细类型说明符有嵌套名称说明符，则执行限定名称查找，如 3.4.3 所述，但忽略任何已声明的非类型名称。如果名称查找未找到先前声明的类型名，则详细类型说明符格式错误。[ 示例：

```
struct Node {
  struct Node* Next;    // OK: Refers to Node at global scope
  struct Data* Data;    // OK: Declares type Data
                      // at global scope and member Data
};

struct Data {
  struct Node* Node;    // OK: Refers to Node at global scope
  friend struct ::Glob; // error: Glob is not declared
                        // cannot introduce a qualified type (7.1.6.3)
  friend struct Glob;   // OK: Refers to (as yet) undeclared Glob
                      // at global scope.
/* ... */ 
};

struct Base {
  struct Data;          // OK: Declares nested Data
  struct ::Data* thatData; // OK: Refers to ::Data
  struct Base::Data*    // OK: Refers to nested Data
  friend class ::Data;  // OK: global Data is a friend
  friend class Data;    // OK: nested Data is a friend
  struct Data { /* ... */ }; // Defines nested Data
};

struct Data;            // OK: Redeclares Data at global scope
struct ::Data;          // error: cannot introduce a qualified type (7.1.6.3)
struct Base::Data;      // error: cannot introduce a qualified type (7.1.6.3)
struct Base::Datum;     // error: Datum undefined
struct Base::Data* pbase; // OK: refers to nested Data
— end example ]
```

## 3.4.5 类成员访问 [basic.lookup.classref]

1 在类成员访问表达式（5.2.5）中，如果 . -> 标记后紧跟一个标识符，而该标识符后又紧跟一个 <，则必须查找该标识符以确定 < 是模板参数列表（14.2）的开始还是小于运算符。该标识符首先在对象表达式的类中查找。如果未找到，则在整个后缀表达式的上下文中查找，并应命名一个类模板。

2 如果类成员访问（5.2.5）中的 ID 表达式是非限定 ID，且对象表达式的类型为类类型 C，则非限定 ID 在类 C 的作用域中查找。对于伪析构函数调用（5.2.4），

