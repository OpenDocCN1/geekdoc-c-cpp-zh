

在这些情况下，会对每个候选项执行有限的编译时检查，以查看其中是否有任何一项可能在运行时适用。此检查包含以下步骤：

- 部分类型推断：任何不直接或间接依赖于 dynamic 类型参数的类型参数，均使用 §7.5.2 的规则进行推断。其余类型参数为未知。

- 部分适用性检查：适用性按照 §7.5.3.1 进行检查，但忽略类型未知的参数。

如果没有候选项通过此测试，则会发生编译时错误。

## 7.5.5 函数成员调用

本节描述在运行时调用特定函数成员时所发生的过程。假设绑定时过程已确定要调用的特定成员，可能通过对一组候选函数成员应用重载决议来实现。

为描述调用过程，函数成员分为两类：

- 静态函数成员。这些包括实例构造函数、静态方法、静态属性访问器和用户定义的运算符。静态函数成员始终是非虚拟的。

- 实例函数成员。这些包括实例方法、实例属性访问器和索引器访问器。实例函数成员可以是非虚拟的或虚拟的，并且始终在特定实例上调用。该实例由实例表达式计算得出，并在函数成员内作为 this 可访问（§7.6.7）。

函数成员调用的运行时处理包含以下步骤，其中 M 是函数成员，如果 M 是实例成员，则 E 是实例表达式：

- 如果 M 是静态函数成员：
  - 参数列表按照 §7.5.1 中所述进行求值。
  - 调用 M。

- 如果 M 是在值类型中声明的实例函数成员：
  - 对 E 求值。如果此求值导致异常，则不再执行后续步骤。
  - 如果 E 不被归类为变量，则创建一个 E 类型的临时局部变量，并将 E 的值赋给该变量。随后将 E 重新归类为对该临时局部变量的引用。该临时变量在 M 内作为 this 可访问，但不能以其他方式访问。因此，只有当 E 是真正的变量时，调用者才能观察到 M 对 this 所做的更改。

> ERIC LIPPERT
> 这一点说明了可变性与按值复制语义结合可能导致问题的又一种方式。例如，构造函数运行后，readonly 字段不被归类为变量。因此，尝试调用会修改值类型 readonly 字段内容的方法会成功，但实际上会修改一个副本！应通过完全避免可变值类型来避免这些问题。

- 参数列表按照 §7.5.1 中所述进行求值。

- 调用 M。E 引用的变量变为 this 引用的变量。

- 如果 M 是在引用类型中声明的实例函数成员：
  - 对 E 求值。如果此求值导致异常，则不再执行后续步骤。
  - 参数列表按照 §7.5.1 中所述进行求值。
  - 如果 E 的类型是值类型，则执行装箱转换（§4.3.1）将 E 转换为 object 类型，并且在后续步骤中 E 被视为 object 类型。在这种情况下，M 只能是 System.Object 的成员。
  - 检查 E 的值是否有效。如果 E 的值为 null，则抛出 System.NullReferenceException 并且不再执行后续步骤。
  - 确定要调用的函数成员实现：
    - 如果 E 的绑定时类型是接口，则要调用的函数成员是由 E 引用的实例的运行时类型提供的 M 的实现。此函数成员通过应用接口映射规则（§13.4.4）来确定，以确定由 E 引用的实例的运行时类型提供的 M 的实现。
    - 否则，如果 M 是虚拟函数成员，则要调用的函数成员是由 E 引用的实例的运行时类型提供的 M 的实现。此函数成员通过应用确定 M 相对于 E 引用的实例的运行时类型的最派生实现的规则（§10.6.3）来确定。
    - 否则，M 是非虚拟函数成员，要调用的函数成员是 M 本身。
  - 调用上述步骤中确定的函数成员实现。E 引用的对象变为 this 引用的对象。

### 7.5.5.1 对装箱实例的调用

在以下情况下，可以通过值类型的装箱实例调用在该值类型中实现的函数成员：

- 当函数成员是从 object 类型继承的方法的重写，并且通过 object 类型的实例表达式调用时。
- 当函数成员是接口函数成员的实现，并且通过接口类型的实例表达式调用时。
- 当函数成员通过委托调用时。

在这些情况下，装箱实例被视为包含一个值类型的变量，该变量在函数成员调用中成为 this 引用的变量。特别是，当通过装箱实例调用函数成员时，该函数成员可以修改装箱实例中包含的值。

## 7.6 主要表达式

主要表达式包括最简单形式的表达式。

- primary-expression:
- primary-no-array-creation-expression
- array-creation-expression
- primary-no-array-creation-expression:
- literal
- simple-name
- parenthesized-expression
- member-access
- invocation-expression
- element-access
- this-access
- base-access
- post-increment-expression
- post-decrement-expression
- object-creation-expression
- delegate-creation-expression
- anonymous-object-creation-expression
- typeof-expression
- checked-expression
- unchecked-expression
- default-value-expression
- anonymous-method-expression

主要表达式分为 array-creation-expressions 和 primary-no-array-creation-expressions。以这种方式处理 array-creation-expression，而不是将其与其他简单表达式形式一起列出，使语法能够禁止可能令人困惑的代码，例如

```
object o = new int[3][1];
```

否则将被解释为

```
object o = (new int[3])[1];
```

### 7.6.1 文本

由文本（§2.4.4）组成的 primary-expression 被归类为值。

### 7.6.2 简单名称

simple-name 由一个标识符组成，后面可选地跟随一个类型参数列表：

```
simple-name:
 identifier type-argument-list_opt
```

simple-name 可以是形式 I 或形式 I<A1, ..., AN>，其中 I 是单个标识符，<A1, ..., AN> 是可选的类型参数列表。当未指定类型参数列表时，将 k 视为零。simple-name 的求值和分类如下：

- 如果 k 为零且 simple-name 出现在块内，并且块（或封闭块）的局部变量声明空间（§3.3）包含名为 I 的局部变量、参数或常量，则 simple-name 引用该局部变量、参数或常量，并被归类为变量或值。

> VLADIMIR RESHETNIKOV 如果 simple-name 出现在构造函数初始化器内并与包含构造函数的参数名匹配，则此规则也适用。

- 如果 k 为零且 simple-name 出现在泛型方法声明的主体内，并且该声明包含名为 I 的类型参数，则 simple-name 引用该类型参数。

> VLADIMIR RESHETNIKOV 此条件最终总会导致编译时错误。

