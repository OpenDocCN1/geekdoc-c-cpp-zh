

{
    public void G() {}
}
class C: B
{
    public override void F() {
        // Actual implementation of F
    }
}

抽象类 A 引入了一个抽象方法 F。类 B 引入了一个额外的方法 G，但由于它没有提供 F 的实现，B 也必须声明为抽象类。类 C 重写了 F 并提供了实际实现。由于 C 中没有抽象成员，C 可以是非抽象的（但不是必须的）。

### 10. Classes

### 10. 类

### 10.1.1.2 Sealed Classes

### 10.1.1.2 密封类

The sealed modifier is used to prevent derivation from a class. A compile-time error occurs if a sealed class is specified as the base class of another class.

密封修饰符用于防止从类进行派生。如果将密封类指定为另一个类的基类，则会发生编译时错误。

A sealed class cannot also be an abstract class.

密封类也不能是抽象类。

The sealed modifier is primarily used to prevent unintended derivation, but it also enables certain runtime optimizations. In particular, because a sealed class is known to never have any derived classes, it is possible to transform virtual function member invocations on sealed class instances into nonvirtual invocations.

密封修饰符主要用于防止意外派生，但它还能启用某些运行时优化。特别是，由于已知密封类永远不会有任何派生类，因此可以将对密封类实例的虚函数成员调用转换为非虚调用。

> **JON SKEET** The choice to make classes unsealed (but methods nonvirtual) by default has always been a hotly disputed one. I agree with the maxim “Design for inheritance or prohibit it,” but there are arguments both ways. The odd point is how powerful a default is: Even though I usually _choose_ to seal classes if I think about it, it’s all too easy to ignore the choice entirely. It obviously doesn’t affect what can be expressed, but I’m certain it affects the code that is actually produced.

> **乔恩·斯基特** 将类默认设置为非密封（但方法非虚拟）的选择一直是一个备受争议的问题。我同意“为继承设计或禁止继承”的格言，但双方都有论据。奇怪的是默认值的力量：即使我通常会在考虑时选择密封类，但完全忽略这个选择也太容易了。它显然不影响可以表达的内容，但我确信它会影响实际生成的代码。

> **JESSE LIBERTY** I will take the risk of disagreeing with Jon.
>
> It is demonstrably false that you can accurately anticipate what will be needed even months in advance. Thus good programming practice would dictate letting your design emerge, building little or nothing before it is explicitly needed, and avoiding closing off avenues you believe you’ll never need.
>
> Sealed is a minefield laid down to state, “You’ll never need to go here.” I don’t think you can know that or should presume to try.

> **杰西·利伯蒂** 我冒着与乔恩意见相左的风险。
>
> 准确预测即使是几个月后会需要什么，这显然是错误的。因此，良好的编程实践应当规定让设计自然涌现，在明确需要之前几乎不构建任何东西，并避免关闭你认为永远不需要的途径。
>
> 密封是一片雷区，用来声明“你永远不需要去这里”。我认为你无法知道这一点，也不应该自以为能尝试。

### 10.1.1.3 Static Classes

### 10.1.1.3 静态类

The static modifier is used to mark the class being declared as a static class. A static class cannot be instantiated, cannot be used as a type, and can contain only static members. Only a static class can contain declarations of extension methods (§10.6.9).

static 修饰符用于将正在声明的类标记为静态类。静态类不能被实例化，不能用作类型，并且只能包含静态成员。只有静态类可以包含扩展方法声明（§10.6.9）。

A static class declaration is subject to the following restrictions:

静态类声明受以下限制：

- A static class may not include a sealed or abstract modifier. Note, however, that since a static class cannot be instantiated or derived from, it behaves as if it was both sealed and abstract.

- 静态类不能包含 sealed 或 abstract 修饰符。但是请注意，由于静态类不能被实例化或派生，它的行为就像同时是 sealed 和 abstract 一样。

- A static class may not include a class-base specification (§10.1.4) and cannot explicitly specify a base class or a list of implemented interfaces. A static class implicitly inherits from type object.

- 静态类不能包含类基规范（§10.1.4），也不能显式指定基类或实现的接口列表。静态类隐式继承自类型 object。

- A static class can only contain static members (§10.3.7). Note that constants and nested types are classified as static members.

