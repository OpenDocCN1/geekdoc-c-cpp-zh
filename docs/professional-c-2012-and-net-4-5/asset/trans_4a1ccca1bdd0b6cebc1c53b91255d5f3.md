
这对 `int`s 来说很好，但你希望你的 `Sort` 方法能够排序任何对象。换句话说，如果某些客户端代码将一个 `Currency` 结构体数组或它可能定义的任何其他类或结构体交给你，你需要能够排序该数组。这在前面代码中的行 `if (sortArray[i] < sortArray[i+1])` 上带来了一个问题，因为这要求你比较数组中的两个对象以确定哪个更大。你可以对 `int`s 这样做，但对于不实现 `<` 运算符的新类，你该如何做呢？答案是，了解该类的客户端代码将不得不传入一个封装执行比较的方法的委托。此外，与其为 `temp` 变量使用 `int` 类型，不如使用泛型来实现泛型 `Sort` 方法。

使用接受类型 `T` 的泛型 `Sort<T>` 方法时，需要一个比较方法，该方法有两个类型为 `T` 的参数和一个用于比较的 `bool` 返回类型。此方法可以从 `Func<T1, T2, TResult>` 委托引用，其中 `T1` 和 `T2` 是相同的类型：`Func<T, T, bool>`。

这样一来，你的 `Sort<T>` 方法具有以下签名：

```
static public void Sort<T>(IList<T> sortArray, Func<T, T, bool> comparison)
```

此方法的文档指出，comparison 必须引用一个接受两个参数的方法，如果第一个参数的值 *小于* 第二个参数，则返回 `true`。

现在你已准备就绪。以下是 `BubbleSorter` 类的定义（代码文件 `BubbleSorter/BubbleSorter.cs`）：

```
class BubbleSorter
{
    static public void Sort<T>(IList<T> sortArray, Func<T, T, bool> comparison)
    {
        bool swapped = true;
        do
        {
            swapped = false;
            for (int i = 0; i < sortArray.Count - 1; i++)
            {
                if (comparison(sortArray[i + 1], sortArray[i]))
                {
                    T temp = sortArray[i];
                    sortArray[i] = sortArray[i + 1];
                    sortArray[i + 1] = temp;
                    swapped = true;
                }
            }
        } while (swapped);
    }
}
```

要使用此类，你需要定义另一个类，可用于设置需要排序的数组。在本示例中，假设 Morten Phones 移动电话公司有一份员工列表，并希望按薪水对其进行排序。每个员工由 `Employee` 类的一个实例表示，该类类似于此（代码文件 `BubbleSorter/Employee.cs`）：

```
class Employee
{
    public Employee(string name, decimal salary)
    {
        this.Name = name;
        this.Salary = salary;
    }

    public string Name { get; private set; }
    public decimal Salary { get; private set; }

    public override string ToString()
    {
        return string.Format("{0}: {1:C}", Name, Salary);
    }

    public static bool CompareSalary(Employee e1, Employee e2)
    {
        return e1.Salary < e2.Salary;
    }
}
```

请注意，为了与 Func<T, T, bool> 委托的签名匹配，你必须在此类中将 CompareSalary 定义为接受两个 Employee 引用并返回布尔值。在实现中，将执行基于薪水的比较。

现在你可以编写一些客户端代码来请求排序了（代码文件 BubbleSorter/Program.cs）：

```
using System;

namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void Main()
        {
            Employee[] employees =
            {
                new Employee("Bugs Bunny", 20000),
                new Employee("Elmer Fudd", 10000),
                new Employee("Daffy Duck", 25000),
                new Employee("Wile Coyote", 1000000.38m),
                new Employee("Foghorn Leghorn", 23000),
                new Employee("RoadRunner", 50000)
            };

            BubbleSorter.Sort(employees, Employee.CompareSalary);

            foreach (var employee in employees)
            {
                Console.WriteLine(employee);
            }
        }
    }
}
```

运行此代码显示员工已按薪水正确排序：

```
BubbleSorter
Elmer Fudd, $10,000.00
Bugs Bunny, $20,000.00
Foghorn Leghorn, $23,000.00
Daffy Duck, $25,000.00
RoadRunner, $50,000.00
Wile Coyote, $1,000,000.38
```

