

- 在运算符声明上指定的特性可以应用于正在声明的运算符或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于运算符。存在 method attribute-target-specifier 表示特性应用于运算符；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在省略事件访问器的事件声明上指定的特性可以应用于正在声明的事件、关联字段（如果事件不是抽象的），或关联的 add 和 remove 方法。在没有 attribute-target-specifier 的情况下，特性应用于事件。存在 event attribute-target-specifier 表示特性应用于事件；存在 field attribute-target-specifier 表示特性应用于字段；存在 method attribute-target-specifier 表示特性应用于方法。

- 在属性或索引器声明的 get 访问器声明上指定的特性可以应用于关联方法或其返回值。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在属性或索引器声明的 set 访问器上指定的特性可以应用于关联方法或其唯一隐式参数。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 param attribute-target-specifier 表示特性应用于参数；存在 return attribute-target-specifier 表示特性应用于返回值。

- 在事件声明的 add 或 remove 访问器声明上指定的特性可以应用于关联方法或其唯一参数。在没有 attribute-target-specifier 的情况下，特性应用于方法。存在 method attribute-target-specifier 表示特性应用于方法；存在 param attribute-target-specifier 表示特性应用于参数；存在 return attribute-target-specifier 表示特性应用于返回值。

在其他上下文中，包含 attribute-target-specifier 是允许的但非必需的。例如，类声明可以包含或省略指定符 type：

```
[type: Author("Brian Kernighan")]
class Class1 {}
[Author("Dennis Ritchie")]
class Class2 {}
```

指定无效的 attribute-target-specifier 是错误的。例如，指定符 param 不能用于类声明：

```
[param: Author("Brian Kernighan")]     // Error
class Class1 {}
```

按照惯例，特性类的名称带有 Attribute 后缀。形式为 type-name 的 attribute-name 可以包含或省略此后缀。如果同时找到带有和不带有此后缀的特性类，则存在歧义，并导致编译时错误。如果 attribute-name 的拼写使其最右侧标识符是逐字标识符（§2.4.2），则仅匹配不带后缀的特性，从而可以解决此类歧义。示例

```
using System;

[AttributeUsage(AttributeTargets.All)]
public class X: Attribute
{
}

[AttributeUsage(AttributeTargets.All)]
public class XAttribute: Attribute
{
}

[X]
class Class1 {}     // Error: ambiguity

[XAttribute]
class Class2 {}     // Refers to XAttribute

[@X]
class Class3 {}     // Refers to X

[@XAttribute]
class Class4 {}     // Refers to XAttribute
```

展示了名为 X 和 XAttribute 的两个特性类。特性 [X] 是歧义的，因为它可能指 X 或 XAttribute。使用逐字标识符可以在罕见情况下指定确切意图。特性 [@XAttribute] 不是歧义的（尽管如果存在名为 XAttributeAttribute 的特性类，则会是歧义）。如果删除类 X 的声明，则两个特性都引用名为 XAttribute 的特性类，如下所示：

```
using System;

[AttributeUsage(AttributeTargets.All)]
public class XAttribute: Attribute
{
}

[X]
class Class1 {}     // Refers to XAttribute

[XAttribute]
class Class2 {}     // Refers to XAttribute

[@X]
class Class3 {}     // Error: no attribute named "X"
```

在同一实体上多次使用一次性特性类是编译时错误。示例

```
using System;

[AttributeUsage(AttributeTargets.Class)]
public class HelpStringAttribute : Attribute
{
    string value;
    public HelpStringAttribute(string value) {
        this.value = value;
    }
    public string Value {
        get {...}
    }
}

[HelpString("Description of Class1")]
[HelpString("Another description of Class1")]
public class Class1 {}
```

会导致编译时错误，因为它尝试在 Class1 的声明上多次使用 HelpString，而 HelpString 是一次性特性类。

如果以下所有语句均为真，则表达式 E 是 attribute-argument-expression：

- E 的类型是特性参数类型（§17.1.3）。
- 在编译时，E 的值可以解析为以下之一：
  - 常量值。
  - System.Type 对象。
  - attribute-argument-expression 的一维数组。

例如：

```
using System;

[AttributeUsage(AttributeTargets.Class)]
public class TestAttribute : Attribute
{
    public int P1 {
        get {...}
        set {...}
    }

    public Type P2 {
        get {...}
        set {...}
    }

    public object P3 {
        get {...}
        set {...}
    }
}

[Test(P1 = 1234, P3 = new int[] {1, 3, 5}, P2 = typeof(float))]
class MyClass {}
```

作为特性参数表达式使用的 typeof-expression（§7.6.11）可以引用非泛型类型、封闭构造类型或未绑定泛型类型，但不能引用开放类型。这是为了确保表达式可以在编译时解析。

```
class A: Attribute
{
    public A(Type t) {...}
}
class G<T>
{
    [A(typeof(T))] T t;    // Error: open type in attribute
}
class X
{
    [A(typeof(List<int>))] int x;    // Okay: closed constructed type
    [A(typeof(List<>))] int y;    // Okay: unbound generic type
}
```

## 17.3 特性实例

特性实例是表示运行时特性的实例。特性由特性类、位置参数和命名参数定义。特性实例是使用位置参数和命名参数初始化的特性类的实例。

检索特性实例涉及编译时和运行时处理，如下节所述。

### 17.3.1 特性的编译

带有特性类 T、位置参数列表 P 和命名参数列表 N 的特性的编译包含以下步骤：

- 按照编译形式为 new T(P) 的对象创建表达式的编译时处理步骤。这些步骤要么导致编译时错误，要么确定 T 上可在运行时调用的实例构造函数 C。
- 如果 C 没有公共可访问性，则会发生编译时错误。
- 对于 N 中的每个命名参数 Arg：
  - 设 Name 为命名参数 Arg 的标识符。
  - Name 必须标识 T 上的非静态读写公共字段或属性。如果 T 没有这样的字段或属性，则会发生编译时错误。
- 为特性的运行时实例化保留以下信息：特性类 T、T 上的实例构造函数 C、位置参数列表 P 和命名参数列表 N。

> **MAREK SAFAR** 在这种情况下，公共可访问性限制有点令人困惑。例如，类特性在词法上在类外部声明，但仍可以使用同一类中声明的私有常量。

### 17.3.2 运行时检索特性实例

对特性的编译会产生特性类 T、T 上的实例构造函数 C、位置参数列表 P 和命名参数列表 N。给定此信息，可以使用以下步骤在运行时检索特性实例：

- 按照执行形式为 new T(P) 的对象创建表达式的运行时处理步骤，使用在编译时确定的实例构造函数 C。这些步骤要么导致异常，要么产生 T 的实例 O。
- 按顺序对 N 中的每个命名参数 Arg：
  - 设 Name 为命名参数 Arg 的标识符。如果 Name 未标识 o 上的非静态公共读写字段或属性，则抛出异常。
  - 设 Value 为计算 Arg 的 attribute-argument-expression 的结果。
  - 如果 Name 标识 o 上的字段，则将此字段设置为 Value。
  - 否则，Name 标识 o 上的属性。将此属性设置为 Value。
- 结果是 o，即使用位置参数列表 P 和命名参数列表 N 初始化的特性类 T 的实例。

## 17.4 保留特性

少量特性以某种方式影响语言。这些特性包括：

- System.AttributeUsageAttribute（§17.4.1），用于描述特性类可以使用的方式。

