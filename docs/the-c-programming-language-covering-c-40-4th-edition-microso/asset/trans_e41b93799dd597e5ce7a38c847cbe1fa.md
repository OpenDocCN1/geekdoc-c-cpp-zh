

## 1.6.6.1 参数

参数用于向方法传递值或变量引用。方法的参数在调用方法时，从指定的实参中获取实际值。参数有四种：值参数、引用参数、输出参数和参数数组。

值参数用于输入参数传递。值参数对应一个局部变量，其初始值来自为该参数传递的实参。对值参数的修改不会影响为该参数传递的实参。

> **BILL WAGNER** 对值参数的修改不影响实参这一说法可能具有误导性，因为变异方法可能会改变引用类型参数的内容。值参数本身不会改变，但被引用对象的内容会改变。

值参数可以是可选的，通过指定默认值，以便可以省略相应的实参。

引用参数既用于输入参数传递，也用于输出参数传递。为引用参数传递的实参必须是一个变量，在方法执行期间，引用参数表示与实参变量相同的存储位置。引用参数使用 ref 修饰符声明。以下示例演示了 ref 参数的用法。

```csharp
using System;

class Test
{
    static void Swap(ref int x, ref int y) {
        int temp = x;
        x = y;
        y = temp;
    }

    static void Main() {
        int i = 1, j = 2;
        Swap(ref i, ref j);
        Console.WriteLine("{0} {1}", i, j); // Outputs "2 1"
    }
}
```

> **ERIC LIPPERT** 这种语法应该有助于澄清两种都称为“按引用传递”的事物之间的混淆。引用类型之所以在 C# 中被称为这个名称，是因为它们是“按引用传递”的；你将一个对象实例传递给方法，方法会获得对该对象实例的引用。其他一些代码也可能持有对同一对象的引用。
>
> 引用参数是“按引用传递”的一种略有不同的形式。在这种情况下，引用指向变量本身，而不是某个对象实例。如果该变量恰好包含一个值类型（如前面的示例所示），那是完全合法的。传递的不是值的引用，而是持有该值的变量本身。
>
> 思考引用参数的一个好方法是，引用参数成为作为实参传递的变量的别名。在前面的示例中，x 和 y 本质上是同一个变量。它们引用同一个存储位置。

输出参数用于输出参数传递。输出参数与引用参数类似，区别在于调用者提供的实参的初始值无关紧要。输出参数使用 out 修饰符声明。以下示例演示了 out 参数的用法。

```csharp
using System;
class Test
{
    static void Divide(int x, int y, out int result, out int remainder) {
        result = x / y;
        remainder = x % y;
    }
    static void Main() {
        int res, rem;
        Divide(10, 3, out res, out rem);
        Console.WriteLine("{0} {1}", res, rem); // Outputs "3 1"
    }
}
```

> **ERIC LIPPERT** CLR 直接仅支持 ref 参数。out 参数在元数据中表示为带有特殊属性的 ref 参数，该属性指示 C# 编译器应将此 ref 参数视为 out 参数。这解释了为什么不允许有两个仅在“out/ref-ness”上不同的方法；从 CLR 的角度来看，它们将是两个相同的方法。

*参数数组* 允许向方法传递可变数量的实参。参数数组使用 params 修饰符声明。方法的最后一个参数才能是参数数组，且参数数组的类型必须是一维数组类型。System.Console 类的 Write 和 WriteLine 方法是参数数组用法的良好示例。它们声明如下：

```csharp
public class Console
{
   public static void Write(string fmt, params object[] args) { ... }
   public static void WriteLine(string fmt, params object[] args) { ... }
   ...
}
```

在使用参数数组的方法中，参数数组的行为与常规数组类型参数完全相同。但是，在调用带有参数数组的方法时，可以传递一个参数数组类型的实参，或任意数量的参数数组元素类型的实参。在后一种情况下，会自动创建并初始化一个数组实例，使用给定的实参。此示例

```csharp
Console.WriteLine("x={0} y={1} z={2}", x, y, z);
```

