

指当前实例化或其非依赖基类的至少一个成员。[ 注：如果未找到此类成员，且当前实例化有任何依赖基类，则该 id-expression 是未知特化的成员；参见下文。— 结束注 ]

```
[Example:
template <class T> class A {
 static const int i = 5;
 int n1[i]; // i refers to a member of the current instantiation
 int n2[n1->i]; // i refers to a member of the current instantiation
 int n3[A<>::i]; // A<T>::i refers to a member of the current instantiation
 int f();
};

template <class T> int A<T>::f() {
 return i; // i refers to a member of the current instantiation
}
end example]
```

- 5 如果名称满足以下条件，则它是未知特化的成员：
  - 限定 ID，其嵌套名称说明符指定的依赖类型不是当前实例化。
  - 限定 ID，其嵌套名称说明符指向当前实例化，当前实例化至少有一个依赖基类，且对该限定 ID 的名称查找未找到当前实例化或其非依赖基类的任何成员。
  - 表示类成员访问表达式 (5.2.5) 中成员的 id-expression，其中满足以下任一条件：
    - 对象表达式的类型是当前实例化，当前实例化至少有一个依赖基类，且对该 id-expression 的名称查找未找到当前实例化或其非依赖基类的成员；或
    - 对象表达式的类型是依赖的且不是当前实例化。

- 6 如果嵌套名称说明符指向当前实例化的限定 ID 既不是当前实例化的成员也不是未知特化的成员，则程序格式错误，即使包含该限定 ID 的模板未被实例化；不需要诊断。同样，如果类成员访问表达式中的 id-expression（其对象表达式的类型是当前实例化）既不指向当前实例化的成员也不指向未知特化的成员，则程序格式错误，即使包含该成员访问表达式的模板未被实例化；不需要诊断。[ 示例：

```
template <class T> class A {
typedef int type;
void f() {
 A<T>::i; // OK: refers to a member of the current instantiation
 typename A<T>::other j; // error: neither a member of the current instantiation nor
 // a member of an unknown specialization
};
end example]
```

- 7 如果针对给定的一组模板参数，实例化了模板的一个特化，该特化通过限定 ID 或类成员访问表达式引用当前实例化的成员，则限定 ID 或类成员访问表达式中的名称在模板实例化上下文中进行查找。如果此次查找的结果与模板定义上下文中的名称查找结果不同，则名称查找存在歧义。[ 注：名称查找结果仅在当前实例化的成员在当前实例化的非依赖基类中被找到，且同名成员也由对当前实例化的依赖基类的替换引入时才会不同。— 结束注 ]

- 8 如果类型满足以下条件，则它是依赖类型：
  - 模板参数，
  - 未知特化的成员，
  - 是当前实例化成员的嵌套类或枚举，
  - cv 限定类型，且其 cv-非限定类型是依赖的，
  - 由任何依赖类型构造的复合类型，
  - 由任何依赖类型构造的数组类型，或其大小由值依赖的常量表达式指定，
  - simple-template-id，其中模板名称是模板参数，或任何模板参数是依赖类型，或是类型依赖或值依赖的表达式，或
  - 由 decltype(expression) 表示，其中 expression 是类型依赖的（14.6.2.2）。

- 9 [ 注：因为 typedef 不引入新类型，而只是引用其他类型，所以指向当前实例化成员 typedef 的名称仅在其引用的类型是依赖类型时才是依赖的。— 结束注 ]

## 14.6.2.2 类型依赖表达式 [temp.dep.expr]

- 1 除下文所述外，如果任何子表达式是类型依赖的，则表达式是类型依赖的。

- 2 如果封闭成员函数的类类型是依赖的（14.6.2.1），则 this 是类型依赖的。

- 3 如果 id-expression 包含以下内容，则它是类型依赖的：
  - 由名称查找与一个或多个使用依赖类型声明的声明相关联的标识符，
  - 依赖的 template-id，
  - 指定依赖类型的 conversion-function-id，或
  - 命名未知特化成员的 nested-name-specifier 或 qualified-id；
  或如果它命名当前实例化的静态数据成员，该成员的类型为“对 T 的未知边界的数组”（14.5.1.3）。以下形式的表达式仅在 type-id、simple-type-specifier 或 new-type-id 指定的类型是依赖类型时才是类型依赖的，即使任何子表达式是类型依赖的：
  - simple-type-specifier ( expression-list_opt )
  - ::opt new new-placement_opt new-type-id new-initializer_opt
  - ::opt new new-placement_opt ( type-id ) new-initializer_opt
  - dynamic_cast < type-id > ( expression )
  - const_cast < type-id > ( expression )
  - static_cast < type-id > ( expression )
  - reinterpret_cast < type-id > ( expression )
  - ( type-id ) cast-expression

- 4 以下形式的表达式永远不是类型依赖的（因为表达式的类型不能是依赖类型）：
  - literal
  - postfix-expression . pseudo-destructor-name
  - postfix-expression -> pseudo-destructor-name
  - sizeof unary-expression
  - sizeof ( type-id )
  - sizeof ... ( identifier )
  - alignof ( type-id )
  - typeid ( expression )
  - typeid ( type-id )
  - :: delete cast-expression
  - :: opt delete [ ] cast-expression
  - throw assignment-expression_opt
  - noexcept ( expression )

> [注：有关标准库宏 offsetof，参见 18.2。— 结束注]

- 5 如果类成员访问表达式 (5.2.5) 引用当前实例化的成员且被引用成员的类型是依赖类型，或者该类成员访问表达式引用未知特化的成员，则它是类型依赖的。[注：在 x.y 或 xp->y 形式的表达式中，表达式的类型通常是 x 的类（或 xp 指向的类）中成员 y 的类型。但是，如果 x 或 xp 指向不是当前实例化的依赖类型，则 y 的类型始终是依赖类型。如果 x 或 xp 指向非依赖类型或指向当前实例化，则 y 的类型是类成员访问表达式的类型。— 结束注]

## 14.6.2.3 值依赖表达式

- 1 除下文所述外，如果任何子表达式是值依赖的，则常量表达式是值依赖的。

- 2 如果标识符满足以下条件，则它是值依赖的：
  - 使用依赖类型声明的名称，
  - 非类型模板参数的名称，
  - 具有字面类型的常量，且由值依赖的表达式初始化。

以下形式的表达式如果 unary-expression 或 expression 是类型依赖的，或 type-id 是依赖类型，则它们是值依赖的：
  - sizeof unary-expression
  - sizeof ( type-id )
  - typeid ( expression )
  - typeid ( type-id )
  - alignof ( type-id )
  - noexcept ( expression )

> [注：有关标准库宏 offsetof，参见 18.2。— 结束注]

- 3 以下形式的表达式如果 type-id 或 simple-type-specifier 是依赖类型，或 expression 或 cast-expression 是值依赖的，则它们是值依赖的：
  - simple-type-specifier ( expression-list_opt )
  - static_cast < type-id > ( expression )
  - const_cast < type-id > ( expression )
  - reinterpret_cast < type-id > ( expression )
  - ( type-id ) cast-expression

- 4 以下形式的表达式是值依赖的：

