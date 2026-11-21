
上面的示例定义了两个具有不同签名的操作，它们共享一个共同的启用条件和更新。在示例中，MyFoo 方法是 Foo 操作和 Bar 操作的实现。（这种情况出现在对功能切片进行建模时。）

**每个操作多个方法。** 相同的操作属性（带有用户提供的标签）可能出现在跨功能拆分的方法前面。这被解释为定义单个操作，其前置条件和更新被组合。（这种情况出现在对功能切片进行建模时。）

```
[Feature ("Feature1")]
static class C1
{
    [Action ("Foo (y, x)")]
    static void MyFoo(int x, int y) { /* ... */ }
}
```

```
[Feature ("Feature2")]
static class C2
{
    [Action ("Foo (_, z)")]
    static void MyBar(int z) { /* ... */ }
}
```

在此示例中，定义了一个具有两个参数的单个操作。操作 Foo 的启用条件是 MyFoo 和 MyBar 方法体中给出的启用条件的合取。操作 Foo 的更新是以任意顺序调用 MyFoo 和 MyBar 所产生的状态更改（模型必须编写为部分操作方法的更新顺序无关紧要）。

## A.1.4 启用条件

操作由名为*启用条件*、*前置条件*或*守卫*的布尔值方法启用。

按照惯例，操作方法的启用条件与操作方法同名，后加 Enabled，可能后跟一个或多个十进制数字。例如，

```
static void FooEnabled() { return mode == Mode.Start; }
static void FooEnabled(int x) { return x > 0; }
static void FooEnabled2(int x) { return x < 100; }
```

```
[Action]
static void Foo(int x)
{
    mode = Mode.Running;
}
```

在此示例中，方法 FooEnabled()、FooEnabled(int) 和 FooEnabled2(int) 是操作 Foo 的启用条件。

请注意，操作方法可以通过重载拥有多个启用条件。启用条件方法的参数可以少于（但不能多于）其关联操作方法的参数。启用条件方法中每个参数的类型必须与操作方法中对应参数的类型匹配。

静态启用条件方法可用于基于实例的操作方法。如果静态启用条件方法带有参数，则第一个参数必须表示 this 参数：

```
class Bar
{
    static void FooEnabled(Bar obj)
    {
        return obj != null && obj.mode == Mode.Start;
    }

    static void FooEnabled(Bar obj, int x)
    {
        return x > 0;
    }
}
```

```
[Action]
void Foo(int x)
{
    this.mode = Mode.Running;
}
```

## A.1.5 参数域

模型程序可以为探索赋予有限域。这是通过将 [Domain] 属性应用于方法参数来完成的。域属性的形式是

```
[Domain("name")]
```

其中 name 是包含类中方法、属性或字段的名称字符串。其用法示例是

```
[Action]
static void Foo([Domain("SomeInts")] int x)
{
    /* ... */
}
```

```
static readonly Set<int> SomeInts = new Set<int>(1, 2, 3, 4);
```

如果将方法名作为域名且操作方法为静态，则域方法也必须为静态。对于基于实例的操作方法，域方法可以是静态或基于实例的。域方法不得带有参数。其返回类型必须为 `Set<T>`，其中 `T` 是被标记参数的类型。

只有具有有限域的类型才有默认域。这包括 `System.Boolean` 和所有 `enum` 类型。

域属性可应用于实例方法，以给出实例方法的隐式 `this` 参数的可能值。

## A.1.6 接受状态条件

模型程序的运行只能在接受状态下终止。确定给定状态是否为接受状态的谓词由 `[AcceptingStateCondition]` 属性给出。该属性的目标可以是方法、字段或属性。

该属性的用法示例是

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [AcceptingStateCondition]
        static bool NoPendingRequests()
        {
            return pendingRequests.IsEmpty;
        }
    }
}
```

如果 [AcceptingStateCondition] 属性的目标是方法，则该方法可以是静态方法或实例方法。对于实例方法，如果条件对类的所有可达实例都成立，则状态为接受状态。返回类型必须为 System.Boolean。

## A.1.7 状态不变式

可以指示称为状态不变式的条件，这些条件必须在每个状态下都成立。任何状态不变式的失败都表示建模错误。

[StateInvariant] 属性表示目标方法、字段或属性必须在每个状态下都成立。

该属性的用法示例是

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;
        static int nPendingRequests = 0;

        [StateInvariant]
        static bool IsConsistent()
        {
            return pendingRequests.Count == nPendingRequests;
        }
    }
}
```

如果 [StateInvariant] 属性的目标是方法，则该方法可以是静态方法或实例方法。对于实例方法，如果返回值对类的所有可达实例都为 true，则认为状态不变式成立。返回类型必须为 System.Boolean。

## A.1.8 状态过滤器

状态过滤器是一个布尔条件，表示虽然状态有效，但应从探索中排除。[StateFilter] 属性表示其目标方法、属性或字段是状态过滤器。true 值表示状态将被包含；false 表示从探索中排除。

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateFilter]
        static bool LimitNumberOfRequests()
        {
            return pendingRequests.Count < 4;
        }
    }
}
```

状态过滤器通常与 [Feature] 属性配合使用，以便可以选择性地应用。

## A.1.9 状态属性

[StateProperty] 属性表示探索算法在决定探索哪些状态时可能使用的附加信息。它可以应用于方法、属性或字段。属性是有名称的。如果在属性中未给出名称，则属性名称默认为目标名称。

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateProperty("NumberOfRequests")]
        static int RequestCount()
        {
            return pendingRequests.Count;
        }
    }
}
```

## A.1.10 需求

有时记录模型程序元素与自然语言需求文档之间的链接很有用。我们为此目的使用形式为 [Requirement("string")] 的属性。该字符串提供回溯到外部需求源的可追溯性。

需求字符串会在符合性失败和状态不变式违反等错误上下文中打印。它们还可用于检查需求覆盖率。

[Requirement] 属性可以应用于任何 .NET 可特性元素。一个实体可以提供多个 [Requirement] 属性。

```
static class Bar
{
    [Requirement("*XYZ spec 3.2.4: Foo parameter must be nonnegative*")]
    static void FooEnabled(int x)
    {
        return x > 0;
    }

    [Action]
    static void Foo(int x) { /* ... */ }
}
```

## A.2 数据类型

## A.2.1 复合值

CompoundValue

具有结构相等性的数据记录的基类。

### 语法

```
public abstract class CompoundValue : AbstractValue, IComparable
```

### 方法

- **CompareTo(Object)**
  术语顺序。比较基于类型，并递归地基于字段。

- **ContainsObjectIds()**
  确定此值是否具有对象 ID（即为 LabeledInstance 类型）或具有带有对象 ID 的子树（例如，一组实例）。

- **Equality(CompoundValue, CompoundValue)**
  术语相等。

- **FieldValues()**
  以固定顺序返回此复合值的所有（只读）字段值的枚举。