## 多播委托

到目前为止，你使用的每个委托都只封装一个方法调用。调用委托相当于调用该方法。如果你想调用多个方法，则需要通过委托多次显式调用。但是，委托可以封装多个方法。这样的委托称为 *多播委托*。当调用多播委托时，它会按顺序依次调用每个方法。要使其工作，委托签名应返回 void；否则，你只能得到委托调用的最后一个方法的结果。

使用 void 返回类型时，可以使用 `Action<double>` 委托（代码文件 `MulticastDelegates/Program.cs`）：

```
class Program
{
    static void Main()
    {
        Action<double> operations = MathOperations.MultiplyByTwo;
        operations += MathOperations.Square;
    }
}
```

在前面的示例中，你想存储对两个方法的引用，因此实例化了一个委托数组。在这里，你只需将两个操作添加到同一个多播委托中。多播委托识别运算符 + 和 +=。或者，你可以像下面的代码片段一样扩展前面代码的最后两行：

```
Action<double> operation1 = MathOperations.MultiplyByTwo;
Action<double> operation2 = MathOperations.Square;
Action<double> operations = operation1 + operation2;
```

多播委托还识别运算符 - 和 -=，用于从委托中移除方法调用。

> 注意 就底层实现而言，多播委托是派生自 System.MulticastDelegate 的类，而 System.MulticastDelegate 又派生自 System.Delegate。System.MulticastDelegate 具有其他成员，允许将方法调用链接到列表中。

为了说明多播委托的用法，以下代码将 SimpleDelegate 示例重构为新示例 MulticastDelegate。由于你现在需要委托引用返回 void 的方法，因此必须重写 MathOperations 类中的方法，使其显示结果而不是返回结果：

```
class MathOperations
{
    public static void MultiplyByTwo(double value)
    {
        double result = value * 2;
        Console.WriteLine("Multiplying by 2: {0} gives {1}", value, result);
    }

    public static void Square(double value)
    {
        double result = value * value;
        Console.WriteLine("Squaring: {0} gives {1}", value, result);
    }
}
```

为了适应此更改，你还必须重写 ProcessAndDisplayNumber：

```
static void ProcessAndDisplayNumber(Action<double> action, double value)
{
    Console.WriteLine();
    Console.WriteLine("ProcessAndDisplayNumber called with value = {0}",
                value);
    action(value);
}
```

现在你可以试用多播委托了：

```
static void Main()
{
    Action<double> operations = MathOperations.MultiplyByTwo;
    operations += MathOperations.Square;

    ProcessAndDisplayNumber(operations, 2.0);
    ProcessAndDisplayNumber(operations, 7.94);
    ProcessAndDisplayNumber(operations, 1.414);
    Console.WriteLine();
}
```

现在每次调用 ProcessAndDisplayNumber 时，它都会显示一条消息，说明已被调用。然后，以下语句将导致 action 委托实例中的每个方法调用依次执行：

```
action(value);
```

运行前面的代码将产生以下结果：

```
MulticastDelegate

ProcessAndDisplayNumber called with value = 2
Multiplying by 2: 2 gives 4
Squaring: 2 gives 4

ProcessAndDisplayNumber called with value = 7.94
Multiplying by 2: 7.94 gives 15.88
Squaring: 7.94 gives 63.0436

ProcessAndDisplayNumber called with value = 1.414
Multiplying by 2: 1.414 gives 2.828
Squaring: 1.414 gives 1.999396
```

如果你使用多播委托，请注意，链接到同一委托的方法被调用的顺序在正式上是未定义的。因此，避免编写依赖于这些方法按特定顺序调用的代码。

通过一个委托调用多个方法可能会造成更大的问题。多播委托包含一个委托集合，用于依次调用。如果委托调用的某个方法抛出异常，则整个迭代将停止。请考虑以下 MulticastIteration 示例。在这里，使用了不带参数且返回 void 的简单委托 Action。此委托旨在调用方法 One 和 Two，这些方法满足委托的参数和返回类型要求。请注意，方法 One 会抛出异常（代码文件 MulticastDelegateWithIteration/Program.cs）：

```
using System;

namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void Main()
        {
            static void One()
            {