- 静态类只能包含静态成员（§10.3.7）。请注意，常量和嵌套类型被归类为静态成员。

- A static class cannot have members with protected or protected internal declared accessibility.

- 静态类不能具有 protected 或 protected internal 声明可访问性的成员。

It is a compile-time error to violate any of these restrictions.

违反这些限制中的任何一项都是编译时错误。

A static class has no instance constructors. It is not possible to declare an instance constructor in a static class, and no default instance constructor (§10.11.4) is provided for a static class.

静态类没有实例构造函数。在静态类中不可能声明实例构造函数，并且静态类不提供默认实例构造函数（§10.11.4）。

The members of a static class are not automatically static, and the member declarations must explicitly include a static modifier (except for constants and nested types). When a class is nested within a static outer class, the nested class is not a static class unless it explicitly includes a static modifier.

静态类的成员不会自动为静态，成员声明必须显式包含 static 修饰符（常量和嵌套类型除外）。当一个类嵌套在静态外部类中时，除非该嵌套类显式包含 static 修饰符，否则它不是静态类。

> MAREK SAFAR A sealed class with a private constructor had to be used to simulate static classes in C# 1.0. That is no longer needed, as static classes offer a more elegant way to express this intention, plus the benefit of many compiler checks for operations that are not allowed in a static context.

> 马雷克·萨法尔 在 C# 1.0 中，必须使用带有私有构造函数的密封类来模拟静态类。现在不再需要了，因为静态类提供了一种更优雅的方式来表达这一意图，并且还能获得许多编译器检查的好处，用于检查在静态上下文中不允许的操作。

### 10.1.1.3.1 Referencing Static Class Types

### 10.1.1.3.1 引用静态类类型

A namespace-or-type-name (§3.8) is permitted to reference a static class if

- The namespace-or-type-name is the T in a namespace-or-type-name of the form T.I, or

- The namespace-or-type-name is the T in a type-of-expression (§7.5.11) of the form typeof(T).

如果满足以下条件，命名空间或类型名称（§3.8）可以引用静态类：

- 该命名空间或类型名称是形式为 T.I 的命名空间或类型名称中的 T，或

- 该命名空间或类型名称是形式为 typeof(T) 的 typeof 表达式（§7.5.11）中的 T。

A primary-expression (§7.5) is permitted to reference a static class if

- The primary-expression is the E in a member-access (§7.5.4) of the form E.I.

如果满足以下条件，主表达式（§7.5）可以引用静态类：

- 该主表达式是形式为 E.I 的成员访问（§7.5.4）中的 E。

In any other context, it is a compile-time error to reference a static class. For example, it is an error for a static class to be used as a base class, a constituent type (§10.3.8) of a member, a generic type argument, or a type parameter constraint. Likewise, a static class cannot be used in an array type, a pointer type, a new expression, a cast expression, an is expression, as an expression, a sizeof expression, or a default value expression.

在任何其他上下文中，引用静态类都是编译时错误。例如，将静态类用作基类、成员的组成类型（§10.3.8）、泛型类型实参或类型形参约束都是错误。同样，静态类不能用于数组类型、指针类型、new 表达式、强制转换表达式、is 表达式、作为表达式、sizeof 表达式或默认值表达式。

### 10.1.2 partial Modifier

### 10.1.2 partial 修饰符

The partial modifier is used to indicate that this class-declaration is a partial type declaration. Multiple partial type declarations with the same name within an enclosing namespace or type declaration combine to form one type declaration, following the rules specified in §10.2.

partial 修饰符用于指示此类声明是一个部分类型声明。在封闭命名空间或类型声明中，同名的多个部分类型声明将按照 §10.2 指定的规则合并为一个类型声明。

Having the declaration of a class distributed over separate segments of program text can be useful if these segments are produced or maintained in different contexts. For instance, one part of a class declaration may be machine generated, whereas the other is authored manually. Textual separation of the two prevents updates by one from conflicting with updates by the other.

将类的声明分布在程序文本的独立段中可能很有用，如果这些段是在不同的上下文中生成或维护的。例如，类声明的一部分可能是机器生成的，而另一部分是手动编写的。两者的文本分离防止一方的更新与另一方的更新发生冲突。

