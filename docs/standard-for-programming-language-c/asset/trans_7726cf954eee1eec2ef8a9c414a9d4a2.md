

- 4 声明的封闭命名空间是该声明在词法上出现的那些命名空间，但命名空间成员在其原始命名空间之外的重新声明除外（例如，7.3.1.2 中指定的定义）。此类重新声明具有与原始声明相同的封闭命名空间。

```
[Example:
namespace Q {
 namespace V {
 void f();
 void g() { void m(); }; // enclosing namespaces are the global namespace, Q, and Q::V
 }
 void V::f() { // enclosing namespaces are the global namespace, Q, and Q::V
 extern void h(); // ... so this declares Q::V::h
 }
 void V::G::m() { // enclosing namespaces are the global namespace, Q, and Q::V
 }
}
— end example]
```

- 5 如果可选的初始 inline 关键字出现在特定命名空间的命名空间定义中，则该命名空间被声明为内联命名空间。仅当 inline 关键字先前用于最初为该命名空间声明命名空间名称的命名空间定义时，才可以在扩展命名空间的命名空间定义上使用 inline 关键字。

- 6 命名命名空间定义中的可选 attribute-specifier-seq 归所定义或扩展的命名空间所有。

- 7 内联命名空间的成员在大多数方面都可以像封闭命名空间的成员一样使用。具体来说，每当其中一个被添加到该集合时，内联命名空间及其封闭命名空间都会被添加到用于参数相关查找（3.4.2）的关联命名空间集中，并且命名内联命名空间的 using-directive（7.3.4）会被隐式插入到封闭命名空间中，如同未命名命名空间（7.3.1.1）一样。此外，内联命名空间的每个成员随后都可以像封闭命名空间的成员一样被部分特例化（14.5.5）、显式实例化（14.7.2）或显式特例化（14.7.3）。最后，通过显式限定（3.4.3.2）在封闭命名空间中查找名称时，将包括 using-directive 引入的内联命名空间的成员，即使封闭命名空间中有该名称的声明。

- 8 这些属性具有传递性：如果命名空间 N 包含内联命名空间 M，而 M 又包含内联命名空间 O，则 O 的成员可以像 M 或 N 的成员一样使用。N 的内联命名空间集是 N 中所有内联命名空间的传递闭包。O 的封闭命名空间集是由封闭内联命名空间 O 的最内层非内联命名空间以及中间的任何内联命名空间组成的命名空间集合。

- 9 带有封闭命名空间说明符 E、标识符 I 和命名空间体 B 的嵌套命名空间定义等效于

```
namespace E { namespace I { B } }
```

[示例：
namespace A::B::C {
 int i;
 }
]

上述内容具有与以下相同的效果：

```
namespace A {
 namespace B {
 namespace C {
     int i;
 }
 }
}
— 示例结束]

## 7.3.1.1 未命名命名空间 [namespace.unnamed]

- 1 未命名命名空间定义的行为就好像它被替换为

```
inline namespace unique { /* empty body */ }
using namespace unique;
namespace unique { namespace-body }
```

其中，inline 出现当且仅当它出现在未命名命名空间定义中，并且翻译单元中所有 unique 的出现都被替换为相同的标识符，且该标识符与翻译单元中的所有其他标识符不同。未命名命名空间定义中的可选 attribute-specifier-seq 归 unique 所有。[示例：

```
namespace { int i; } // unique::i
void f() { i++; } // unique::i++
```

```
namespace A {
    namespace {
        int i; // A::unique::i
        int j; // A::unique::j
    }
    void g() { i++; } // A::unique::i++
}
```

```
using namespace A;
void h() {
    i++; // error: unique::i or A::unique::i
    A::i++; // A::unique::i
    j++; // A::unique::j
}
```

— 示例结束]

## 7.3.1.2 命名空间成员定义 [namespace.memdef]

- 1 命名空间 N 中的声明（嵌套作用域中的声明除外），如果其 declarator-id 是 unqualified-id（8.3），或者其 class-head-name（第 9 章）或 enum-head-name（7.2）是标识符，或者其 elaborated-type-specifier 是 class-key attribute-specifier-seqopt identifier（7.1.7.3）的形式，或者它是 opaque-enum-declaration，则声明（或重新声明）其 unqualified-id 或标识符作为 N 的成员。[注：模板的显式实例化（14.7.2）或显式特例化（14.7.3）不引入名称，因此如果主模板在内联命名空间中声明，则可以使用 unqualified-id 在封闭命名空间集的成员中声明它。—— 结束注] [示例：

```
namespace X {
    void f() { /* ... */ } // OK: introduces X::f()
}

