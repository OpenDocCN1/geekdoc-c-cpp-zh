

实现对象池可以减少对象创建和销毁的开销，尤其是对于频繁使用的对象。

通过应用这些内存高效的编程技术，开发者可以减少内存消耗、优化性能，并构建健壮且可扩展的 C# 应用程序。内存优化对于实现高性能编程目标和交付高效软件解决方案至关重要。

## 第 5 章

### 用于性能的高级 C# 特性

### 有效利用属性、索引器和自定义 Getter/Setter

有效利用属性、索引器和自定义 getter/setter 对于创建封装性好、易于维护且高性能的 C# 代码至关重要。这些语言特性提供了一种封装数据访问、验证输入并实现自定义逻辑的方式，同时遵循面向对象原则。在本指南中，我们将探讨如何有效地使用属性、索引器和自定义 getter/setter，并附带代码示例以及来自 C# 高性能编程的见解。

### C# 中的属性

属性提供了一种机制，用于封装类中的字段并控制对它们的访问。它们允许对类成员进行只读、只写或读写访问，同时提供在 getter 和 setter 方法中添加逻辑的灵活性。

### 示例 1：基本属性

```csharp
public class Person
{
    private string _name;

    public string Name
    {
        get { return _name; }
        set { _name = value; }
    }
}
```

在此示例中，`Name` 属性封装了 `_name` 字段，允许外部代码获取和设置人员实例的名称。

### 示例 2：带验证的属性

```csharp
public class Circle
{
    private double _radius;

    public double Radius
    {
        get { return _radius; }

        set
        {
            if (value <= 0)
                throw new ArgumentException("Radius must be greater than zero.");

            _radius = value;
        }
    }
}
```

`Radius` 属性在 setter 中包含验证逻辑，以确保半径值大于零，展示了属性如何强制执行业务规则。

### C# 中的索引器

索引器允许类或结构体的实例像数组一样被索引，从而为访问元素启用自定义索引行为。在处理集合或复杂数据结构时，它们特别有用。

### 示例 3：索引器实现

```csharp
public class Library
{
    private string[] _books = new string[10];

    public string this[int index]
    {
        get
        {
            if (index < 0 || index >= _books.Length)
                throw new IndexOutOfRangeException("Invalid index.");

            return _books[index];
        }

        set
        {
            if (index < 0 || index >= _books.Length)
                throw new IndexOutOfRangeException("Invalid index.");

            _books[index] = value;
        }
    }
}
```

在此示例中，`Library` 定义了一个索引器，用于访问 `_books` 数组中特定索引处的书籍。索引器提供了一种与自定义集合或数据结构交互的更直观方式。

### 自定义 Getter/Setter

自定义 getter 和 setter 允许开发者为属性访问添加额外的逻辑、验证或转换。它们能够对数据的读取或修改进行精细控制。

### 示例 4：自定义 Getter 和 Setter

```csharp
public class Temperature
{
    private double _celsius;

    public double Celsius
    {
        get { return _celsius; }
        set { _celsius = value; }
    }

    public double Fahrenheit
    {
        get { return _celsius * 9 / 5 + 32; }
        set { _celsius = (value - 32) * 5 / 9; }
    }
}
```

在此示例中，`Temperature` 提供了摄氏度和华氏度的属性。`Fahrenheit` 属性的 setter 在内部将华氏度转换为摄氏度。

### 有效使用与最佳实践

- 1. 封装与信息隐藏：使用属性封装字段并隐藏实现细节。这有助于提高模块化并减少类之间的耦合。
- 2. 验证与错误处理：利用自定义 getter/setter 或属性验证逻辑来强制执行数据完整性并优雅地处理无效输入。
- 3. 高效的属性实现：
  - 避免在属性 getter/setter 中进行复杂计算或重型处理，因为它们可能会影响性能。保持简单高效。
  - 对于没有自定义逻辑的简单属性，使用自动实现属性（`public int Age { get; set; }`）。
- 4. 自定义集合的索引器：如果您的类表示集合或支持索引行为，请考虑实现索引器以提供更自然、更直观的接口。
- 5. 属性命名与约定：遵循命名约定（例如，属性使用 PascalCase）并使用有意义的名称，以提高代码的可读性和可维护性。
- 6. 考虑性能影响：虽然属性和索引器提供了抽象和便利性，但过度使用或滥用可能会影响性能。如有需要，请对关键部分进行性能分析和优化。

### 高性能注意事项

- **避免过度链式调用属性**：链式调用多个属性访问或方法调用可能会导致性能开销，尤其是在紧凑循环或关键部分中。尽量减少不必要的属性访问。
- **不可变类型和只读属性**：考虑对不应频繁更改的值使用不可变类型或只读属性，以减少对 setter 逻辑的需求并确保线程安全。
- **内存管理**：注意内存分配和释放，尤其是在属性访问或自定义 getter/setter 中。避免不必要的内存抖动。
- **并发与线程安全**：如果属性或索引器由多个线程并发访问，请确保线程安全。在必要时使用锁或并发集合等同步机制。

通过有效利用属性、索引器和自定义 getter/setter，开发者可以创建更清晰、更易于维护且高性能的 C# 代码。这些语言特性提供了一种强大的方式来封装数据、强制执行业务规则，并以受控的方式与对象交互，从而有助于提升整体代码质量和性能优化。

## 利用 C# 委托和事件实现高效通信

利用 C# 委托和事件对于在 C# 和 .NET 应用程序中实现高效通信和解耦组件至关重要。委托提供了一种动态定义和引用方法的方式，而事件则支持实现观察者模式以处理通知和异步通信。本指南将探讨如何有效地使用委托和事件实现高效通信，并附带代码示例以及来自 C# 高性能编程的见解。

### C# 中的委托

委托是一种对象，它象征着与具有特定签名的方法的连接。它允许将方法作为参数传递或存储为变量，为回调功能和解耦组件提供了强大的机制。

### 示例 1：定义和使用委托

```csharp
public delegate void CalculationDelegate(int a, int b);

public class Calculator
{
    public void Add(int a, int b)
    {
        Console.WriteLine($"Addition result: {a + b}");
    }

    public void Subtract(int a, int b)
    {
        Console.WriteLine($"Subtraction result: {a - b}");
    }
}

// Usage
Calculator calc = new Calculator();
CalculationDelegate addDelegate = calc.Add;
CalculationDelegate subtractDelegate = calc.Subtract;

addDelegate(10, 5);  // Outputs: Addition result: 15

subtractDelegate(10, 5); // Outputs: Subtraction result: 5
```

在此示例中，`CalculationDelegate` 定义了一个可引用签名为 `(int a, int b)` 的方法的委托类型。我们将 `calc.Add` 和 `calc.Subtract` 方法分配给委托并动态调用它们。

### C# 中的事件

事件建立在委托之上以实现观察者模式，其中一个对象（事件源）可以向多个订阅者（事件处理程序）通知特定的发生情况或更改。事件提供了一种结构化的方式来处理通知和解耦组件。

### 示例 2：实现事件

```csharp
public class StockMarket
{
    public event EventHandler<StockChangedEventArgs> StockChanged;

    public void UpdateStockPrice(string stockSymbol, decimal newPrice)
    {
        // Update stock price logic...
    }
}
```