> CHRIS SELLS I love partial classes' ability to split that part that's machine generated from the part that's human generated. Unfortunately, you can abuse partial classes by splitting a class across more than two files. As a reader of code, I find this practice extremely difficult to follow, and I strongly discourage it.

> 克里斯·塞尔斯 我喜欢部分类能够将机器生成的部分与手动编写的部分分开的能力。不幸的是，你可以通过将类拆分为超过两个文件来滥用部分类。作为代码读者，我发现这种做法极难跟随，并强烈不建议这样做。

### 10.1.3 Type Parameters

### 10.1.3 类型形参

A type parameter is a simple identifier that denotes a placeholder for a type argument supplied to create a constructed type. A type parameter is a formal placeholder for a type that will be supplied later. By contrast, a type argument (§4.4.1) is the actual type that is substituted for the type parameter when a constructed type is created.

类型形参是一个简单的标识符，表示用于创建构造类型的类型实参的占位符。类型形参是将来将提供的类型的正式占位符。相比之下，类型实参（§4.4.1）是在创建构造类型时替换类型形参的实际类型。

```
type-parameter-list:
 < type_parameters >

type-parameters:
 attributes_opt type_parameter
 type_parameters , attributes_opt type_parameter

type-parameter:
 identifier
```

Each type parameter in a class declaration defines a name in the declaration space (§3.3) of that class. Thus it cannot have the same name as another type parameter or a member declared in that class. A type parameter also cannot have the same name as the type itself.

类声明中的每个类型形参在该类的声明空间（§3.3）中定义一个名称。因此，它不能与该类中的另一个类型形参或声明的成员同名。类型形参也不能与类型本身同名。

### 10.1.4 Class Base Specification

### 10.1.4 类基规范

A class declaration may include a class-base specification, which defines the direct base class of the class and the interfaces (§13) directly implemented by the class.

类声明可以包含类基规范，该规范定义类的直接基类以及类直接实现的接口（§13）。

```
class-base:
    : class-type
    : interface-type-list
    : class-type , interface-type-list

interface-type-list:
    interface-type
    interface-type-list , interface-type
```

The base class specified in a class declaration can be a constructed class type (§4.4). A base class cannot be a type parameter on its own, although it can involve the type parameters that are in scope.

类声明中指定的基类可以是构造类类型（§4.4）。基类本身不能是类型形参，尽管它可以涉及作用域中的类型形参。

```
class Extend<V>: V {}    // Error: type parameter used as base class
```

> **BILL WAGNER** I wish this restriction could be removed. It would be a great way to create mixins. I realize it's a very difficult problem because V may contain any arbitrary methods and properties. Depending on any concrete type used for V in a closed generic type, Extend<V> may not compile.

> **比尔·瓦格纳** 我希望可以移除这一限制。这将是创建 mixin 的绝佳方式。我意识到这是一个非常困难的问题，因为 V 可能包含任意方法和属性。取决于在封闭泛型类型中用于 V 的任何具体类型，Extend<V> 可能无法编译。

### 10.1.4.1 Base Classes

### 10.1.4.1 基类

When a class-type is included in the class-base, it specifies the direct base class of the class being declared. If a class declaration has no class-base, or if the class-base lists only interface types, the direct base class is assumed to be object. A class inherits members from its direct base class, as described in §10.3.3.

当 class-type 包含在 class-base 中时，它指定正在声明的类的直接基类。如果类声明没有 class-base，或者 class-base 仅列出接口类型，则假定直接基类为 object。类从其直接基类继承成员，如 §10.3.3 中所述。

In the example

```
class A {}
class B: A {}
```

class A is said to be the direct base class of B, and B is said to be derived from A. Since A does not explicitly specify a direct base class, its direct base class is implicitly object.

在示例中

```
class A {}
class B: A {}
```

类 A 被称为 B 的直接基类，B 被称为从 A 派生。由于 A 没有显式指定直接基类，其直接基类隐式为 object。

For a constructed class type, if a base class is specified in the generic class declaration, the base class of the constructed type is obtained by substituting, for each type-parameter in

对于构造类类型，如果在泛型类声明中指定了基类，则构造类型的基类是通过替换每个类型形参来获得的。

