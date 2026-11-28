
## 9. 命名空间

C# 程序使用命名空间进行组织。命名空间既用作程序的“内部”组织系统，也用作“外部”组织系统——一种向其他程序公开程序元素的方式。

提供了 using 指令（§9.4）以便于使用命名空间。

> ■ 比尔·瓦格纳 阅读此内容时请记住，命名空间是一种逻辑组织：多个命名空间可以，并且通常确实出现在一个程序集中，而单个命名空间可以在许多不同的程序集中声明。

### 9.1 编译单元

编译单元定义源文件的总体结构。编译单元由零个或多个 using 指令、随后是零个或多个全局特性、随后是零个或多个命名空间成员声明组成。

```
compilation-unit:
    extern-alias-directives_opt using-directives_opt global-attributes_opt
    namespace-member-declarations_opt
```

C# 程序由一个或多个编译单元组成，每个编译单元包含在单独的源文件中。编译 C# 程序时，所有编译单元将一起处理。因此，编译单元可以相互依赖，可能以循环方式依赖。

> ■ 克里斯·塞尔斯 仅凭这一特性，C# 使用起来就比 C 或 C++ 容易大约十倍。

编译单元的 using 指令影响该编译单元的全局特性和命名空间成员声明，但对其他编译单元没有影响。

> **乔恩·斯凯特** 大多数时候，我都觉得我喜欢这个特性——但偶尔，当我想快速写个程序来测试几行代码时，我宁愿不必导入一堆命名空间。知道如果存在“项目级” using 指令（类似程序集引用），在另一个现实中会产生什么效果，那将很有趣。

> **埃里克·利佩特** 乔恩的观点很有道理：编写任何 C# 程序所需的“仪式感”如果程序非常短，则不成比例地大。虽然 C# 并非旨在成为一种“脚本”语言，但一行程序实际上只有一行（例如在 JScript 中）这一特性还是很不错的。

编译单元的全局特性（§17）允许为目标程序集和模块指定特性。程序集和模块充当类型的物理容器。一个程序集可以由多个物理上分离的模块组成。

程序中每个编译单元的命名空间成员声明都会向名为全局命名空间的单个声明空间贡献成员。例如：

```
File A.cs:
class A {}
```

```
File B.cs:
class B {}
```

这两个编译单元都贡献到同一个全局命名空间——在此示例中，声明了两个完全限定名为 A 和 B 的类。由于两个编译单元都贡献到同一个声明空间，如果每个编译单元都包含同名成员的声明，那将是一个错误。

### 9.2 命名空间声明

命名空间声明由关键字 namespace、随后的命名空间名称和主体组成，可选地后跟一个分号。

```
namespace-declaration:
namespace qualified-identifier namespace-body ;opt
```

```
qualified-identifier:
    identifier
    qualified-identifier . identifier
```

```
namespace-body:
    { extern-alias-directives_opt using-directives_opt namespace-member-declarations_opt }
```

命名空间声明可以作为编译单元中的顶级声明出现，也可以作为另一个命名空间声明中的成员声明出现。当命名空间声明作为编译单元中的顶级声明出现时，该命名空间成为全局命名空间的成员。当命名空间声明出现在另一个命名空间声明内部时，内部命名空间成为外部命名空间的成员。无论哪种情况，命名空间的名称在包含它的命名空间中必须是唯一的。

命名空间是隐式 public 的，命名空间声明不能包含任何访问修饰符。

在命名空间主体中，可选的 using 指令导入其他命名空间和类型的名称，允许直接引用它们，而无需通过限定名称。可选的命名空间成员声明向命名空间的声明空间贡献成员。请注意，所有 using 指令必须出现在任何成员声明之前。

命名空间声明的 qualified-identifier 可以是单个标识符，也可以是由 "." 标记分隔的一组标识符。后一种形式允许程序在不在词法上嵌套多个命名空间声明的情况下定义嵌套命名空间。例如，

```
namespace N1.N2
{
    class A {}
    class B {}
}
```

在语义上等同于

```
namespace N1
{
    namespace N2
    {
        class A {}
        class B {}
    }
}
```

命名空间是开放式的，两个具有相同完全限定名的命名空间声明会贡献到同一个声明空间（§3.3）。在示例中

```
namespace N1.N2
{
    class A { }
}
namespace N1.N2
{
    class B { }
}
```

这两个命名空间声明贡献到同一个声明空间——在此示例中，声明了两个完全限定名为 N1.N2.A 和 N1.N2.B 的类。由于两个声明贡献到同一个声明空间，如果每个声明都包含同名成员的声明，那将是一个错误。

### 9.3 外部别名

extern-alias 指令引入一个作为命名空间别名的标识符。被别名命名空间的规范位于程序源代码之外，并且也适用于被别名命名空间的嵌套命名空间。

```
extern-aliases-directives:
extern-alias-directive
extern-aliases-directive extern-alias-directive

extern-alias-directive:
extern alias identifier ;
```

extern-alias 指令的作用域扩展到其直接包含的编译单元或命名空间主体的 using 指令、全局特性和命名空间成员声明。

在包含 extern-alias 指令的编译单元或命名空间主体中，可以使用 extern-alias 指令引入的标识符来引用被别名的命名空间。如果标识符是单词 global，则是编译时错误。

extern-alias 指令使别名在特定的编译单元或命名空间主体中可用，但它不会向底层声明空间贡献任何新成员。换句话说，extern-alias 指令不是传递的，而仅影响其出现所在的编译单元或命名空间主体。

以下程序声明并使用两个外部别名 X 和 Y，每个别名都代表不同命名空间层次结构的根：

```
extern alias X;
extern alias Y;

class Test
{
    X::N.A a;
    X::N.B b1;
    Y::N.B b2;
    Y::N.C c;
}
```

该程序声明了外部别名 X 和 Y 的存在，但别名的实际定义位于程序之外。现在可以引用同名的 N.B 类，作为 X.N.B 和 Y.N.B，或者使用命名空间别名限定符 X::N.B 和 Y::N.B。如果程序声明了没有外部定义的外部别名，则会发生错误。

### 9.4 Using 指令

Using 指令有助于使用在其他命名空间中定义的命名空间和类型。Using 指令影响 namespace-or-type-names（§3.8）和 simple-names（§7.6.2）的名称解析过程，但与声明不同，using 指令不会向其使用所在的编译单元或命名空间的底层声明空间贡献新成员。

```
using-directives:
    using-directive
    using-directives using-directive
```

```
using-directive:
    using-alias-directive
    using-namespace-directive
```

using-alias 指令（§9.4.1）为命名空间或类型引入别名。

using-namespace 指令（§9.4.2）导入命名空间的类型成员。

using 指令的作用域扩展到其直接包含的编译单元或命名空间主体的命名空间成员声明。using 指令的作用域特别不包括其同级 using 指令。因此，同级 using 指令互不影响，它们编写的顺序无关紧要。