等同于编写以下内容。

```csharp
string s = "x={0} y={1} z={2}";
object[] args = new object[3];
args[0] = x;
args[1] = y;
args[2] = z;
Console.WriteLine(s, args);
```

> **BRAD ABRAMS** 你可能会注意到 params 与 C 语言的 varargs 概念之间的相似之处。为了实现使 C# 非常易于理解的目标，params 修饰符不需要特殊的调用约定或特殊的库支持。因此，它已被证明比 varargs 更不容易出错。

不过，请注意，C# 模型确实会在每次调用时隐式创建一个额外的对象分配（包含数组）。这很少是个问题，但在可能导致低效率的内循环类型场景中，我们建议为主流情况提供重载，仅为边缘情况使用 params 重载。一个示例是 StringBuilder.AppendFormat() 系列重载：

```csharp
public StringBuilder AppendFormat(string format, object arg0);
public StringBuilder AppendFormat(string format, object arg0, object arg1);
public StringBuilder AppendFormat(string format, object arg0, object arg1, object arg2);
public StringBuilder AppendFormat(string format, params object[] args);
```

> **CHRIS SELLS** *params* 实际上只是一个可选快捷方式这一事实的一个不错的副作用是，我不必写一些疯狂的东西，例如：

```csharp
static object[] GetArgs() { ... }

static void Main() {
    object[] args = GetArgs();
    object x = args[0];
    object y = args[1];
    object z = args[2];
    Console.WriteLine("x={0} y={1} z={2}", x, y, z);
}
```

我在这里调用方法并提取参数，只是为了让编译器再次围绕它们创建一个数组。当然，我应该直接这样写：

```csharp
static object[] GetArgs() { ... }

static void Main() {
    Console.WriteLine("x={0} y={1} z={2}", GetArgs());
}
```

然而，如今在 .NET 中返回数组的方法越来越少了，因为大多数人更喜欢使用 `IEnumerable<T>` 以获得灵活性。这意味着你可能会编写如下代码：

```csharp
static IEnumerable<object> GetArgs() { ... }

static void Main() {
    Console.WriteLine("x={0} y={1} z={2}", GetArgs().ToArray());
}
```

如果 *params* 能够直接“理解” `IEnumerable` 就好了。也许下次吧。

## 1.6.6.2 方法体和局部变量

方法体指定调用方法时要执行的语句。

方法体可以声明特定于方法调用的变量。此类变量称为 *局部变量*。局部变量声明指定类型名、变量名，以及可能的初始值。以下示例声明了一个初始值为零的局部变量 `i` 和一个没有初始值的局部变量 `j`。

```csharp
using System;

class Squares
{
    static void Main() {
        int i = 0;
        int j;
        while (i < 10) {
            j = i * i;
            Console.WriteLine("{0} x {0} = {1}", i, j);
            i = i + 1;
        }
    }
}
```

C# 要求在获取局部变量的值之前，该变量必须 *明确赋值*。例如，如果前面 `i` 的声明不包含初始值，编译器会对后续使用 `i` 的地方报错，因为在程序的那些点上 `i` 尚未明确赋值。

方法可以使用 `return` 语句将控制权返回给其调用者。在返回 `void` 的方法中，`return` 语句不能指定表达式。在返回非-`void` 的方法中，`return` 语句必须包含一个计算返回值的表达式。

## 1.6.6.3 静态方法和实例方法

使用 `static` 修饰符声明的方法是 *静态方法*。静态方法不作用于特定实例，只能直接访问静态成员。

> **ERIC LIPPERT**
> 当然，如果静态方法碰巧有一个实例可用，它访问实例成员也是完全合法的。

未使用 `static` 修饰符声明的方法是 *实例方法*。实例方法作用于特定实例，可以访问静态成员和实例成员。调用实例方法的实例可以显式地作为 `this` 访问。在静态方法中引用 `this` 是错误的。

以下 Entity 类同时具有静态成员和实例成员。

```csharp
class Entity
{
    static int nextSerialNo;
    int serialNo;
    public Entity() {
```