namespace M {
    void g(); // OK: introduces X::M::g()
}
using M::g;
void g(); // error: conflicts with X::M::g()
]
— 示例结束]

已命名命名空间的成员也可以在该命名空间之外通过对正在定义的名称进行显式限定（3.4.3.2）来定义，前提是正在定义的实体已经在该命名空间中声明，并且定义出现在封闭声明命名空间的命名空间中的声明点之后。

[示例：
namespace Q {
    namespace V {
        void f();
    }
    void V::f() { /* ... */ } // OK
    void V::g() { /* ... */ } // error: g() is not yet a member of V
    namespace V {
        void g();
    }
}
namespace R {
    void Q::V::g() { /* ... */ } // error: R doesn't enclose Q
}
— 示例结束]

如果非局部类中的友元声明首次声明一个类、函数、类模板或函数模板(97)，则该友元是最内层封闭命名空间的成员。友元声明本身不会使名称对非限定查找（3.4.1）或限定查找（3.4.3）可见。[注：如果在命名空间作用域（在授予友元的类定义之前或之后）提供匹配的声明，则该名称将在其命名空间中可见。—— 结束注] 如果调用友元函数或函数模板，其名称可以通过考虑与函数参数类型关联的命名空间和类中的函数的名称查找来找到（3.4.2）。如果友元声明中的名称既不是限定名称也不是 template-id，并且该声明是函数或 elaborated-type-specifier，则用于确定实体是否已被先前声明的查找不得考虑最内层封闭命名空间之外的任何作用域。[注：友元声明的其他形式不能声明最内层封闭命名空间的新成员，因此遵循通常的查找规则。—— 结束注] [示例：

```
// Assume f and g have not yet been declared.
void h(int);
template <class T> void f2(T);
namespace A {
    class X {
        friend void f(X); // A::f(X) is a friend
    }
    class Y {
        friend void g(); // A::g is a friend
        friend void h(int); // A::h is a friend
        friend void f2<>(int); // :h not considered
    }; // :f2<>(int) is a friend
}
// A::f, A::g and A::h are not visible here
X x;
void g() { f(x); } // definition of A::g
void f(X) { /* ... */ } // definition of A::f
```

(97) 这意味着类或函数的名称是非限定的。

```
void h(int) { /* ... */ } // definition of A::h
// A::f, A::g and A::h are visible here and known to be friends
}
```

```
using A::x;
void h() {
A::f(x);
A::X::f(x); // error: f is not a member of A::X
A::X::Y::g(); // error: g is not a member of A::X::Y
}
```

## 7.3.2 命名空间别名

- 1 命名空间别名定义根据以下语法为命名空间声明一个替代名称：

```
namespace-alias:
    identifier
namespace-alias-definition:
    namespace identifier = qualified-namespace-specifier ;
qualified-namespace-specifier:
    nested-name-specifier_opt namespace-name
```

- 2 命名空间别名定义中的标识符是 qualified-namespace-specifier 所表示的命名空间名称的同义词，并成为命名空间别名。[注：在命名空间别名定义中查找命名空间名称时，仅考虑命名空间名称，参见 3.4.6。—— 结束注]

- 3 在声明区域中，命名空间别名定义可以用于重新定义在该声明区域中声明的命名空间别名，使其仅引用其已经引用的命名空间。[示例：以下声明格式正确：

```
namespace Company_with_very_long_name { /* ... */ }
namespace CWLN = Company_with_very_long_name;
namespace CWLN = Company_with_very_long_name; // OK: duplicate
namespace CWLN = CWLN;
```

## 7.3.3 using 声明

```
using-declaration:
    using declarator-list ;
using-declarator-list:
    using-declarator ...opt
    using-declarator-list , using-declarator ...opt
using-declarator:
    typename_opt nested-name-specifier unqualified-id
```

- 1 using 声明中的每个 using-declaration 98) 将一组声明引入 using-declaration 出现的声明区域。using-declarator 引入的声明集是通过对 using-declarator 中的名称执行限定名称查找（3.4.3, 10.2）找到的，排除如下所述被隐藏的函数。如果 using-declarator 不命名构造函数，则 unqualified-id 在 using-declaration 出现的声明区域中作为每个声明的同义词被声明

98) 带有多个 using-declarator 的 using-declaration 等效于一系列每个带有一个 using-declarator 的相应 using-declarations。

