

public int NumberOperands { get; internal set; }
}
}

code snippet SimpleCalculator/Operation.cs

Calculator 类通过实现 ICalculator 接口提供此加载项的功能。Calculator 类作为由 Export 特性定义的部件进行导出。此特性定义在 System.ComponentModel.Composition 程序集的 System.ComponentModel.Composition 命名空间中。

using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;

namespace Wrox.ProCSharp.MEF
{
    [Export (typeof(ICalculator))]
    public class Calculator : ICalculator
    {
        public IList<IOperation> GetOperations()
        {
            return new List<IOperation>()
            {
                new Operation { Name="++", NumberOperands=2},
                new Operation { Name="+", NumberOperands=2},
                new Operation { Name="/", NumberOperands=2},
                new Operation { Name="**", NumberOperands=2}
            };
        }

        public double Operate(IOperation operation, double[] operands)
        {
            double result = 0;
            switch (operation.Name)
            {
                case "**":
                    result = operands[0] + operands[1];
                    break;
                case "-":
                    result = operands[0] - operands[1];
                    break;
                case "/":
                    result = operands[0] / operands[1];
                    break;
                case "*":
                    result = operands[0] * operands[1];
                    break;
                default:
                    throw new InvalidOperationException(
                        String.Format("Invalid operation {0}", operation.Name));
            }
            return result;
        }
    }
}

code snippet SimpleCalculator/Calculator.cs

宿主应用程序是一个简单的控制台应用程序。加载项使用 Export 特性定义导出的内容；在宿主应用程序中，Import 特性定义使用的内容。此处，Import 特性标注 Calculator 属性，该属性用于设置和获取实现 ICalculator 的对象。因此，任何实现此接口的计算器加载项均可在此处使用。

using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;
using System.ComponentModel.Composition.Hosting;
using Wrox.ProCSharp.MEF.Properties;

namespace Wrox.ProCSharp.MEF
{
    class Program
    {
        [Import]
        public ICalculator Calculator { get; set; }
    }
}

在控制台应用程序的入口方法 Main() 中，创建 Program 类的新实例，然后调用 Run() 方法。在 Run() 方法中，创建一个 DirectoryCatalog，并使用 AddInDirectory 对其进行初始化，AddInDirectory 在应用程序配置文件中配置，Settings.Default.AddInDirectory 利用项目属性 Settings 使用强类型类来访问自定义配置。

CompositionContainer 类是部件的存储库。此容器使用 DirectoryCatalog 进行初始化，以便从此目录中获取由该目录服务的部件。ComposeParts() 是扩展 CompositionContainer 类的扩展方法，并与 AttributedModelServices 类一起定义。此方法要求传递带有 Import 特性的部件作为参数。因为 Program 类带有 Calculator 属性的 Import 特性，所以 Program 类的实例可以传递给此方法。通过导入的实现，导出得到满足并被组合。在此方法成功调用后，映射到导入的导出即可使用。如果无法满足所有导入，则会引发类型为 ChangeRejectedException 的异常，该异常会被捕获以写入错误消息并退出 Run() 方法。

static void Main()
{
    var p = new Program();
    p.Run();
}

public void Run()
{
    var catalog = new DirectoryCatalog(Settings.Default.AddInDirectory);
    var container = new CompositionContainer(catalog);
    try
    {
        container.ComposeParts(this);
    }
    catch (ChangeRejectedException ex)
    {
        Console.WriteLine(ex.Message);
        return;
    }
}

通过 Calculator 属性，可以使用接口 ICalculator 中的方法。GetOperations() 调用先前创建的加载项的方法，该方法返回四个操作。在询问用户应调用哪个操作并询问操作数值后，将调用加载项方法 Operate()。

var operations = Calculator.GetOperations();
var operationsDict = new SortedList<string, IOperation>();

```csharp
foreach (var item in operations)
{
    Console.WriteLine("Name: {0}, number operands: {1}", item.Name,
        item.NumberOperands);
    operationsDict.Add(item.Name, item);
}
Console.WriteLine();
string selectedOp = null;
do
{
    try
    {
        Console.Write("Operation? ");
        selectedOp = Console.ReadLine();
        if (selectedOp.ToLower() == "exit" ||
            !operationsDict.ContainsKey(selectedOp))
            continue;

        var operation = operationsDict[selectedOp];
        double[] operands = new double[operation.NumberOperands];
        for (int i = 0; i < operation.NumberOperands; i++)
        {
            Console.Write("\t operand {0} ? ", i + 1);
            string selectedOperand = Console.ReadLine();
            operands[i] = double.Parse(selectedOperand);
        }
        Console.WriteLine("calling calculator");
        double result = Calculator.Operate(operation, operands);
        Console.WriteLine("result: {0}", result);
    }
    catch (FormatException ex)
    {
        Console.WriteLine(ex.Message);
        Console.WriteLine();
        continue;
    }
} while (selectedOp != "exit");
}
}
```

The output of one sample run of the application is shown here:

Name: +, number operands: 2
Name: -, number operands: 2
Name: *, number operands: 2
Name: /, number operands: 2

Operation? +
operand 1? 3
operand 2? 5

calling calculator
result: 8
Operation? -
operand 1? 7
operand 2? 2

calling calculator
result: 5
Operation? exit

无需重新编译宿主应用程序，即可使用完全不同的加载项库。程序集 AdvCalculator 为 Calculator 类定义了不同的实现，以提供更多操作。通过将程序集复制到宿主应用程序中 DirectoryCatalog 指定的目录，可以使用此计算器替代另一个计算器。

using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;

namespace Wrox.ProCSharp.MEF
{
    [Export(typeof(ICalculator))]
    public class Calculator : ICalculator
    {
        public IList<IOperation> GetOperations()
        {
            return new List<IOperation>()
            {
                new Operation { Name="*", NumberOperands=2 },
                new Operation { Name="/", NumberOperands=2 },
                new Operation { Name="+", NumberOperands=2 },
                new Operation { Name="-", NumberOperands=2 },
                new Operation { Name="%", NumberOperands=2 },
                new Operation { Name="**", NumberOperands=2 },
                new Operation { Name="++", NumberOperands=1 },
                new Operation { Name="--", NumberOperands=1 }
            };
        }

        public double Operate(IOperation operation, double[] operands)
        {
            double result = 0;
            switch (operation.Name)
            {
                case "*":
                    result = operands[0] + operands[1];
                    break;
                case "/":
                    result = operands[0] - operands[1];
                    break;
                case "/":
                    result = operands[0] / operands[1];
                    break;
                case "*":
                    result = operands[0] * operands[1];
                    break;
                case "%":
                    result = operands[0] % operands[1];
                    break;
                case "**":
                    result = ++operands[0];
                    break;
                case "++":
                    result = --operands[0];
                    break;
                default:
                    throw new InvalidOperationException(
                        String.Format("invalid operation {0}", operation.Name));
            }
            return result;
        }
    }
}

