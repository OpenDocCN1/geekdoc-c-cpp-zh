

—end example]

8 对于给定的一组模板实参，如果实例化的模板特化通过 qualified-id 或类成员访问表达式引用当前实例化的成员，则 qualified-id 或类成员访问表达式中的名称在模板实例化上下文中进行查找。如果此查找结果与模板定义上下文中的名称查找结果不同，则名称查找存在歧义。

```
[Example:
struct A {
  int m;
};
struct B {
  int m;
};
template<typename T>
struct C : A, T {
  int f() { return m->m; } // finds A::m in the template definition context
  int g() { return m; }    // finds A::m in the template definition context
};
template int C<>::f();     // error: finds both A::m and B::m
template int C<>::g();     // OK, transformation to class member access syntax
                            // does not occur in the template definition context; see 9.2.2
—end example]
```

9 如果类型属于以下情形之一，则该类型为依赖类型：

- (9.1) — 模板形参，
- (9.2) — 未知特化的成员，
- (9.3) — 是当前实例化的依赖成员的嵌套类或枚举，
- (9.4) — cv-限定类型，且其去 cv 限定后的类型为依赖类型，
- (9.5) — 由任意依赖类型构造的复合类型，
- (9.6) — 元素类型为依赖类型或其边界（如果有）为值依赖的数组类型，
- (9.7) — simple-template-id，其中模板名称为模板形参，或任何模板实参为依赖类型，或为类型依赖或值依赖的表达式，或为参数包展开 [Note: 这包括在未提供模板实参列表的情况下使用的类模板的注入类名称（第 9 章）。— end note]，或
- (9.8) — 由 decltype(expression) 表示，其中 expression 为类型依赖（14.6.2.2）。

10 [Note: 由于 typedef 不会引入新类型，而只是引用其他类型，因此指向当前实例化成员 typedef 的名称仅在其引用的类型为依赖类型时才为依赖名称。— end note]

## 14.6.2.2 类型依赖表达式 [temp.dep.expr]

1 除下文所述情况外，如果任何子表达式为类型依赖，则该表达式为类型依赖。

2 如果封闭成员函数的类类型为依赖类型（14.6.2.1），则 this 为类型依赖。

3 如果 id-expression 包含以下内容之一，则该 id-expression 为类型依赖：

- (3.1) — 通过名称查找与一个或多个使用依赖类型声明的声明相关联的标识符，
- (3.2) — 通过名称查找与使用包含占位符类型（7.1.7.4）的类型声明的非类型模板形参相关联的标识符，
- (3.3) — 通过名称查找与当前实例化的一个或多个成员函数声明相关联的标识符，这些成员函数的返回类型包含占位符类型，
- (3.4) — 通过名称查找与分解声明（8.5）相关联的标识符，其花括号或等号初始化器为类型依赖，
- (3.5) — 标识符 `__func__`（8.4.1），其中任何封闭函数为模板、类模板的成员或泛型 lambda，
- (3.6) — 依赖的 template-id，
- (3.7) — 指定依赖类型的 conversion-function-id，或
- (3.8) — 命名未知特化成员的 nested-name-specifier 或 qualified-id；

或者如果它命名当前实例化的依赖成员，且该成员为某个 T 的“未知边界的 T 数组”类型的静态数据成员（14.5.1.3）。以下形式的表达式仅在 *类型-id*、*简单类型说明符* 或 *新类型-id* 指定的类型为依赖类型时才为类型依赖，即使任何子表达式为类型依赖：

```
simple-type-specifier ( expression-list_opt )
::opt new new-placement_opt new-type-id new-initializer_opt
::opt new new-placement_opt ( type-id ) new-initializer_opt
dynamic_cast < type-id > ( expression )
static_cast < type-id > ( expression )
const_cast < type-id > ( expression )
reinterpret_cast < type-id > ( expression )
( type-id ) cast-expression
```

4 以下形式的表达式永远不是类型依赖（因为表达式的类型不可能为依赖类型）：

- literal
- postfix-expression . pseudo-destructor-name
- postfix-expression -> pseudo-destructor-name
- sizeof unary-expression
- sizeof ( type-id )
- sizeof ... ( identifier )
- alignof ( type-id )
- typeid ( expression )
- typeid ( type-id )
- ::opt delete cast-expression
- ::opt delete [ ] cast-expression
- throw assignment-expression_opt
- noexcept ( expression )

> [Note: 有关标准库宏 offsetof，参见 18.2。— end note]

5 如果类成员访问表达式（5.2.5）引用当前实例化的成员且被引用成员的类型为依赖类型，或者该类成员访问表达式引用未知特化的成员，则该表达式为类型依赖。[Note: 对于 x.y 或 xp->y 形式的表达式，表达式的类型通常是 x 的类（或 xp 指向的类）中成员 y 的类型。但是，如果 x 或 xp 引用的依赖类型不是当前实例化，则 y 的类型始终为依赖类型。如果 x 或 xp 引用非依赖类型或引用当前实例化，则 y 的类型为类成员访问表达式的类型。— end note]

6 如果任何元素为类型依赖或为参数包展开，则 braced-init-list 为类型依赖。

7 折叠表达式为类型依赖。

## 14.6.2.3 值依赖表达式

1 除下文所述情况外，在需要常量表达式的上下文中使用的表达式，如果任何子表达式为值依赖，则该表达式为值依赖。

2 如果 id-expression 满足以下条件之一，则该 id-expression 为值依赖：

- (2.1) — 它为类型依赖，
- (2.2) — 它是非类型模板形参的名称，
- (2.3) — 它命名当前实例化的依赖成员静态数据成员，且未在成员声明符中初始化，
- (2.4) — 它命名当前实例化的依赖成员静态成员函数，或
- (2.5) — 它是具有字面类型的常量，并使用值依赖表达式进行初始化。

以下形式的表达式，如果 unary-expression 或 expression 为类型依赖，或 type-id 为依赖类型，则为值依赖：

```
sizeof unary-expression
sizeof ( type-id )
typeid ( expression )
typeid ( type-id )
alignof ( type-id )
noexcept ( expression )
```

> [Note: 有关标准库宏 offsetof，参见 18.2。— end note]

3 以下形式的表达式，如果 type-id 或 simple-type-specifier 为依赖类型，或 expression 或 cast-expression 为值依赖，则该表达式为值依赖：

```
simple-type-specifier ( expression-list_opt )
static_cast < type-id > ( expression )
const_cast < type-id > ( expression )
reinterpret_cast < type-id > ( expression )
( type-id ) cast-expression
```

4 以下形式的表达式为值依赖：

```
sizeof ... ( identifier )
fold-expression
```

5 形式为 &qualified-id 的表达式，如果 qualified-id 命名当前实例化的依赖成员，则该表达式为值依赖。如果对 cast-expression 作为核心常量表达式（5.20）的求值成功，且求结果引用的是具有静态或线程存储期的对象或成员函数的模板化实体，则形式为 &cast-expression 的表达式也为值依赖。

## 14.6.2.4 依赖模板实参

1 如果类型模板实参指定的类型为依赖类型，则该类型模板实参为依赖实参。

2 如果非类型模板实参的类型为依赖类型，或其指定的常量表达式为值依赖，则该非类型模板实参为依赖实参。

3 此外，如果对应的非类型模板形参为引用类型或指针类型，且模板实参指向或指定当前实例化的成员或依赖类型的成员，则非类型模板实参为依赖实参。

4 如果模板模板实参命名模板形参，或是引用未知特化成员的 qualified-id，则该模板模板实参为依赖实参。

