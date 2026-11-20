
元组也可用于设置使用结构化数据的泛型函数。如果你想创建一个谓词，用于判断一个二维点是否位于半径为1的圆内，你会使用类似下面的代码：

```
Predicate<Tuple<double, double>> isInCircle;
isInCircle = t => (t.Item1*t.Item1+t.Item2*t.Item2 < 1 );
```

这里，你有一个函数，它接受一个包含两个 double 项的元组，并决定坐标是否在圆内。你可以使用 Item1、Item2 等属性访问元组中的任何字段。

当你想要在不创建预定义类的情况下创建数据结构时，也可以应用元组。元组可以在使用动态对象或匿名对象的相同代码中使用，但元组的一个优势是你可以将它们用作参数或返回值。

现在，让我们来看一个更复杂的示例——假设你已将公司信息表示为类型为 Tuple<int, string, bool, int> 的元组，其中第一项是 ID，第二项是公司名称，第三项是标记元组为分支的标志，最后一项是总部 ID。如果你创建类似 SELECT id, name, isOffice, parentOfficeID 的查询，并将每一列放在元组的单独维度中，这种情况非常常见。现在，我们将创建一个函数，它接受一个元组并创建一个新的分支办公室元组：⁹

```csharp
Tuple<int, string, bool, int>
CreateBranchOffice (Tuple<int, string, bool,
int?> company) {
	var branch = Tuple.Create(1, company.Item2, company.Item3, null);
	Console.WriteLine(company);
	branch = Tuple.Create(10*company.Item1+1, company.Item2 +
		" Office", true,
		company.Item1);
	Console.WriteLine(t);
	var office = new { ID = branch.Item1,
		Name = branch.Item2,
		IsOffice = branch.Item3,
		ParentID = company.Item4 };
	return branch;
}
```

在此示例中，该函数接受公司并创建一个分支办公室。公司和分支办公室都表示为包含四个项的元组。此外，在此代码中，添加了一个具有 ID、Name、IsOffice 和 ParentID 属性的匿名办公室，它等同于元组（此对象只是被创建，但在任何地方都未使用）。在此语句中，你可以看到将元组转换为实际对象是多么容易。office 对象是一个匿名对象；其类在函数体外部不以名称知晓。因此，你无法定义函数的返回类型。如果你想返回某个动态结构而不是元组，你将不得不创建一个单独的类而不是匿名类，或者你需要将返回类型设置为 dynamic，但在这种情况下，你将丢失关于返回对象结构的信息。

## 闭包

在讨论函数时，我们应该谈论变量的作用域。在标准函数中，我们有以下类型的变量：10

- 传递给函数的参数。
- 在函数体内定义和使用的局部变量。函数结束时它们会立即被销毁。
- 在函数外部定义并在函数体中引用的全局变量。这些变量在函数结束后仍然存在。

如果你需要开发委托或 Lambda 表达式，应该使用参数和局部变量，并在委托外部引用它们。示例显示在以下清单中：

```
int val = 0;
Func<int, int> add = delegate(int delta) {
    val+=delta; return val; };
val = 10;
var x = add(5);
// val = 15, x = 15
var y = add(7);
// val = 22, y = 22
```

在此，我们开发了一个委托，它将参数的值添加到在委托外部定义的变量 val 中。

现在，如果变量 val 是返回此委托的高阶函数中的局部变量，结果会怎样？这种函数的示例如下所示：

```
static Func<int, int> ReturnClosureFunction()
{
    int val = 0;
    Func<int, int> add = delegate(int delta)
    {
        val += delta; return val;
    };
    return add;
}
```

配合调用代码：

```
Func<int, int> add = ReturnClosureFunction();
var x = add(5);
var y = add(7);
```

这可能是一个问题，因为局部变量 val 在 ReturnClosureFunction 结束时会销毁，但委托被返回并在调用代码中仍然存活。如果委托引用外部变量，该变量将绑定到委托，只要它在任何作用域中存活。这意味着上述调用代码将在变量 x 中设置值 15，在变量 y 中设置值 22。如果委托引用其作用域外的某个变量，该变量将充当函数对象的属性，并在每次调用函数时成为函数的一部分。

## Lambda 表达式

“Lambda 表达式”一词源自“Lambda”演算，而后者是定义函数的数学术语。以下是一个 Lambda 表达式示例 –

```
y => y * y
```

上述表达式设置了一个名为 y 的参数，并对 y 的值进行平方。但是，无法以这种形式执行 Lambda 表达式。C# 中 Lambda 表达式的示例如下所示：11

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace lambdaexample {
    class Program {
        delegate int del(int i);
        static void Main(string[] args) {
            del myDelegate = y => y * y;
            int j = myDelegate(5);

            Console.WriteLine(j);

            Console.ReadLine();
        }
    }
}
```

```vb
Module Module1
    Private Delegate Function del(ByVal i As Integer) As Integer
```

(1) https://www.tutorialspoint.com/linq/linq_lambda_expressions.htm, Tutorialspoint

```vb
Sub Main(ByVal args As String())
    Dim myDelegate As del = Function(y)
        y * y
    Dim j As Integer = myDelegate(5)
Console.WriteLine(j)
Console.ReadLine()
End Module
```

一旦上述 C# 或 VB 代码被编译并执行，它将产生以下结果：

25

## 异步 Lambda

将异步处理与 async 关键字相结合创建的 Lambda 表达式称为异步 Lambda。以下是异步 Lambda 的示例：

```
Func<Task<string>> getWordAsync = async () => "hello";
```

查询运算符中的 Lambda 表达式是按需检查的。它持续对输入序列中的每个组件进行操作，而不是对整个序列操作。在以下示例中，开发人员使用了“Where”运算符，通过 Lambda 表达式从给定列表中筛选出奇数值：12

```
//Get the average of the odd Fibonacci
numbers in the series...
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace lambdaexample {
class Program {
static void Main(string[] args) {
int[] fibNum = { 1, 1, 2, 3, 5,
8, 13, 21, 34 };
double averageValue = fibNum.Where(num => num % 2 == 1).Average();
Console.WriteLine(averageValue);
Console.ReadLine();
}
}
}
```

```vb
Module Module1
Sub Main()
Dim fibNum As Integer() = {1, 1, 2,
3, 5, 8, 13, 21, 34}
Dim averageValue As Double = fibNum.Where(Function(num) num Mod 2 = 1).Average()
Console.WriteLine(averageValue)
Console.ReadLine()
End Module
```

执行上述代码后，将产生以下结果 –

- 7.33333333333333

在 C# 中，类型推断用于不同场景，且无需显式指定类型。但是，在 Lambda 表达式中，类型推断仅在每种类型都已指定时才会起作用，因为编译器必须得到满足。让我们考虑以下示例：

```
delegate int Transformer (int i);
```

在此，编译器使用类型推断来得出 x 是整数的事实，这是通过调用 Transformer 的参数类型来完成的。

## Lambda 表达式中的变量作用域

在 Lambda 表达式中使用变量作用域时适用某些规则，例如在 Lambda 表达式内部启动的变量不应在外部方法中可见。还有一条规则是，被捕获的变量不应被移除，除非引用它的委托也有资格被移除。此外，还有一条规则禁止 Lambda 表达式中的 return 语句导致封闭方法返回。以下是一个演示 Lambda 表达式中变量作用域的示例：13
